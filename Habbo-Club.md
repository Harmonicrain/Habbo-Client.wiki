# Habbo Club

Habbo Club (HC) is the main subscription system providing exclusive perks, gifts, and features to paying members.

## File Locations

### Core Enum
```
src/com/sulake/habbo/session/
└── HabboClubLevelEnum.as           # Club level constants
```

### Catalog Club Package
```
src/com/sulake/habbo/catalog/club/
├── ClubOfferHandler.as             # Manages offers
├── ClubOffer.as                   # Offer data model
├── ClubGiftController.as           # Gift selection
├── ClubGiftConfirmationDialog.as   # Gift confirmation
├── ClubExtendController.as        # Membership extension
├── ClubExtendConfirmationDialog.as
├── ClubBuyOfferData.as            # Purchase data
├── ClubBuyDialog.as               # Purchase dialog
├── ClubBuyConfirmationDialog.as
└── ClubBenefitsDialog.as          # Benefits window
```

### Catalog Purse (Currency)
```
src/com/sulake/habbo/catalog/purse/
├── Purse.as                       # Main purse (credits, activity points)
├── ActivityPointTypeEnum.as       # Currency type constants
└── PurseEvent.as                 # Purse change events
```

### Inventory Club Events
```
src/com/sulake/habbo/inventory/events/
└── HabboInventoryHabboClubEvent.as
```

### Inventory Purse (Club Days)
```
src/com/sulake/habbo/inventory/purse/
└── Purse.as                       # Club days, VIP status
```

### Toolbar Extensions
```
src/com/sulake/habbo/toolbar/extensions/
├── purse/PurseClubArea.as
├── ClubDiscountPromoExtension.as
├── CitizenshipVipDiscountPromoExtension.as
└── VideoOfferExtension.as
```

## Club Levels

### HabboClubLevelEnum

```actionscript
public class HabboClubLevelEnum {
    public static const NO_CLUB:int = 0;   // No membership
    public static const CLUB:int = 1;       // Standard HC
    public static const VIP:int = 2;        // VIP member
}
```

### Level Determination Logic

From `HabboInventory`:

| Condition | Level |
|-----------|-------|
| `clubDays == 0 && clubPeriods == 0` | NO_CLUB (0) |
| `has club days but not VIP` | CLUB (1) |
| `isVIP == true` | VIP (2) |

## Purse System (Catalog)

The catalog purse manages currencies and club subscription data.

### Purse Class (Catalog)

**File:** `src/com/sulake/habbo/catalog/purse/Purse.as`

```actionscript
// Currency
credits:int                        // Primary currency

// Activity Points (Dictionary: type -> amount)
activityPoints:Dictionary           
getActivityPointsForType(type:int):int

// Club
clubDays:int              // Days remaining
clubPeriods:int          // Complete months
pastClubDays:int         // Past club days (for gifts)
pastVipDays:int         // Past VIP days (for gifts)
isVIP:Boolean           // VIP status
hasClubLeft:Boolean     // Has club remaining

// Expiration
isExpiring:Boolean      // Club expiring soon
minutesUntilExpiration:int
minutesSinceLastModified:int
```

### ActivityPointTypeEnum

```actionscript
// Currency Types
DUCKET = 0                  // Default activity points
SUBSCRIPTION_GIFT_POINTS = 3
LOYALTY = 5                // Diamonds/Loyalty points
SEASONAL_1 = 101           // Seasonal currency 1
SEASONAL_2 = 102           // Seasonal currency 2
SEASONAL_3 = 103           // Seasonal currency 3
SEASONAL_4 = 104           // Seasonal currency 4
SEASONAL_5 = 105           // Seasonal currency 5

// No-op (hidden)
NO_OP_1 = 1
NO_OP_2 = 2
NO_OP_4 = 4
```

### Icon Style Mapping

```actionscript
// getIconStyleFor(type, config, isBig)
// Returns icon style ID for currency display

DUCKET:         32 (big), 33 (small)
LOYALTY:        41/42 (big/small) if diamonds.enabled
                 53/54 (big/small) if !diamonds.enabled
SEASONAL:       Looked up from config: "currencyiconstyle.big.101"
-1 (credits):   34 (big), 35 (small)
```

### Is Visible Check

