# Notifications

The Notifications system handles all user notifications in the Habbo client, from simple toast messages to modal dialogs and activity feeds.

## File Locations

### Core Components
```
src/com/sulake/habbo/notifications/
├── HabboNotifications.as              # Main component
├── IHabboNotifications.as            # Interface
├── NotificationType.as               # Notification type constants
├── NotificationPopup.as             # MOTD popup
└── IncomingMessages.as              # Message handlers
```

### Singular Notifications (Toast/Popup)
```
src/com/sulake/habbo/notifications/singular/
├── SingularNotificationController.as  # Toast queue manager
├── HabboNotificationViewManager.as   # Toast display
├── HabboNotificationItemView.as      # Individual toast
├── HabboNotificationItem.as          # Toast data
├── HabboNotificationItemStyle.as     # Toast styling
├── HabboAlertDialogManager.as        # Alert dialogs
├── MOTDNotification.as              # Message of day
├── ClubGiftNotification.as           # Club gift
└── SafetyLockedNotification.as       # Account security
```

### Feed/Activity Stream
```
src/com/sulake/habbo/notifications/feed/
├── NotificationController.as        # Feed manager
├── NotificationView.as             # Feed UI
├── FeedSettings.as                  # Feed settings
├── StateController.as               # Visibility states
└── view/content/
    ├── FeedEntity.as                # Feed item
    └── EntityFactory.as             # Item factory
```

### Communication Handlers
```
src/com/sulake/habbo/communication/messages/
├── incoming/notifications/          # Incoming events
└── parser/notifications/            # Message parsers
```

## Architecture

```
HabboNotifications (Component)
├── SingularNotificationController
│   ├── HabboNotificationViewManager
│   │   └── HabboNotificationItemView
│   ├── HabboNotificationItem
│   ├── HabboAlertDialogManager
│   ├── ClubGiftNotification
│   ├── SafetyLockedNotification
│   └── MOTDNotification
├── NotificationController (Feed)
│   ├── NotificationView
│   ├── StateController
│   └── FeedEntity
└── NotificationPopup
```

## Notification Types

### NotificationType Constants

| Type | Description |
|------|-------------|
| `FRIENDOFFLINE` | Friend went offline |
| `FRIENDONLINE` | Friend came online |
| `ACHIEVEMENT` | Achievement unlocked |
| `BADGE_RECEIVED` | Received a badge |
| `INFO` | General info |
| `RESPECT` | Received respect |
| `CLUB` | Club-related |
| `PETLEVEL` | Pet leveled up |
| `CLUBGIFT` | Club gift available |
| `BUYFURNI` | Furniture purchased |
| `VIP` | VIP notification |
| `SOUNDMACHINE` | jukebox song added |

## Main Classes

### HabboNotifications

**Responsibilities:**
- Main component orchestrating all notification types
- Manages both singular (toast) and feed notifications
- Handles server message routing

**Key Dependencies:**
- `IIDHabboWindowManager`
- `IIDHabboLocalizationManager`
- `IIDHabboCatalog`
- `IIDHabboToolbar`
- `IIDSessionDataManager`

**Key Methods:**
```actionscript
showNotification(type:String, params:Map=null):void
addSongPlayingNotification(songName:String, artist:String):void
```

### SingularNotificationController

Manages the toast notification queue and display:

**Features:**
- Queue-based display (one at a time)
- Configurable display duration
- Fade in/out animations
- Internal link handling
- Object pooling for performance

**Key Methods:**
```actionscript
addItem(type:String, content:String, style:Object):void
addSongPlayingNotification(songName:String, artist:String):void
showClubGiftNotification():void
showSafetyLockedNotification():void
showModerationDisclaimer():void
```

### HabboNotificationViewManager

**Responsibilities:**
- Manages vertical positioning of toasts
- Controls fade animations
- Handles screen space calculation
- Manages update loop for animations

**Constants:**
```actionscript
ITEM_HEIGHT = 70
SIDE_MARGIN = 5
```

**States:**
- `STATE_IDLE` - Not visible
- `STATE_FADE_IN` - Appearing
- `STATE_DISPLAY` - Fully visible
- `STATE_FADE_OUT` - Disappearing

### HabboAlertDialogManager

Handles system alert dialogs:
- Moderator messages
- User bans
- Hotel closing/maintenance
- Caution messages

## Feed System

### NotificationController

Manages the activity feed/stream panel:
- Toggle visibility
- Add feed items
- Execute actions from feed

### NotificationView

**Pane Types:**
- `PANE_NOTIFICATIONS` - General notifications
- `PANE_STREAM` - Activity stream
- `PANE_INFO` - Informational
- `PANE_SETTINGS` - Feed settings
- `PANE_STATUS` - Connection status

**Visibility States:**
- `VIEW_STATE_HIDDEN` - Hidden
- `VIEW_STATE_MINIMIZED` - Minimized (icon only)
- `VIEW_STATE_MAXIMIZED` - Full panel

### FeedSettings

