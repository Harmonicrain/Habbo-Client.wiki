# Friend List

The Friend List is a comprehensive window for managing friends, friend requests, and searching for new friends. It provides full CRUD operations for the user's social connections.

## File Locations

### Main Component
```
src/com/sulake/habbo/friendlist/
├── HabboFriendList.as            # Core implementation
├── IHabboFriendsList.as         # Public interface
└── RelationshipStatusEnum.as    # Relationship types
```

### Domain Layer
```
src/com/sulake/habbo/friendlist/domain/
├── Friend.as                    # Friend entity
├── FriendCategory.as           # Category (pagination)
├── FriendCategories.as         # All categories
├── FriendRequest.as           # Friend request
├── FriendListTabs.as          # Tab management
└── AvatarSearchResults.as      # Search results
```

### View Layer
```
src/com/sulake/habbo/friendlist/
├── FriendListView.as           # Main window
├── FriendListTabsView.as      # Tab headers
├── FriendsView.as             # Friends list
├── FriendRequestsView.as      # Requests list
├── SearchView.as              # Search interface
└── AlertView.as               # Dialogs
```

### Friend Bar (Related)
```
src/com/sulake/habbo/friendbar/
├── HabboFriendBar.as          # Friend bar component
├── view/HabboFriendBarView.as
└── data/HabboFriendBarData.as
```

## Architecture

```
HabboFriendList (Component)
    ├── FriendListView
    │   ├── FriendListTabsView
    │   │   ├── FriendsView
    │   │   │   └── FriendCategory (pages)
    │   │   ├── FriendRequestsView
    │   │   └── SearchView
    │   └── AlertView
    ├── FriendCategories
    │   └── FriendCategory[] (online, offline, custom)
    ├── FriendListTabs
    └── Messenger Integration
```

## Main Classes

### HabboFriendList

**Responsibilities:**
- Core component for friend management
- Implements `IHabboFriendsList` interface
- Handles server communication
- Coordinates views and data

**Key Dependencies:**
- `IHabboWindowManager`
- `IHabboCommunicationManager`
- `IHabboMessenger`
- `IHabboLocalizationManager`
- `IAvatarRenderManager`
- `ISessionDataManager`

**Key Methods:**
```actionscript
// View management
openFriendList():void
openFriendRequests():void
openFriendSearch():void
close():void
isOpen():Boolean
currentTabId():int

// Friend operations
getFriend(id:int):IFriend
canBeAskedForAFriend(id:int):Boolean
askForAFriend(id:int, name:String):Boolean

// Request management
acceptFriendRequest(id:int):void
acceptAllFriendRequests():void
declineFriendRequest(id:int):void
declineAllFriendRequests():void

// Relationship
getRelationshipStatus(id:int):int
setRelationshipStatus(id:int, status:int):void
```

### IHabboFriendsList Interface

```actionscript
public interface IHabboFriendsList extends IUnknown {
    function get events():IEventDispatcher;
    
    function canBeAskedForAFriend(userId:int):Boolean;
    function askForAFriend(userId:int, name:String):Boolean;
    function getFriend(userId:int):IFriend;
    
    function openFriendList():void;
    function openFriendRequests():void;
    function openFriendSearch():void;
    function close():void;
    function alignBottomLeftTo(point:Point):void;
    function isOpen():Boolean;
    function currentTabId():int;
    
    function getFriendCount(online:Boolean, offline:Boolean):int;
    function getFriendNames():Array;
    
    function acceptFriendRequest(userId:int):void;
    function acceptAllFriendRequests():void;
    function declineFriendRequest(userId:int):void;
    function declineAllFriendRequests():void;
    
    function getRelationshipStatus(userId:int):int;
    function setRelationshipStatus(userId:int, status:int):void;
    
    function get mainWindow():IWindowContainer;
    function get hasfriendsListInitialized():Boolean;
}
```

## Data Models

### Friend

```actionscript
class Friend implements IFriend, IDisposable {
    id:int
    name:String
    gender:int          # 0 = male, 1 = female
    online:Boolean
    followingAllowed:Boolean
    figure:String       # Avatar figure string
    motto:String
    lastAccess:String
    categoryId:int
    selected:Boolean
    realName:String
    persistedMessageUser:Boolean
    pocketHabboUser:Boolean
    vipMember:Boolean
    relationshipStatus:int
    face:BitmapData
    view:IWindowContainer
}
```

### FriendCategory

```actionscript
class FriendCategory implements IDisposable {
    PAGE_SIZE = 100        # Friends per page
    _Str_15031 = 0         # Default "Friends" category
    _Str_7666 = -1         # Offline category
    
    // Methods
    addFriend(friend:Friend):void
    getFriend(id:int):Friend
    getFriendCount(online:Boolean, offline:Boolean):int
    toggleOpen(collapsed:Boolean):void
}
```

### FriendRequest

```actionscript
class FriendRequest {
    requestId:int
    name:String
    figure:String
}
```

## Categories

### Default Categories

| Category ID | Name | Description |
|-------------|------|-------------|
| 0 | Friends | Default category |
| -1 | Offline | Offline friends |
| 1+ | Custom | User-created |

### Category Features

- **Online/Offline Split**: Friends separated by online status
- **Custom Categories**: User can create custom groups
- **Pocket Habbo**: Mobile users sorted first
- **Pagination**: 100 friends per page

## Tabs

### FriendListTabs

| Tab | ID | Content |
|-----|-----|---------|
| Friends | 0 | Friend list |
| Friend Requests | 1 | Pending requests |
| Search | 2 | Find friends |