```actionscript
ActivityPointTypeEnum.isVisible(type:int):Boolean
// Returns false for NO_OP_1, NO_OP_2, NO_OP_4
// Returns true for all other types
```

## Purse System (Inventory)

The inventory purse tracks club subscription status separately.

### Purse Class (Inventory)

**File:** `src/com/sulake/habbo/inventory/purse/Purse.as`

```actionscript
// Club Status
clubDays:int                    // Days remaining
clubPeriods:int               // Complete months
clubPastPeriods:int            // For gift calculation
clubHasEverBeenMember:Boolean // Has ever been a member
isVIP:Boolean                 // VIP status
isExpiring:Boolean           // Club expiring
citizenshipVipIsExpiring:Boolean // VIP expiring

// Expiration Tracking
minutesUntilExpiration:int
minutesSinceLastModified:int
lastUpdated:int               // Timestamp

// Computed
// minutesUntilExpiration = max(0, minutesUntilExpiration - (now - lastUpdated) / minute)
```

## Club Benefits

### UI Elements Showing Club Status

| Location | Component |
|----------|-----------|
| Toolbar | PurseClubArea |
| Me Menu | Club badge display |
| Avatar Info | Club indicator |
| Catalog | Club-only items |

### Club-Gated Features

| Feature | Required Level |
|---------|---------------|
| Club dances | CLUB |
| VIP rooms | VIP |
| Extended chat | CLUB |
| VIP commands | VIP |
| HC-only furniture | CLUB |
| VIP furniture | VIP |
| Extended offers | VIP |

### Club Benefits Dialog

**File:** `ClubBenefitsDialog.as`

Shows the "vip_benefits" window with:
- List of available benefits
- How to upgrade
- Current status

## Subscription Flow

### Purchase Flow

```
1. User clicks "Get Club"
   ↓
2. Request offers:
   GetHabboClubOffersMessageComposer
   ↓
3. Server returns offers:
   HabboClubOffersMessageEvent
   ↓
4. Display ClubBuyDialog
   with available packages
   ↓
5. User selects package
   ↓
6. Confirm purchase:
   PurchaseFromCatalogComposer
   ↓
7. Server confirms:
   PurchaseOKMessageEvent
   ↓
8. Update purse:
   ScrSendUserInfoMessageParser
   ↓
9. Broadcast:
   HabboInventoryHabboClubEvent
```

### Message IDs

**Incoming:**
| ID | Event | Description |
|----|-------|-------------|
| 2405 | `HabboClubOffersMessageEvent` | Available club offers |
| 3964 | `HabboClubExtendOfferMessageEvent` | Extension offers |
| 2616 | `ScrSendUserInfoMessageParser` | Subscription data |

**Outgoing:**
| ID | Composer | Description |
|----|----------|-------------|
| 2404 | `GetHabboClubOffersMessageComposer` | Request offers |
| 2462 | `GetHabboClubExtendOfferMessageComposer` | Request extension |
| ??? | `ExtendClubMembershipComposer` | Extend subscription |

### Extend/Upgrade Flow

```
1. Request extension offers:
   GetHabboClubExtendOfferMessageComposer
   ↓
2. Server returns extension offers:
   HabboClubExtendOfferMessageParser
   ↓
3. Show extension options
   ↓
4. User confirms:
   ExtendClubMembershipComposer
   ↓
5. Confirmation and purse update
```

## Club Gifts System

### Components

| Component | Purpose |
|-----------|---------|
| `ClubGiftController` | Manages gift selection |
| `ClubGiftWidget` | UI for gift selection |
| `ClubGiftConfirmationDialog` | Confirm dialog |

### Gift Eligibility

Gifts available based on:
- `pastClubDays` - Days as Club member
- `pastVipDays` - Days as VIP member

**Calculation:**
- New gift tier every 31 days
- VIP members get separate VIP-specific gifts
- Gift info fetched via `GetClubGiftInfo` composer

### Gift Message Flow

```
1. Request gift info:
   GetClubGiftInfo (outgoing)
   ↓
2. Server returns available gifts:
   ClubGiftInfoMessageEvent
   ↓
3. Display in ClubGiftWidget
   ↓
4. User selects gift:
   SelectClubGiftComposer
   ↓
5. Gift added to inventory:
   ClubGiftReceivedEvent
```

## Events

### HabboInventoryHabboClubEvent

