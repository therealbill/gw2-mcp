# Character Inventory Tool Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add a `get_character_inventory` MCP tool that retrieves a character's bag inventory from the GW2 API with item name enrichment.

**Architecture:** New tool follows the existing pattern: cache key + getter in `cache/manager.go`, typed structs + client method in `gw2api/client.go`, args struct + tool registration in `server/server.go`, handler in `server/handlers.go`. The GW2 API endpoint `/v2/characters/{name}/inventory` returns `{ "bags": [...] }` where each bag has `id`, `size`, and `inventory` (array of item slot objects, null for empty slots).

**Tech Stack:** Go, MCP Go SDK, go-cache

---

### Task 1: Add cache key and getter

**Files:**
- Modify: `internal/cache/manager.go`
- Modify: `internal/cache/manager_test.go`

**Step 1: Add the cache key constant**

In `internal/cache/manager.go`, add after the `CharacterKey` line (line 49):

```go
CharacterInventoryKey Key = "character:inventory:%s:%s" // %s = hashed API key, %s = name
```

**Step 2: Add the getter method**

In `internal/cache/manager.go`, add after `GetCharacterKey` (after line 280):

```go
// GetCharacterInventoryKey returns the cache key for a character's inventory
func (m *Manager) GetCharacterInventoryKey(apiKeyHash string, name string) string {
	return fmt.Sprintf(string(CharacterInventoryKey), apiKeyHash, name)
}
```

**Step 3: Add test for the new cache key**

In `internal/cache/manager_test.go`, add inside `TestManager_CacheKeys` after the character key test (after line 248):

```go
// Test character inventory key
key = m.GetCharacterInventoryKey("abcd1234", "My Character")
expected = "character:inventory:abcd1234:My Character"
if key != expected {
    t.Errorf("Expected %s, got %s", expected, key)
}
```

**Step 4: Run tests**

Run: `go test ./internal/cache/ -v -run TestManager_CacheKeys`
Expected: PASS

**Step 5: Commit**

```bash
git add internal/cache/manager.go internal/cache/manager_test.go
git commit -m "feat: add cache key for character inventory"
```

---

### Task 2: Add data types and client method

**Files:**
- Modify: `internal/gw2api/client.go`

**Step 1: Add the InventorySlot, Bag, and CharacterInventory types**

In `internal/gw2api/client.go`, add after the `CharacterInfo` struct and `GetCharacter` method (after line 1432):

```go
// CharacterBagSlot represents an item in a character's bag
type CharacterBagSlot struct {
	ID        int             `json:"id"`
	Count     int             `json:"count"`
	Charges   int             `json:"charges,omitempty"`
	Skin      int             `json:"skin,omitempty"`
	Binding   string          `json:"binding,omitempty"`
	BoundTo   string          `json:"bound_to,omitempty"`
	Upgrades  []int           `json:"upgrades,omitempty"`
	Infusions []int           `json:"infusions,omitempty"`
	Stats     json.RawMessage `json:"stats,omitempty"`
	ItemName  string          `json:"item_name,omitempty"`
}

// CharacterBag represents a bag in a character's inventory
type CharacterBag struct {
	ID        int                 `json:"id"`
	Size      int                 `json:"size"`
	Inventory []*CharacterBagSlot `json:"inventory"`
	BagName   string              `json:"bag_name,omitempty"`
}

// CharacterInventory represents a character's full bag inventory
type CharacterInventory struct {
	CharacterName string          `json:"character_name"`
	Bags          []*CharacterBag `json:"bags"`
	TotalSlots    int             `json:"total_slots"`
	UsedSlots     int             `json:"used_slots"`
	UpdatedAt     time.Time       `json:"updated_at"`
}
```

Note: Using `CharacterBagSlot` and `CharacterBag` to avoid name collisions with the existing `SharedSlot` and `BankSlot` types. The `InventorySlot` name from the design doc would collide conceptually.

**Step 2: Add the GetCharacterInventory method**

Add after the types:

```go
// GetCharacterInventory retrieves a character's bag inventory
func (c *Client) GetCharacterInventory(ctx context.Context, name string) (*CharacterInventory, error) {
	if err := c.requireAPIKey(); err != nil {
		return nil, err
	}

	cacheKey := c.cache.GetCharacterInventoryKey(c.apiKeyHash(), name)
	var info CharacterInventory
	if c.cache.GetJSON(cacheKey, &info) {
		return &info, nil
	}

	// The API returns { "bags": [...] }
	var response struct {
		Bags []*CharacterBag `json:"bags"`
	}
	if err := c.fetchAuthenticated(ctx, "/characters/"+name+"/inventory", &response); err != nil {
		return nil, fmt.Errorf("failed to fetch character inventory for %q: %w", name, err)
	}

	// Collect all item IDs for name enrichment (bag items + slot items)
	var itemIDs []int
	for _, bag := range response.Bags {
		if bag != nil {
			itemIDs = append(itemIDs, bag.ID)
			for _, slot := range bag.Inventory {
				if slot != nil {
					itemIDs = append(itemIDs, slot.ID)
				}
			}
		}
	}

	// Enrich with item names
	if len(itemIDs) > 0 {
		items, err := c.GetItems(ctx, itemIDs)
		if err != nil {
			c.logger.Warn("Failed to get item metadata for character inventory", "name", name, "error", err)
		} else {
			for _, bag := range response.Bags {
				if bag != nil {
					if item, ok := items[bag.ID]; ok {
						bag.BagName = item.Name
					}
					for _, slot := range bag.Inventory {
						if slot != nil {
							if item, ok := items[slot.ID]; ok {
								slot.ItemName = item.Name
							}
						}
					}
				}
			}
		}
	}

	// Compute slot counts
	totalSlots := 0
	usedSlots := 0
	for _, bag := range response.Bags {
		if bag != nil {
			totalSlots += bag.Size
			for _, slot := range bag.Inventory {
				if slot != nil {
					usedSlots++
				}
			}
		}
	}

	info = CharacterInventory{
		CharacterName: name,
		Bags:          response.Bags,
		TotalSlots:    totalSlots,
		UsedSlots:     usedSlots,
		UpdatedAt:     time.Now(),
	}

	if err := c.cache.SetJSON(cacheKey, info, cache.AccountDataTTL); err != nil {
		c.logger.Warn("Failed to cache character inventory", "name", name, "error", err)
	}
	return &info, nil
}
```

**Step 3: Run existing tests to verify nothing is broken**

Run: `go build ./...`
Expected: BUILD SUCCESS (no compilation errors)

**Step 4: Commit**

```bash
git add internal/gw2api/client.go
git commit -m "feat: add GetCharacterInventory API client method"
```

---

### Task 3: Add MCP tool registration and handler

**Files:**
- Modify: `internal/server/server.go`
- Modify: `internal/server/handlers.go`

**Step 1: Add the args struct**

In `internal/server/server.go`, add after `GetCharactersArgs` (after line 55):

```go
type GetCharacterInventoryArgs struct {
	Name string `json:"name" jsonschema:"Character name to get inventory for (required)"`
}
```

**Step 2: Register the tool**

In `internal/server/server.go`, inside `registerTools()`, add after the `get_characters` tool registration (after line 255):

```go
mcp.AddTool(s.mcp, &mcp.Tool{
    Name:        "get_character_inventory",
    Description: "Get a character's bag inventory with item names. Returns all bags and their contents including item details. Requires GW2_API_KEY with characters and inventories scopes.",
}, s.handleGetCharacterInventory)
```

**Step 3: Add the handler**

In `internal/server/handlers.go`, add after `handleGetCharacters` (after line 231):

```go
// handleGetCharacterInventory handles character inventory requests
func (s *MCPServer) handleGetCharacterInventory(ctx context.Context, _ *mcp.CallToolRequest, args GetCharacterInventoryArgs) (*mcp.CallToolResult, any, error) {
	if args.Name == "" {
		return errResult("name parameter is required")
	}

	s.logger.Debug("Character inventory request", "name", args.Name)

	inventory, err := s.gw2API.GetCharacterInventory(ctx, args.Name)
	if err != nil {
		return errResult(fmt.Sprintf("Failed to get character inventory: %v", err))
	}

	return jsonResult(inventory)
}
```

**Step 4: Build to verify compilation**

Run: `go build ./...`
Expected: BUILD SUCCESS

**Step 5: Run all tests**

Run: `go test ./... -v`
Expected: ALL PASS

**Step 6: Commit**

```bash
git add internal/server/server.go internal/server/handlers.go
git commit -m "feat: add get_character_inventory MCP tool"
```

---

### Task 4: Verify end-to-end

**Step 1: Run the full test suite**

Run: `go test ./... -v`
Expected: ALL PASS

**Step 2: Run linter if available**

Run: `golangci-lint run ./...` (if golangci-lint is installed)
Expected: No new issues

**Step 3: Final commit if any fixes were needed**

Only if linter fixes were required.
