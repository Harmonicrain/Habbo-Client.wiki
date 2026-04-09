# Room Creation

The Room Creation system handles creating new rooms and managing existing room settings.

## File Locations

### Core Classes
```
src/com/sulake/habbo/navigator/
├── roomsettings/
│   ├── RoomCreateViewCtrl.as     # Create new room
│   └── RoomSettingsCtrl.as       # Edit room settings
├── domain/
│   └── RoomLayout.as            # Room layout model
```

### Communication
```
src/com/sulake/habbo/communication/messages/
├── outgoing/navigator/
│   ├── CreateFlatMessageComposer.as
│   ├── CanCreateRoomMessageComposer.as
│   ├── GetRoomSettingsMessageComposer.as
│   ├── SaveRoomSettingsMessageComposer.as
│   └── DeleteRoomMessageComposer.as
└── incoming/
    ├── CanCreateRoomEventEvent.as
    ├── RoomSettingsDataEvent.as
    └── RoomSettingsSaveErrorMessageParser.as
```

## Room Creation Flow

### Trigger

```
User clicks "Create Room" in toolbar
        │
        ▼
CanCreateRoomMessageComposer
        │
        ▼
Server checks if user can create room
        │
        ▼
CanCreateRoomEventEvent (response)
        │
        ▼
RoomCreateViewCtrl.show()
```

### RoomCreateViewCtrl

**Settings during creation:**

| Setting | Type | Constraints |
|---------|------|-------------|
| Room Name | String | Max 25 chars, mandatory |
| Room Description | String | Max 128 chars |
| Room Layout | String | 40+ layouts (a,b,c,d...0-9,snowwar1,snowwar2) |
| Category | FlatCategory | From server |
| Max Visitors | int | 10-50 (non-HC), 10-75 (HC/VIP) |
| Trade Settings | int | 0=Not Allowed, 1=Not with Controller, 2=Allowed |

### CreateFlatMessageComposer

```actionscript
// Constructor parameters:
CreateFlatMessageComposer(
    roomName:String,           // Room name
    roomDesc:String,           // Description
    roomLayout:String,         // Layout name (e.g., "model_a")
    selectedFlatCategoryNodeId:int,  // Category ID
    maxVisitors:int,            // Max visitors
    roomTradeSetting:int       // Trade mode (0,1,2)
)
```

### Room Layouts

**RoomLayout class** defines available room shapes:

```actionscript
// Layout properties:
layoutCode:String    // "a", "b", "c", etc.
tileCount:int        // Total tiles
clubLevel:int        // Required club level (0, 1, 2)
```

**Club level requirements:**
- `0` (NO_CLUB) - Available to all
- `1` (CLUB) - Requires Habbo Club
- `2` (VIP) - Requires VIP

**Common layouts:**
- `a` - 104 tiles
- `b` - 94 tiles  
- `c` - 36 tiles
- `d` - 84 tiles
- `e`, `f` - 80 tiles each
- `snowwar1`, `snowwar2` - Snow war games

## Room Settings

### RoomSettingsCtrl

Manages settings for existing rooms with 5 tabs:

1. **Basic** - Name, description, category
2. **Rights** - Room controllers
3. **Moderation** - Kick/mute/ban settings
4. **Chat** - Chat bubble settings
5. **Delete** - Delete room

### Basic Settings

| Setting | Type | Constraints |
|---------|------|-------------|
| Room Name | String | Max 60 chars |
| Description | String | Unlimited |
| Category | int | Category node ID |
| Door Mode | int | 0=Open, 1=Closed, 2=Password, 3=Invisible, 4=NoobsOnly |
| Password | String | For password rooms |
| Max Visitors | int | 10-50/75 |
| Tags | Array | 2 tags, 30 chars each |
| Allow Pets | Boolean | |
| Allow Food Consume | Boolean | |
| Allow Walk Through | Boolean | |
| Allow Navigator Dynamic Cats | Boolean | |
| Hide Walls | Boolean | VIP only |
| Wall Thickness | int | -2 to 0, VIP only |
| Floor Thickness | int | -2 to 0, VIP only |

### Door Mode Constants

```actionscript
public static const DOORMODE_OPEN:int = 0;       // Anyone can enter
public static const DOORMODE_CLOSED:int = 1;    // Need rights to enter
public static const DOORMODE_PASSWORD:int = 2;   // Password required
public static const DOORMODE_INVISIBLE:int = 3; // Invisible room
public static const DOORMODE_NOOBS_ONLY:int = 4; // Only new users
```

