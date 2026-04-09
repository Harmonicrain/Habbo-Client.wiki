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
├── ClubBuyOfferData.as             # Purchase data
├── ClubBuyDialog.as                # Purchase dialog
├── ClubBuyConfirmationDialog.as
└── ClubBenefitsDialog.as           # Benefits window
```

### Inventory Club Events
```
src/com/sulake/habbo/inventory/events/
└── HabboInventoryHabboClubEvent.as
```

### Inventory Purse
```
src/com/sulake/habbo/inventory/purse/
└── Purse.as                       # Currency & club days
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
- 2405: `HabboClubOffersMessageEvent`
- 3964: `HabboClubExtendOfferMessageEvent`
- 2616: `ScrSendUserInfoMessageParser` (subscription data)

**Outgoing:**
- 2404: `GetHabboClubOffersMessageComposer`
- 2462: `GetHabboClubExtendOfferMessageComposer`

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

## Purse System

### Purse (Inventory)

**File:** `src/com/sulake/habbo/inventory/purse/Purse.as`

**Properties:**
```actionscript
clubDays:int           // Days remaining
clubPeriods:int        // Complete months
clubPastPeriods:int    // For gift calculation
isVIP:Boolean         // VIP status
hasClubLeft:Boolean   // Has ever had club
```

**Derived Values:**
```actionscript
hasClubLeft = (clubDays > 0) || (clubPeriods > 0)
```

## Events

### HabboInventoryHabboClubEvent

**Event Constant:**
```actionscript
HIHCE_HABBO_CLUB_CHANGED  // "HIHCE_HABBO_CLUB_CHANGED"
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
