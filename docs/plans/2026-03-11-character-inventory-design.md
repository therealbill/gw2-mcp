# Character Inventory Tool Design

## Summary

Add a new `get_character_inventory` MCP tool that retrieves a specific character's bag inventory from the GW2 API, enriches items with names, and returns structured bag data.

## Motivation

The GW2 API provides `/v2/characters/{name}/inventory` for per-character bag contents, but the MCP server currently only supports shared account inventory (`/account/inventory`). Character-specific inventory is a common query for players managing gear and materials across characters.

## Design

### MCP Tool

- **Name:** `get_character_inventory`
- **Description:** "Get a character's bag inventory with item names. Returns all bags and their contents. Requires GW2_API_KEY with characters and inventories scopes."
- **Args:** `GetCharacterInventoryArgs { Name string }` (required)

### Data Types (`gw2api/client.go`)

```go
type InventorySlot struct {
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

type Bag struct {
    ID        int              `json:"id"`
    Size      int              `json:"size"`
    Inventory []*InventorySlot `json:"inventory"`
    BagName   string           `json:"bag_name,omitempty"`
}

type CharacterInventory struct {
    CharacterName string    `json:"character_name"`
    Bags          []*Bag    `json:"bags"`
    TotalSlots    int       `json:"total_slots"`
    UsedSlots     int       `json:"used_slots"`
    UpdatedAt     time.Time `json:"updated_at"`
}
```

### API Client

`GetCharacterInventory(ctx, name) (*CharacterInventory, error)`:
1. Check cache
2. Fetch `/v2/characters/{name}/inventory` (authenticated)
3. Collect all item IDs (bag item IDs + slot item IDs)
4. Enrich with names via `GetItems`
5. Compute total/used slot counts
6. Cache and return

### Cache

- Key: `CharacterInventoryKey = "character:inventory:%s:%s"` (hashed API key + character name)
- TTL: `AccountDataTTL` (5 minutes)
- Getter: `GetCharacterInventoryKey(apiKeyHash, name)`

### Files Modified

1. `internal/cache/manager.go` - Add cache key constant and getter
2. `internal/gw2api/client.go` - Add types and `GetCharacterInventory` method
3. `internal/server/server.go` - Add `GetCharacterInventoryArgs` struct and register tool
4. `internal/server/handlers.go` - Add `handleGetCharacterInventory` handler
5. `internal/server/handlers_test.go` - Add tests for the new handler

### Patterns Followed

- Item enrichment with names (same as `GetBank`, `GetMaterials`, `GetSharedInventory`)
- Cache-first with authenticated fetch fallback
- Structured typed response with JSON tags
- Error handling via `errResult` helper