### Trade Mode Constants

```actionscript
public static const TRADEMODE_NOT_ALLOWED:int = 0;      // No trading
public static const TRADEMODE_WITH_CONTROLLER:int = 1;  // Only with controller
public static const TRADEMODE_ALLOWED:int = 2;          // Anyone can trade
```

### Chat Settings

| Setting | Type | Values |
|---------|------|--------|
| Chat Mode | int | 0=Free Flow, 1=Line by Line |
| Bubble Width | int | 0=Wide, 1=Normal, 2=Thin |
| Scroll Speed | int | 0=Fast, 1=Normal, 2=Slow |
| Flood Sensitivity | int | 0=Strict, 1=Normal, 2=Loose |
| Hear Range | int | Max 1-14 tiles |

### Moderation Settings

```actionscript
// RoomModerationSettings:
whoCanMute:int      // 0=None, 1=Controller, 2=Everyone
whoCanKick:int       // 0=None, 1=Controller, 2=Everyone
whoCanBan:int        // 0=None, 1=Controller, 2=Everyone
```

## Server Messages

### Outgoing Composers

| Composer | Purpose |
|----------|---------|
| `CanCreateRoomMessageComposer` | Check if can create room |
| `CreateFlatMessageComposer` | Create new room |
| `GetRoomSettingsMessageComposer` | Get room settings |
| `SaveRoomSettingsMessageComposer` | Save room settings |
| `DeleteRoomMessageComposer` | Delete room |
| `GetFlatControllersMessageComposer` | Get room controllers |
| `GetBannedUsersFromRoomMessageComposer` | Get banned users |
| `RemoveAllRightsMessageComposer` | Remove all controllers |
| `UnbanUserFromRoomMessageComposer` | Unban user |

### Incoming Events

| Event | Purpose |
|-------|---------|
| `CanCreateRoomEventEvent` | Can create room response |
| `RoomSettingsDataEvent` | Room settings data |
| `FlatControllersEvent` | List of room controllers |
| `BannedUsersEvent` | List of banned users |
| `RoomSettingsSaveErrorMessageParser` | Save error |

### RoomSettingsData Structure

```actionscript
// Parsed fields:
roomId:int
name:String
description:String
doorMode:int
categoryId:int
maximumVisitors:int
maximumVisitorsLimit:int
tags:Array
tradeMode:int
allowPets:Boolean
allowFoodConsume:Boolean
allowWalkThrough:Boolean
hideWalls:Boolean
wallThickness:int
floorThickness:int
chatSettings:RoomChatSettings
allowNavigatorDynamicCats:Boolean
roomModerationSettings:RoomModerationSettings
```

## Room Rights Management

### Flat Controllers

Users with room rights (can enter closed rooms, control settings):

```actionscript
// Add controller:
AssignRightsMessageComposer(userId)

// Remove controller:
RemoveRightsMessageComposer(userId)

// Remove all:
RemoveAllRightsMessageComposer()
```

### Banned Users

```actionscript
// Ban user:
BanUserWithDurationMessageComposer(userId, duration)

// Unban:
UnbanUserFromRoomMessageComposer(userId)
```

## Configuration Keys

```actionscript
// Max visitors by club level (from config):
navigator.max.room.size.default     // Default max
navigator.max.room.size.hc          // HC max
navigator.max.room.size.vip        // VIP max
```

## Integration

### Navigator

```actionscript
// Open create dialog
navigator.createRoom()

// Open room settings
navigator.editRoomSettings(roomId)
```

### Toolbar

Toolbar triggers room creation via:

```actionscript
// In ToolbarHoverCtrl.as
onCreateRoomClick() {
    habboNavigator.send(new CanCreateRoomMessageComposer());
}
```

### Room Engine

After creation, room is loaded via:

```actionscript
// In Navigator
tryVisitRoom(roomId)
    │
    ▼
RoomSessionManager.gotoRoom(roomId)
```

## Error Handling

### Save Room Settings Errors

```actionscript
// Error codes:
1 = Name invalid
2 = Name too long
3 = Description too long
4 = Max visitors out of range
5 = Invalid trade mode
6 = Password required
7 = Too many rooms (limit reached)
```
