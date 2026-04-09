# Friend Bar

The Friend Bar is a horizontal bar that displays online friends and provides quick access to messenger and friend management. It's a streamlined alternative to the full Friend List.

## File Locations

### Main Component
```
src/com/sulake/habbo/friendbar/
├── HabboFriendBar.as                # Main component
├── IHabboFriendBar.as              # Interface
└── IHabboEpicPopupView.as         # Popup view interface
```

### View Layer
```
src/com/sulake/habbo/friendbar/view/
├── HabboFriendBarView.as           # Main view
├── IHabboFriendBarView.as          # View interface
├── AbstractView.as                 # Base view
└── tabs/
    ├── Tab.as                      # Base tab
    ├── FriendEntityTab.as         # Friend tab (old)
    ├── NewFriendEntityTab.as      # Friend tab (new)
    ├── FriendRequestTab.as        # Single request
    ├── FriendRequestsTab.as       # Multiple requests
    ├── AddFriendsTab.as           # Add friends
    └── tokens/
        ├── Token.as               # Notification token base
        ├── MessengerToken.as      # Message notification
        ├── RoomEventToken.as     # Room event notification
        └── AchievementToken.as   # Achievement notification
```

### Data Layer
```
src/com/sulake/habbo/friendbar/data/
├── HabboFriendBarData.as          # Data management
├── IFriendEntity.as               # Friend interface
├── FriendEntity.as                # Friend implementation
├── IFriendRequest.as              # Request interface
└── FriendRequest.as               # Request implementation
```

### Events
```
src/com/sulake/habbo/friendbar/events/
├── FriendBarUpdateEvent.as        # Friends updated
├── FriendBarResizeEvent.as        # Bar resized
├── FriendBarSelectionEvent.as     # Friend selected
├── FriendRequestUpdateEvent.as    # Requests updated
├── NewMessageEvent.as             # New message
├── NotificationEvent.as           # Notification received
└── ActiveConversationsCountEvent.as
```

### Landing View
```
src/com/sulake/habbo/friendbar/landingview/
├── HabboLandingView.as           # Hotel view
├── widget/                       # Landing widgets
└── layout/                       # Layout management
```

## Architecture

```
HabboFriendBar (Component)
    ├── HabboFriendBarData
    │   ├── Communication Handler
    │   └── Messenger Integration
    ├── HabboFriendBarView
    │   ├── FriendEntityTab[]
    │   ├── FriendRequestTab
    │   ├── AddFriendsTab
    │   └── Toolbar (messenger, find friends)
    ├── HabboLandingView
    ├── HabboTalent
    ├── HabboEpicPopupView
    └── GroupForumController
```

## Main Classes

### HabboFriendBar

**Responsibilities:**
- Initializes all sub-components
- Manages visibility
- Coordinates data and view

**Key Properties:**
- `visible` - Show/hide friend bar

### HabboFriendBarView

**Responsibilities:**
- Renders friend bar UI
- Manages friend tabs
- Handles user interactions
- Loads avatar images

**Key Constants:**
```actionscript
TAB_WIDTH = 127 pixels
WINDOW_LAYER_INDEX = 1
COLLAPSED_MARGIN = 150 pixels
NEW_BAR_BOTTOM_OFFSET = 1
NEW_BAR_RIGHT_MARGIN = 16
```

**Key Methods:**
```actionscript
populate():void           # Build tab list
buildUserInterface():void # Create window
selectTab(tab:Tab):void   # Select friend
deSelect():void          # Deselect
```

### HabboFriendBarData

**Responsibilities:**
- Manages friend list data
- Handles server communication
- Processes notifications
- Integrates with messenger

**Key Methods:**
```actionscript
get numFriends():int
getFriendAt(index:int):IFriend
getFriendByID(id:int):IFriend
followToRoom(id:int):void      # Visit room
startConversation(id:int):void # Open chat
findNewFriends():void          # Find friends
```

## Friend Display

### FriendEntityTab / NewFriendEntityTab

**Display Elements:**
- Avatar canvas (head only)
- Username label (cropped)
- Online/offline indicator
- Notification icons

### Friend Data (IFriendEntity)

```actionscript
interface IFriendEntity {
    function get id():int;
    function get name():String;
    function get gender():int;
    function get online():Boolean;
    function get allowFollow():Boolean;
    function get figure():String;
    function get categoryId():int;
    function get motto():String;
    function get lastAccess():String;
    function get realName():String;
    function get notifications():Vector.<IFriendNotification>;
}
```

### Avatar Loading

```actionscript
// Scale and set type
AvatarScaleType.LARGE      # Full size
AvatarSetType.HEAD         # Head only

// Load callback
IAvatarImageListener.avatarImageReady()
```

## Tab Types

### Friend Tabs
| Tab Class | Description |
|-----------|-------------|
| `FriendEntityTab` | Legacy friend display |
| `NewFriendEntityTab` | Modern friend display |

### Request Tabs
| Tab Class | Description |
|-----------|-------------|
| `FriendRequestTab` | Single pending request |
| `FriendRequestsTab` | Multiple requests badge |
| `NewFriendRequestTab` | New request tab |

