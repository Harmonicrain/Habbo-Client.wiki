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
├── BuildersClubCancelBuildModeMessageComposer.as
└── (other BC related composers)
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
    return k >= _Str_17480;
}
```

**BC Furniture IDs:** `>= 0x7FFF0000` (2147418112)

This range is used to identify furniture placed via Builders Club versus regular owned furniture.

## Subscription Status Parser

The server sends subscription status via `BuildersClubSubscriptionStatusMessageParser`:

```actionscript
// Parser fields (from incoming message)
_Str_3709  // seconds remaining (total subscription time left)
_Str_15864 // current furni limit (available to place)
_Str_24094 // max furni limit (tier maximum)
_Str_17298 // seconds remaining with grace period
```

### In HabboCatalog (decoded):

```actionscript
// Time-related
_builderMembershipSecondsLeft:int          // Raw seconds remaining
_builderMembershipSecondsLeftWithGrace:int // With grace period
_builderMembershipUpdateTime:int           // When status was last updated
_builderMembershipDisplayUpdateTime:int    // Last UI update

// Status flags
_builderMembershipActiveSoFar:Boolean       // Currently active
_builderMembershipActiveWithGrace:Boolean   // In grace period

// Limits
_builderFurniLimit:int          // Current available count
_builderMaxFurniLimit:int       // Max for tier
```

### Grace Period

BC includes a grace period after expiration:
- Users can still access BC furniture for a limited time after subscription ends
- Displayed as "trial" or "grace" status in UI

### Status Types (UI)

```actionscript
// From HabboCatalog.as line 3050
var statusKey:String = "builder.header.status." + 
    (active ? "member" : 
    (grace ? "grace" : "trial"));

// Results in:
// - "builder.header.status.member" - Active
// - "builder.header.status.grace" - In grace period  
// - "builder.header.status.trial" - Trial/expired
```

## Furni Count Parser

```actionscript
// BuildersClubFurniCountMessageParser
furniCount:int  // Current placed BC furniture count
```

## Placing Furniture

### Place Floor Item

**Composer:** `BuildersClubPlaceRoomItemMessageComposer`
**Packet ID:** 1051

```actionscript
// Constructor parameters:
 BuildersClubPlaceRoomItemMessageComposer(
    k:int,           // roomId
    _arg_2:int,      // offerId (from catalog)
    _arg_3:String,   // extraParam
    _arg_4:int,      // x position
    _arg_5:int,      // y position
    _arg_6:int       // direction
 )
```

**Example call (from HabboCatalog.as:2625):**
```actionscript
this.send(new BuildersClubPlaceRoomItemMessageComposer(
    roomId, 
    offerId, 
    furnitureData.extraParam, 
    x, 
    y, 
    direction
));
```

### Place Wall Item

**Composer:** `BuildersClubPlaceWallItemMessageComposer`
**Packet ID:** 462

```actionscript
// Constructor parameters:
BuildersClubPlaceWallItemMessageComposer(
    k:int,           // roomId
    _arg_2:int,      // offerId
    _arg_3:String,   // extraParam
    _arg_4:String    // wall location (e.g., ":w=1,2 l=9,0 r")
)
```

### Query Furni Count

**Composer:** `BuildersClubQueryFurniCountMessageComposer`
**Packet ID:** 1724

Sent automatically when entering builder mode to check available furniture limit.

### Take Back Furniture

**Composer:** `BuildersClubTakeFurniMessageComposer`
**Packet ID:** 2618

Removes BC furniture from room, returning it to available count.

### Cancel Build Mode

**Composer:** `BuildersClubCancelBuildModeMessageComposer`
**Packet ID:** 2441

Exits builder build mode.

## Message IDs Summary

### Incoming

| ID | Event | Description |
|----|-------|-------------|
| 1452 | `BuildersClubSubscriptionStatusMessageEvent` | Subscription state (tier, limits, time) |
| 3828 | `BuildersClubFurniCountMessageEvent` | Current furni count |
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

// Get time remaining (seconds)
getBuilderSecondsLeft():Number

// Get grace period seconds left  
getBuilderSecondsLeftWithGrace():Number

// Check furniture placement status
getBuilderFurniPlaceableStatus(furnitureData):BuilderFurniPlaceableStatus
```

### Furniture Data

```actionscript
// In FurnitureData.as
availableForBuildersClub:Boolean  // Can be placed via BC?

// In InfoStandFurniData.as  
furniData.availableForBuildersClub
```

