# Toolbar

The Toolbar is a core UI component that provides bottom-bar navigation and access to all main Habbo features. It integrates with many systems to display real-time information.

## File Locations

### Main Component
```
src/com/sulake/habbo/toolbar/
├── HabboToolbar.as                    # Main component
├── IHabboToolbar.as                   # Interface
├── HabboToolbarIconEnum.as            # Icon identifiers
├── HabboToolbarEnum.as               # Visibility states
├── ToolbarView.as                    # Old toolbar view
├── BottomBarLeft.as                  # Primary toolbar view
├── ExtensionView.as                   # Extensions panel
├── MeMenuController.as               # Old Me menu
├── MeMenuNewController.as            # New Me menu
└── (extensions)/                     # Extension implementations
```

### Bootstrap & Interface ID
- `src/HabboToolbarCom.as` - Asset manifest
- `src/com/sulake/bootstrap/HabboToolbarBootstrap.as` - Bootstrap
- `src/com/sulake/iid/IIDHabboToolbar.as` - Interface ID

### Binary Layout Assets
- `HabboToolbarCom_toolbar_view_xml.bin`
- `HabboToolbarCom_bottom_bar_left_xml.bin`
- `HabboToolbarCom_me_menu_view_xml.bin`
- `HabboToolbarCom_me_menu_new_view_xml.bin`
- `HabboToolbarCom_purse_xml.bin`
- `HabboToolbarCom_settings_xml.bin`

## Architecture

### Component Structure

```
HabboToolbar (Component)
    ├── BottomBarLeft / ToolbarView (Main View)
    │   └── MeMenuController / MeMenuNewController
    ├── ExtensionView
    │   ├── PurseAreaExtension
    │   ├── SettingsExtension
    │   ├── SeasonalCurrencyIndicator
    │   ├── ClubPromoExtension
    │   └── (other extensions)
    └── Child Components
        ├── HabboPhoneNumber
        ├── HabboNuxDialogs
        └── HabboCampaigns
```

### Icon Types (HabboToolbarIconEnum)

| Icon ID | Feature |
|---------|---------|
| `NAVIGATOR` | Room browser |
| `CATALOGUE` | Shop |
| `INVENTORY` | Furniture inventory |
| `MEMENU` | User menu |
| `ROOMINFO` | Room info |
| `MEMAIL` | Mini mail |
| `QUESTS` | Quests/achievements |
| `GAMES` | Game center |
| `CAMERA` | Photo camera |
| `MODTOOL` | Moderator tools |

### Visibility States (HabboToolbarEnum)

| State | Description |
|-------|-------------|
| `HTE_STATE_HOTEL_VIEW` | Hotel view - toolbar visible |
| `HTE_STATE_ROOM_VIEW` | Inside a room - toolbar visible |
| `HTE_STATE_GAME_CENTER_VIEW` | Game center - toolbar visible |
| `HTE_STATE_HIDDEN` | Completely hidden |
| `HTE_STATE_COLLAPSED` | Collapsed mode |

## Main Classes

### HabboToolbar

**Responsibilities:**
- Manages toolbar visibility and icon states
- Coordinates extension views
- Handles icon click events
- Updates badge counts from various systems

**Key Properties:**
- `_windowManager` - Window management
- `_communication` - Server connection
- `_catalog` - Catalog/purse integration
- `_inventory` - Inventory items
- `_messenger` - Mini mail notifications
- `_questEngine` - Quest badges

**Key Methods:**
```actionscript
getIconLocation(iconId:String):Rectangle
updateVisibility(state:String):void
setAssetUri(uri:String):void
```

### BottomBarLeft

Primary toolbar view implementation:
- Creates bottom-aligned bar with icons
- Manages Me menu toggle
- Handles icon hover states and tooltips

### ExtensionView

Manages right-side extensions that appear above the toolbar:
- Currency display (purse)
- Settings menu
- Promotional banners
- Club status

## Me Menu System

The Me Menu provides access to user profile and settings.

### Controllers

| Class | Layout | Description |
|-------|--------|-------------|
| `MeMenuController` | `me_menu_view_xml` | Legacy Me menu |
| `MeMenuNewController` | `me_menu_new_view_xml` | Modern Me menu |

### Menu Items