## Relationship Status

### RelationshipStatusEnum

| Value | Status | Icon |
|-------|--------|------|
| 0 | None | - |
| 1 | Heart (Dating) | Red heart |
| 2 | Smile (Best Friends) | Yellow smile |
| 3 | Bobba (Married/Crush) | Pink bubble |

## Window Layout

### Main Window (main_window_xml)

```
friendlist_window
├── header
│   ├── title
│   ├── minimize_button
│   └── close_button
├── tab_content
│   ├── friends_tab
│   ├── requests_tab
│   └── search_tab
├── footer
│   ├── open_inbox
│   └── find_friends
└── (per tab content)
    ├── list (scrollable)
    │   └── friend_entry[]
    ├── footer
    │   └── pagination
    └── (requests)
        ├── request_entry[]
        └── accept_all / decline_all
```

### Entry Layouts

**Friend Entry:**
- Avatar canvas
- Name label
- Online indicator
- Status icons
- Quick action buttons

**Request Entry:**
- Avatar canvas
- Name
- Accept/Decline buttons

## Server Communication

### Incoming Events

| Event | Parser | Description |
|-------|--------|-------------|
| `MessengerInitEvent` | MessengerInitMessageParser | Initialize |
| `FriendListFragmentMessageEvent` | FriendsListFragmentMessageParser | Friends list |
| `FriendListUpdateEvent` | FriendListUpdateMessageParser | Real-time update |
| `FriendRequestsEvent` | FriendRequestsMessageParser | Pending requests |
| `NewFriendRequestEvent` | NewFriendRequestMessageParser | New request |
| `AcceptFriendResultEvent` | AcceptFriendResultMessageParser | Accept result |
| `FollowFriendFailedEvent` | FollowFriendFailedMessageParser | Visit failed |
| `HabboSearchResultEvent` | HabboSearchResultMessageParser | Search results |

### Outgoing Messages

| Composer | Purpose |
|----------|---------|
| `MessengerInitMessageComposer` | Request init |
| `GetFriendRequestsMessageComposer` | Get requests |
| `FriendListUpdateMessageComposer` | Full refresh |
| `RequestFriendMessageComposer` | Send request |
| `AcceptFriendMessageComposer` | Accept |
| `DeclineFriendMessageComposer` | Decline |
| `RemoveFriendMessageComposer` | Remove friend |
| `VisitUserMessageComposer` | Visit room |
| `HabboSearchMessageComposer` | Search |
| `SetRelationshipStatusMessageComposer` | Set status |
| `SendRoomInviteMessageComposer` | Invite to room |

## Events Dispatched

### FriendRequestEvent

```actionscript
FRE_ACCEPTED = "FRE_ACCEPTED"
FRE_DECLINED = "FRE_DECLINED"
```

### TrackingEvent

```actionscript
HABBO_FRIENDLIST_TRACKING_EVENT_CLOSED
HABBO_FRIENDLIST_TRACKING_EVENT_FRIENDS
HABBO_FRIENDLIST_TRACKING_EVENT_SEARCH
HABBO_FRIENDLIST_TRACKING_EVENT_REQUEST
HABBO_FRIENDLIST_TRACKING_EVENT_MINIMIZED
HABBO_FRIENDLIST_TRACKING_EVENT_MESSENGER
```

## Integration

### Messenger Integration

```actionscript
// In HabboFriendList
messenger.startConversation(friendId)
messenger.setFollowingAllowed(friendId, allowed)
messenger.setOnlineStatus(friendId, online)
```

### Friend Bar Integration

The Friend Bar is a separate component that reads from the same friend data:
- Shows online friends only
- Quick access to messenger
- Notification badges

### UI Widgets

| Widget | Usage |
|--------|-------|
| AvatarInfoWidget | Shows friend status |
| FurnitureContextMenu | Friend actions in rooms |

## Initialization Flow

### Startup Sequence

1. **Component Created** → Register message handlers
2. **Initialize** → Send `MessengerInitMessageComposer`
3. **MessengerInit** → Create views, initialize categories
4. **Friend List Fragment** → Receive friends in batches (300)
5. **Update Timer** → Poll every 2 minutes for changes

### Category Setup

```actionscript
// Create default categories
createDefaultCategories():void
- Friends (id: 0)
- Offline (id: -1)

// Server may add custom categories
addCategory(id:int, name:String):void
```

## Features

### Friend Management

- **Add Friend**: Send request
- **Accept**: Accept incoming request
- **Decline**: Reject request
- **Remove**: Remove from list
- **Block**: Prevent messages

### Search

- **Habbo Search**: Find users by name
- **Facebook Friends**: Link Facebook account
- **Pocket Habbo**: Find mobile friends

### Room Visits

- **Follow to Room**: Visit friend's current room
- **Room Invite**: Invite friend to your room

### Categories

- **Create**: Add custom category
- **Move**: Drag friend to category
- **Delete**: Remove category

## Pagination

### Page Size

```actionscript
FriendCategory.PAGE_SIZE = 100
```

### Navigation

- Previous/Next page buttons
- Page indicator
- Jump to page

## Moderation

### Features

- **Report**: Report inappropriate content
- **Ignore**: Ignore user messages

## Alert Dialogs

### Types

| Alert | Purpose |
|-------|---------|
| Simple Alert | General messages |
| Confirm Remove | Remove friend confirmation |
| Relationship Chooser | Set relationship status |
| Room Invite Confirm | Confirm room invite |
| Opened to Web | Browser login confirmation |
