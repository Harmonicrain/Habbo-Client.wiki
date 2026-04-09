# Builders Club

Builders Club (BC) is a separate subscription from Habbo Club that allows users to place furniture in rooms without owning it. It's a "rent-to-own" system for furniture.

## Overview

Unlike Habbo Club which is a general membership subscription, Builders Club is specifically for furniture placement:
- Place any furniture without purchasing it
- Furniture stays in the room while BC is active
- Furni count limits apply based on subscription level

## File Locations

### Communication (Messages)
```
src/com/sulake/habbo/communication/messages/
├── parser/catalog/
│   ├── BuildersClubSubscriptionStatusMessageParser.as
│   ├── BuildersClubFurniCountMessageParser.as
│   ├── BuildersClubItemDataMessageParser.as
│   └── BuildersClubRoomHistoryMessageParser.as
└── incoming/
    ├── BuildersClubSubscriptionStatusMessageEvent.as
    ├── BuildersClubFurniCountMessageEvent.as
    ├── BuildersClubItemDataMessageEvent.as
    └── BuildersClubRoomHistoryMessageEvent.as
```

### Composers (Outgoing)
```
src/com/sulake/habbo/communication/messages/outgoing/
├── BuildersClubQueryFurniCountMessageComposer.as
├── BuildersClubPlaceRoomItemMessageComposer.as
├── BuildersClubPlaceWallItemMessageComposer.as
├── BuildersClubTakeFurniMessageComposer.as
└── BuildersClubCancelBuildModeMessageComposer.as
```

### Floor Plan Editor
```
src/com/sulake/habbo/window/utils/floorplaneditor/
└── BCFloorPlanEditor.as
```

### Utilities
```
src/com/sulake/habbo/utils/
└── _Str_6093.as   # BC furniture ID detection
```

## Furniture ID Range

BC furniture uses a specific ID range to distinguish from regular furniture:

```actionscript
// In com.sulake.habbo.utils._Str_6093
private static const _Str_17480:int = 0x7FFF0000;

public static function _Str_7070(k:int):Boolean
{
    return k >= 0x7FFF0000;
}
```

**BC Furniture IDs:** `>= 0x7FFF0000` (2147418112)

This range is used to identify furniture placed via Builders Club versus regular owned furniture.

## How It Works

### Subscription Status

The client receives BC subscription status from the server:
- Active/inactive status
- Subscription tier level
- Days remaining

### Furniture Placement

1. **Query Available Furni:**
   ```
   BuildersClubQueryFurniCountMessageComposer
   ↓
   BuildersClubFurniCountMessageEvent (returns count)
   ```

2. **Place Floor Item:**
   ```
   BuildersClubPlaceRoomItemMessageComposer
   - roomId
   - itemTypeId
   - placedItemId (new)
   ↓
   Server confirms placement
   ```

3. **Place Wall Item:**
   ```
   BuildersClubPlaceWallItemMessageComposer
   - roomId
   - itemTypeId
   - placedItemId
   - wallLocation
   ↓
   Server confirms placement
   ```

### Taking Furniture Back

When BC ends or user wants to remove:
```
BuildersClubTakeFurniMessageComposer
- roomId
- placedItemId
↓
Server removes from room
```

## Message IDs

### Incoming

| ID | Event | Description |
|----|-------|-------------|
| 1452 | `BuildersClubSubscriptionStatusMessageEvent` | Subscription state |
| 3828 | `BuildersClubFurniCountMessageEvent` | Available furni count |
| 2631 | `BuildersClubItemDataMessageEvent` | Placed furni data |
| 3083 | `BuildersClubRoomHistoryMessageEvent` | Room history |

### Outgoing

| ID | Composer | Description |
|----|----------|-------------|
| 1051 | `BuildersClubPlaceRoomItemMessageComposer` | Place floor item |
| 462 | `BuildersClubPlaceWallItemMessageComposer` | Place wall item |
| 1724 | `BuildersClubQueryFurniCountMessageComposer` | Query furni limit |
| 2618 | `BuildersClubTakeFurniMessageComposer` | Remove furni |
| 2441 | `BuildersClubCancelBuildModeMessageComposer` | Exit build mode |

## Integration Points

### HabboCatalog

```actionscript
// Check if BC is active
buildersClubEnabled:Boolean

// Furniture data
availableForBuildersClub:Boolean  // Can use BC to place?
```

### BCFloorPlanEditor

**File:** `window/utils/floorplaneditor/BCFloorPlanEditor.as`

Integration with floor plan editor:
- Subscribes to `BuildersClubSubscriptionStatusMessageEvent`
- Updates UI based on subscription status
- Limits available furniture options
- Shows BC badge when active

### Furniture Data

Furniture has BC-specific flag:
```actionscript
availableForBuildersClub:Boolean
```

This determines if furniture can be placed via BC.

## UI Components

### Toolbar

Shows BC status in purse/toolbar:
- BC icon indicating active subscription
- Days remaining

### Catalog

- BC-specific furniture sections
- Items tagged as available for BC
- Shows when BC is required to purchase

### Room Tools

- BC furniture count display
- Take back furniture option
- Build mode toggle

## Subscription Tiers

BC typically has multiple tiers:
- **Basic** - Limited furniture count
- **Plus** - Higher furniture count
- **VIP** - Unlimited or highest count

Exact tiers determined by server configuration.

## Flow: Placing BC Furniture

```
1. User enters a room they own/have rights in
2. User opens furniture catalog or room tools
3. System checks BC subscription via:
   BuildersClubQueryFurniCountMessageComposer
4. Server returns available count
5. User selects furniture
6. Client sends:
   BuildersClubPlaceRoomItemMessageComposer
7. Server places furniture, decrements count
8. Furniture appears in room
```

## Flow: BC Subscription Expires

```
1. Server sends updated subscription status
2. Client receives:
   BuildersClubSubscriptionStatusMessageEvent
3. BC furniture in rooms becomes "locked"
4. User cannot place new BC furniture
5. Existing BC furniture remains until removed
6. User can renew to unlock
```

## Related Systems

| System | Integration |
|--------|-------------|
| Catalog | BC-specific catalog pages |
| Inventory | Furniture ownership tracking |
| Room Engine | BC furniture rendering |
| Toolbar | BC status display |
| Floor Plan Editor | BC furniture limits |