| ID | Action |
|----|--------|
| `profile` | Open extended profile |
| `minimail` | Open mini mail |
| `rooms` | View own rooms |
| `talents` | Open talent track |
| `settings` | Open settings menu |
| `achievements` | View achievements |
| `guide` | Open guide tool |
| `clothes` | Open avatar editor |
| `forums` | Open group forums |

## Events

### Toolbar Events (HabboToolbarEvent)

| Constant | Description |
|----------|-------------|
| `HTE_TOOLBAR_CLICK` | Toolbar icon clicked |
| `HTE_ICON_CAMERA` | Camera icon clicked |
| `HTE_RESIZED` | Toolbar resized |
| `ICON_MODTOOL` | Mod tool icon clicked |
| `ROOMTOOLSMENU` | Room tools menu |

### Events Listened

| System | Event | Action |
|--------|-------|--------|
| Catalog | `CATALOG_INITIALIZED` | Enable catalog icon |
| Catalog | `CATALOG_NEW_ITEMS_SHOW` | Show badge |
| Inventory | `HUIUE_UNSEEN_ITEMS_CHANGED` | Update badges |
| Inventory | `HIHCE_HABBO_CLUB_CHANGED` | Update HC status |
| Messenger | `MMME_NEW` | Show mini mail badge |
| Quests | `QE_UACUE` | Show quest count |
| Session | `PERKS_UPDATED` | Initialize extensions |

## Extension System

### Available Extensions

| Extension ID | Purpose |
|-------------|---------|
| `PURSE` | Credits, duckets, diamonds |
| `SETTINGS` | Client settings |
| `PURSE_SEASONAL_CURRENCY` | Holiday currencies |
| `CLUB_PROMO` | Club promotions |
| `VIP_QUESTS` | VIP quest tracking |
| `VIDEO_OFFERS` | Video ad offers |
| `TARGETED_OFFER` | Special offers |
| `PHONE_NUMBER` | Phone verification |
| `LOGOUT_TOOLS` | Logout buttons |

### Extension Initialization

Extensions are created when `PerksUpdatedEvent.PERKS_UPDATED` is received:

```actionscript
createPurseAreaExtension()
createSettingsExtension()
createSeasonalCurrencyIndicator()
createClubDiscountPromoExtension()
createVideoOfferExtension()
```

## Configuration

### Icon Visibility Flags

| Config Key | Default | Description |
|-----------|---------|-------------|
| `games_icon_enabled` | true | Show games icon |
| `toolbar.hide.quests` | false | Hide quests icon |
| `toolbar.stories.enabled` | false | Show stories icon |
| `builders.club.enabled` | true | Show builder icon |
| `game.center.enabled` | true | Show games center |

## Integration Points

### Dependencies Required

```actionscript
IIDHabboConfigurationManager
IIDHabboCommunicationManager
IIDHabboWindowManager
IIDHabboCatalog
IIDHabboInventory
IIDHabboSoundManager
IIDSessionDataManager
IIDHabboMessenger
IIDHabboNavigator
IIDAvatarRenderManager
IIDHabboQuestEngine
```

### Systems Using Toolbar

| System | Usage |
|--------|-------|
| RoomUI | Sets visibility state |
| HabboInventory | Updates badges |
| HabboHelp | Anchors welcome screens |
| HabboQuestEngine | Quest tracking |
| CameraWidgetHandler | Camera events |
| MeMenuWidgetHandler | Me menu visibility |

### Link Events

The toolbar responds to URL links:
- `toolbar/memenu` - Toggle Me menu
- `toolbar/highlight/catalog` - Flash catalog icon
- `toolbar/highlight/navigator` - Flash navigator icon

## Styling

### Layout Structure

The toolbar uses XML layouts with:
- Grid-based icon arrangement
- Extension attachment points
- Me menu popup positioning
- Hover state styling
- Tooltip positioning

### Background Themes

- `bottom_background_border_xml` - Toolbar background
- Support for custom theme colors via window manager

## Initialization Flow

1. **Component Creation**: Create toolbar with context
2. **Dependency Wait**: Wait for window manager, catalog, etc.
3. **View Creation**: Create BottomBarLeft with assets
4. **Perks Load**: On `PERKS_UPDATED`, create all extensions
5. **Badge Sync**: Request current badge counts from subsystems
6. **Ready**: Toolbar ready for user interaction