```actionscript
FEED_SECTION_URGENT = 0
FEED_SECTION_ACTIONS = 1
FEED_SECTION_PERSISTENT = 2
FEED_SECTION_NOTIFICATIONS = 3

FEED_CATEGORY_ME = 0
FEED_CATEGORY_FRIENDS = 1
FEED_CATEGORY_HOTEL = 2
```

### FeedEntity

Base class for feed items:
- Title and message
- Timestamp
- Icon
- Action button
- Decoration

## Layout Files

### Toast Layout (`layout_notification_xml`)
```
notification_text      # Main message
notification_icon     # Icon container
notification_icon_static  # Fallback icon
```

### Popup Layout (`layout_notification_popup_xml`)
```
message          # Main text area
action           # Action button
link             # Clickable link
illustration     # Decorative image
```

### Club Gift (`club_gift_notification_xml`)
```
open_catalog_button  # Go to catalog
cancel_link      # Dismiss
club_icon        # Club badge
```

## Server Events

### Incoming Message Handlers

| Event | Handler | Description |
|-------|---------|-------------|
| `RoomUserRespect` | onRespectNotification | Respect received |
| `HabboAchievementNotificationMessageEvent` | onLevelUp | Achievement |
| `ClubGiftNotificationEvent` | onClubGiftNotification | Gift available |
| `ModeratorMessageEvent` | onModMessageEvent | Mod message |
| `HabboActivityPointNotificationMessageEvent` | onActivityPointNotification | Points |
| `UserBannedMessageEvent` | onUserBannedMessageEvent | Banned |
| `HotelClosesAndWillOpenAtEvent` | onHotelClosed | Hotel closed |
| `MOTDNotificationEvent` | onMOTD | Message of day |
| `RecyclerFinishedEvent` | onRecyclerFinished | Recycler done |
| `PetLevelNotificationEvent` | onPetLevelNotification | Pet level up |
| `AccountSafetyLockStatusChangeMessageEvent` | onAccountSafetyLockStatusChanged | Lock change |

## Styling Configuration

### Notifications Config (`habbo_notifications_config_xml`)

Loaded at startup, contains:
- Icon assets per type
- Fade duration
- Display time
- Position offsets
- Background styles

### Style Properties (HabboNotificationItemStyle)

```actionscript
_icon              # Icon asset name
_internalLink     # Internal link target
_iconSrc          # External image URL
_iconAssetUri     # Asset library URI
```

## Display Flow

### Toast Notification Flow
1. Server sends event → `HabboNotifications` receives
2. Calls `SingularNotificationController.addItem()`
3. Item added to queue
4. `HabboNotificationViewManager` picks next when space available
5. Toast fades in → displays → fades out
6. Pooled for reuse

### Popup Notification Flow
1. MOTD or special notification received
2. Creates modal frame (`NotificationPopup`)
3. Displays centered with backdrop
4. User clicks action/dismiss
5. Frame closes

### Alert Dialog Flow
1. Moderator message or ban received
2. `HabboAlertDialogManager` creates alert
3. Shows system-style dialog
4. User acknowledges
5. Connection may be terminated (bans)

## Integration

### Dependencies

```actionscript
IIDHabboInventory
IIDHabboFriendList
IIDSessionDataManager
IIDHabboCommunicationManager
IIDRoomEngine
IIDHabboCatalog
IIDHabboToolbar
IIDHabboLocalizationManager
IIDHabboWindowManager
IIDHabboRoomSessionManager
IIDHabboHelp
```

### Systems Using Notifications

| System | Usage |
|--------|-------|
| HabboSoundManager | Song playing notifications |
| HabboQuestEngine | Quest notifications |
| Catalog | Purchase confirmations |
| Inventory | Item received |
| Messenger | New messages |
| RoomEngine | Room events |

### Toolbar Integration

- Club Gift Notification attaches to toolbar extension view
- Position calculated based on toolbar height
- Listens to `ExtensionViewEvent.EVE_EXTENSION_VIEW_RESIZED`

### Sound Manager

```actionscript
// Playing notification sound
this._notifications.addSongPlayingNotification(songName, artist);
```

## Queue Management

### SingularNotificationController Queue Logic

1. **Add Item**: Push to pending queue
2. **Process Queue**: If view manager idle, take next item
3. **Check Space**: `_Str_19647()` checks if more fit on screen
4. **Display**: Show with fade in animation
5. **Timeout**: Auto-fade after display duration
6. **Recycle**: Return view to pool

### Display Priorities

1. Urgent (bans, warnings)
2. Achievements
3. Social (friend online/offline)
4. General info

## Moderation Features

### HabboAlertDialogManager Alerts

| Type | Description |
|------|-------------|
| Moderator Message | Generic mod message |
| Moderator Caution | Warning from mod |
| User Ban | Account suspended |
| Hotel Closed | Maintenance |
| Hotel Closing | Will close soon |

### Moderation Disclaimer

Shows disclaimer when:
- Opening mod tool
- Entering certain rooms

## Configuration

### Display Settings

- Toast display time: Configurable per type
- Max visible toasts: Screen height dependent
- Fade duration: Default ~300ms
- Queue processing: Sequential, not parallel

### Feed Settings

- Enable/disable per category
- Filter by type
- Sort order
- Auto-refresh interval