**Event Constant:**
```actionscript
HIHCE_HABBO_CLUB_CHANGED  // "HIHCE_HABBO_CLUB_CHANGED"
```

**Constructor:**
```actionscript
new HabboInventoryHabboClubEvent(
    isExpiring:Boolean = false,
    vipIsExpiring:Boolean = false
)
```

### PurseEvent (Catalog)

Fired when currency/points change:

```actionscript
new PurseEvent(
    type:String,           // Event type
    balance:int,           // New balance
    activityPointType:int, // Type of activity points
    isCredits:Boolean = false,
    isActivityPoints:Boolean = false
)
```

### Event Flow

```
1. Server sends:
   ScrSendUserInfoMessageParser
   (productName: "habbo_club" or "club_habbo")
   ↓
2. IncomingMessages.onClubStatus()
   ↓
3. HabboInventory._Str_23808()
   Updates purse state
   ↓
4. Dispatch:
   HabboInventoryHabboClubEvent(HIHCE_HABBO_CLUB_CHANGED)
```

### Event Listeners

| Component | Action |
|-----------|--------|
| MeMenuWidget | Update UI |
| MeMenuWidgetHandler | Handle subscription changes |
| Toolbar | Update club display |
| ChatInputWidget | Show VIP-only commands |
| AvatarInfoWidget | Show club badge |

## Club Discount Extensions

### Toolbar Extensions

| Extension | Purpose |
|-----------|---------|
| `ClubDiscountPromoExtension` | Show discount offers |
| `CitizenshipVipDiscountPromoExtension` | VIP discounts |
| `VideoOfferExtension` | Video ad offers (VIP) |

### Check Logic

```actionscript
// ClubDiscountPromoExtension
toolbar.inventory.clubLevel == HabboClubLevelEnum.VIP

// VideoOfferExtension  
toolbar.inventory.clubLevel == VIP && 
  toolbar.getBoolean("club.membership.extend.vip.promotion.enabled")
```

## Club Catalog Widgets

### ClubBuyCatalogWidget

**File:** `catalog/viewer/widgets/ClubBuyCatalogWidget.as`

Displays club purchase options.

### ClubGiftWidget

**File:** `catalog/viewer/widgets/ClubGiftWidget.as`

Allows selecting monthly club gifts.

## Feature Gating Examples

### MeMenu Dances

```actionscript
// In MeMenuWidget.as
allowHabboClubDances = _local_7._Str_23338;  // From server

// Usage
if (allowHabboClubDances && clubLevel >= CLUB) {
    showDances();
}
```

### Chat Input

```actionscript
// In RoomChatInputView.as
if (_local_7.isHcOnly && sessionData.clubLevel >= CLUB) {
    // Show HC-only commands
}
```

### Room Creation

```actionscript
// In RoomCreateViewCtrl.as
_layouts.push(new RoomLayout(VIP, 104, "vip_room"));  // VIP-only layout
```

## Catalog Type Check

```actionscript
// In various catalog widgets
catalog.catalogType == CatalogType.BUILDER  // Builders Club
// (Habbo Club uses default CatalogType.NORMAL)
```

## Getting Purse from Catalog

```actionscript
// Get catalog purse
var purse:IPurse = habboCatalog.getPurse();

// Check credits
purse.credits

// Check activity points (e.g., duckets)
purse.getActivityPointsForType(ActivityPointTypeEnum.DUCKET)

// Check club status
purse.clubDays
purse.clubPeriods
purse.isVIP
purse.hasClubLeft
```

## Configuration Keys

```actionscript
// Club-related
club.membership.extend.vip.promotion.enabled  // VIP promo

// Currency
diamonds.enabled  // Show diamonds vs loyalty

// Other
// (See Configuration.md for full list)
```

## Integration Summary

```
Habbo Club System
    ├── SessionDataManager (clubLevel)
    ├── HabboInventory (club days)
    │   └── Purse (inventory) - clubDays, VIP status
    ├── HabboCatalog
    │   └── Purse (catalog) - credits, activity points
    │       └── ActivityPointTypeEnum
    ├── ClubBuyDialog
    ├── ClubGiftWidget
    ├── ClubOfferHandler
    ├── Toolbar
    │   └── PurseClubArea
    └── Widgets
        ├── MeMenuWidget
        ├── ChatInputWidget
        └── AvatarInfoWidget
```