### Action Tabs
| Tab Class | Description |
|-----------|-------------|
| `AddFriendsTab` | Find new friends |
| `NewOpenMessengerTab` | Open messenger |

## Notification Tokens

### Token Types

| Token | Type ID | Description |
|-------|---------|-------------|
| `MessengerToken` | -1 | New instant message |
| `RoomEventToken` | 0 | Room event happening |
| `AchievementToken` | 1 | Achievement unlocked |
| `QuestToken` | 2 | Quest available |
| `GameToken` | 3 | Playing a game |
| `GameInviteToken` | 5 | Game invite received |

## Events

### Internal Events

| Event | Constant | Description |
|-------|----------|-------------|
| FriendBarUpdateEvent | `FBE_UPDATED` | Friends changed |
| FriendRequestUpdateEvent | `FBE_REQUESTS` | Requests changed |
| NewMessageEvent | `FBE_MESSAGE` | New message |
| NotificationEvent | `FBE_NOTIFICATION_EVENT` | Notification |
| ActiveConversationsCountEvent | `AMC_EVENT` | Chat count |
| FriendBarResizeEvent | `FBE_BAR_RESIZE_EVENT` | Resized |
| FriendBarSelectionEvent | `SELECTED` | Friend selected |

### Server Events

| Event Handler | Server Event | Description |
|---------------|--------------|-------------|
| `onFriendListUpdate` | `FriendListUpdateEvent` | Full update |
| `onFriendsListFragment` | `FriendListFragmentMessageEvent` | Partial |
| `_Str_22480` | `FriendRequestsEvent` | Requests list |
| `_Str_16886` | `NewFriendRequestEvent` | New request |
| `_Str_24044` | `FindFriendsProcessResultEvent` | Find result |
| `onRoomInvite` | `RoomInviteEvent` | Room invite |
| `onGameInvite` | `GameInviteMessageEvent` | Game invite |
| `onFriendNotification` | `FriendNotificationEvent` | Status change |
| `onNewConsoleMessage` | `NewConsoleMessageEvent` | Chat message |

## Layout Structure

### Main Bar (new_bar_xml)

```
friendbar_border (container)
├── list (IItemListWindow)
│   └── tabs (horizontal)
│       ├── friend_entity_tab[]
│       ├── friend_request_tab
│       └── add_friends_tab
├── header
├── friendtools (bottom toolbar)
│   ├── icon_messenger (toggle)
│   ├── icon_all_friends (toggle)
│   └── icon_find_friends (button)
└── collapse_left / collapse_right
```

### Friend Tab Layout

```
tab_container
├── avatar_canvas
├── name_label
├── status_icon
└── notification_icon
```

## Quick Actions

### From Friend Tab

| Action | Button | Function |
|--------|--------|----------|
| Message | `btn_message` | Open chat |
| Visit | `btn_visit` | Visit room |
| Profile | `button_profile` | View profile |
| Game | `btn_game` | Open games |
| Chat | `btn_chat` | Start chat |

### From Toolbar

| Icon | Action |
|------|--------|
| Messenger | Toggle messenger window |
| All Friends | Toggle friend list |
| Find Friends | Open search |

## Integration

### Dependencies

```actionscript
IIDHabboCommunicationManager
IIDHabboFriendsList
IIDHabboMessenger
IHabboTracking
IIDHabboWindowManager
```

### Friend List Integration (IHabboFriendsList)

```actionscript
openFriendList():void
openFriendRequests():void
openFriendSearch():void
close():void
isOpen():Boolean
currentTabId():int
acceptFriendRequest(id:int):void
declineFriendRequest(id:int):void
```

### Messenger Integration (IHabboMessenger)

```actionscript
startConversation(userId:int):void
toggleMessenger():void
isOpen():Boolean
closeConversation(userId:int):void
```

### Session Data

```actionscript
// Persist collapse state
setFriendBarState(collapsed:Boolean)

// Listen for preference changes
SessionDataPreferencesEvent.APUE_UPDATED
```

### Toolbar

- Gets toolbar rectangle for positioning
- Dispatches resize events

## Visibility States

### Bar States

| State | Description |
|-------|-------------|
| Expanded | Show all friend tabs |
| Collapsed | Show toggle button only |

### Tab States

| State | Description |
|-------|-------------|
| Normal | Default display |
| Selected | Friend clicked, actions visible |
| Hover | Mouse over |
| Notification | Has pending notification |

## Collapse/Expand

### Behavior

1. User clicks collapse button
2. Bar shrinks to show only toggle
3. State persisted to session data
4. On expand, restore previous state

### Constants

```actionscript
COLLAPSED_MARGIN = 150  # Width when collapsed
NEW_BAR_RIGHT_MARGIN = 16  # Right margin
```

## Performance

### Avatar Caching

- Avatars cached for quick display
- Load callbacks handle async loading
- Dispose unused avatars

### Tab Pooling

- Tabs created on demand
- Recycled when friend goes offline
- Reduces memory usage