### CatalogType

BC uses its own catalog type:

```actionscript
CatalogType.BUILDER  // Used when in builder catalog
```

**Widget behavior:**
```actionscript
// In BuilderCatalogWidget.as
if (catalog.catalogType != CatalogType.BUILDER)
    // Not in builder mode

// In FurniProductContainer.as  
if (rentOfferId > -1 && catalog.catalogType != CatalogType.BUILDER)
    // Show rent option only outside builder
```

### Floor Plan Editor

**File:** `window/utils/floorplaneditor/BCFloorPlanEditor.as`

```actionscript
// Subscribes to:
BuildersClubSubscriptionStatusMessageEvent

// Updates UI:
// - Shows BC badge when active
// - Updates furniture limit display
// - Enables/disables furniture selection based on limits
```

### Catalog Events

```actionscript
// In CatalogEvent.as
CATALOG_BUILDER_MEMBERSHIP_EXPIRED    // When BC expires
CATALOG_BUILDER_MEMBERSHIP_IN_GRACE   // When in grace period
```

## Furniture Availability Logic

In HabboCatalog, furniture is available for BC when:

```actionscript
// From HabboCatalog.as line 1587
if (_catalogType == CatalogType.BUILDER && !furnitureData.availableForBuildersClub)
{
    // Cannot place this furniture in builder mode
}

// Also checks:
// - Has rent offer OR available for BC
// - Not bundle/multi pricing
```

## UI Components

### Builder Catalog Widget

**File:** `catalog/viewer/widgets/BuilderCatalogWidget.as`

Shows BC-specific catalog pages with furniture.

### Builder Subscription Widget

**File:** `catalog/viewer/widgets/BuilderSubscriptionCatalogWidget.as`

Shows BC subscription options and "try it" page.

### Toolbar Extension

Shows BC status:
- Active subscription badge
- Days/hours remaining
- Grace period indicator

### Room Tools

- BC furniture count display
- "Take back" option for placed furniture
- Build mode toggle

### Floor Plan Editor

- BC furniture only
- Limit indicator
- Tier-based furniture availability

## Configuration Keys

```actionscript
// External variables
builders_club.try_page         // "Try BC" page ID
catalog.drag_and_drop          // Enable drag to room
bundle.dynamic.discounts.enabled  // Exclude from bundle discounts
```

## Flow: Placing BC Furniture

```
1. User enters a room they own/have rights in
2. User opens Builder Catalog (CatalogType.BUILDER)
3. System checks BC subscription:
   - Sends: BuildersClubQueryFurniCountMessageComposer
   - Receives: BuildersClubFurniCountMessageEvent
4. Server returns available furni count
5. User selects furniture
6. Client validates:
   - BC active? (BuildersClubSubscriptionStatusMessageParser)
   - Under limit? (_builderFurniLimit < _builderMaxFurniLimit)
   - Furniture allowed for BC? (availableForBuildersClub)
7. Client sends placement:
   - Floor: BuildersClubPlaceRoomItemMessageComposer
   - Wall: BuildersClubPlaceWallItemMessageComposer
8. Server confirms, decrements count
9. Furniture appears in room with BC ID range (>= 0x7FFF0000)
```

## Flow: BC Subscription Expires

```
1. Subscription timer reaches zero
2. Server sends updated status (or client detects locally)
3. _builderMembershipActiveSoFar = false
4. UI shows "expired" or "grace period" status
5. Grace period starts (_builderMembershipActiveWithGrace = true)
6. During grace:
   - Can still place BC furniture
   - Cannot take back and re-place
7. Grace period ends:
   - All BC furniture becomes "locked"
   - Cannot place new BC furniture
   - Existing furniture remains but non-functional
8. User can renew to restore functionality
```

## Detection Function

Use `_Str_6093` to detect BC furniture:

```actionscript
import com.sulake.habbo.utils._Str_6093;

var isBCFurniture:int = 12345678; // furniture ID

if (_Str_6093._Str_7070(isBCFurniture))
{
    // This furniture was placed via Builders Club
}
```

## Related Systems

| System | Integration |
|--------|-------------|
| Catalog | `CatalogType.BUILDER`, builder widgets |
| Inventory | BC furniture not in regular inventory |
| Room Engine | BC furniture ID range detection |
| Toolbar | BC status extension |
| Floor Plan Editor | BC furniture limits |
| Messages | All BC-related packets |
