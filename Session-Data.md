# Session Data

The Session Data system manages all user-specific data including authentication, room sessions, badges, perks, and user information throughout the Habbo client.

## File Locations

### Core Session
```
src/com/sulake/habbo/session/
├── SessionDataManager.as          # Central session hub
├── ISessionDataManager.as        # Interface
├── RoomSession.as                # Individual room session
├── IRoomSession.as               # Room session interface
├── RoomSessionManager.as         # All room sessions
├── IRoomSessionManager.as        # Manager interface
├── UserDataManager.as            # Room users manager
├── RoomUserData.as               # Room user/pet/bot data
├── BadgeImageManager.as          # Badge image loading
├── PerkManager.as                # User perks/allowances
├── IgnoredUsersManager.as        # Ignored user list
├── HabboGroupInfoManager.as     # Group info cache
└── _Str_8883.as                 # User tags
```

### Enums
```
src/com/sulake/habbo/session/
├── enum/
│   ├── HabboClubLevelEnum.as    # Club levels
│   └── SecurityLevelEnum.as     # Security levels
```

### Events
```
src/com/sulake/habbo/session/events/
├── SessionDataPreferencesEvent.as
└── (other session events)
```

## Architecture

```
SessionDataManager
    ├── User Identity (ID, name, figure, gender)
    ├── Club Level
    ├── Security Level
    ├── PerkManager
    ├── BadgeImageManager
    ├── IgnoredUsersManager
    ├── UserTagsManager
    ├── GroupInfoManager
    └── RoomSessionManager
          ├── RoomSession[]
          └── RoomHandlers[]
```

## Main Classes

### SessionDataManager

**Responsibilities:**
- Central hub for all session data
- Manages user identity and profile
- Coordinates room sessions
- Handles perks and allowances

**Key Properties:**
```actionscript
// Identity
_userId:int              # Unique user ID
_name:String            # Username
_figure:String         # Avatar figure string
_gender:String         # "M" or "F"
_realName:String       # Real name

// Club & Security
_clubLevel:int          # 0=None, 1=Club, 2=VIP
_securityLevel:int      # 0-9
_topSecurityLevel:int  # Highest achieved

// Social
_respectTotal:int      # Total respects received
_respectLeft:int       # Daily respects remaining
_petRespectLeft:int    # Pet respects remaining

// Status
_isNoob:Boolean        # Is new user
_isRealNoob:Boolean    # True new user
_nameChangeAllowed:Boolean
_isAmbassador:Boolean  # Community ambassador
_isEmailVerified:Boolean
_isAccountSafetyLocked:Boolean

// Managers
_perkManager:PerkManager
_badgeImageManager:BadgeImageManager
_ignoredUsersManager:IgnoredUsersManager
_habboGroupInfoManager:HabboGroupInfoManager
_roomSessionManager:RoomSessionManager
```

### ISessionDataManager Interface

Contains ~80 methods for:
- User data access
- Badge images
- Furniture/product data
- Perk checking
- Security checks
- Room session management

## User Data

### Identity Data

```actionscript
// From SessionDataManager
userId:int              // Unique user ID
userName:String         // Username
realName:String        // Real name (if set)
figure:String          // Avatar appearance
gender:String          // "M" or "F"
```

### Club & Security

```actionscript
// Club levels
clubLevel:int           // 0=NO_CLUB, 1=CLUB, 2=VIP

// Security levels (SecurityLevelEnum)
securityLevel:int       // 0-9
// NONE=0, SECURITY_GUARD=1, RESTRICTED=2, MODERATOR=3, GUIDE=4,
// AMBASSADOR=5, PARTNER=6, ADMIN=7, SUPER_ADMIN=8, SUPER_USER=9
```

### Social Status

```actionscript
respectTotal:int        // Total respects received
respectLeft:int         // Daily respects remaining
petRespectLeft:int      // Pet respects remaining
uiFlags:int            // UI state flags
```

### Account Status

```actionscript
isNoob:Boolean         // Is new user
isRealNoob:Boolean     // True new user
nameChangeAllowed:Boolean
isAmbassador:Boolean   // Community ambassador
isEmailVerified:Boolean
isAccountSafetyLocked:Boolean
```

### Mystery Box

```actionscript
mysteryBoxColor:String // Current box color
mysteryKeyColor:String // Current key color
```

## Room Sessions

### RoomSession

**Responsibilities:**
- Manages individual room state
- Handles room communication
- Tracks room permissions

**Key Properties:**
```actionscript
roomId:int              // Room ID
roomPassword:String     // Password (if locked)
roomResources:String    // Room-specific resources
state:String            // "RSE_CREATED" | "RSE_STARTED"
isRoomOwner:Boolean     // Current user is owner
roomControllerLevel:int // User's control level
tradeMode:int          // Trading allowed?
doorMode:int           // Entry requirements
isSpectatorMode:Boolean // Viewing only
arePetsAllowed:Boolean
isUserDecorating:Boolean
isGameSession:Boolean   // Is game room
```

**Key Methods:**
```actionscript
// Messaging
sendChatMessage(text:String)
sendWhisperMessage(text:String, targetId:int)
sendShoutMessage(text:String)

// Actions
sendDanceMessage(danceId:int)
sendSignMessage(signId:int)
sendAvatarExpressionMessage(expression:int)

// Moderation
kickUser(userId:int)
banUserWithDuration(userId:int, duration:int)
muteUser(userId:int, duration:int)

// Rights
assignRights(userId:int)
removeRights(userId:int)

// Items
sendPresentOpenMessage(itemId:int)
sendOpenPetPackageMessage(petId:int, name:String)

// Pets
pickUpPet(petId:int)
mountPet(petId:int)
dismountPet(petId:int)
```

### RoomSessionManager

**Responsibilities:**
- Manages all active room sessions
- Creates/destroys sessions
- Coordinates message handlers

**Session Lifecycle:**
```
1. gotoRoom(roomId, password, resources)
   ↓
2. createSession()
   - Create RoomSession
   - Setup connection
   - Dispatch CREATED event
   ↓
3. startSession()
   - Send connection message
   - Dispatch STARTED event
   ↓
4. Session runs
   - Handlers process messages
   ↓
5. disposeSession()
   - Cleanup
   - Dispatch ENDED event
```

### Message Handlers

The manager creates 12+ handlers:
- `RoomSessionHandler` - Connection management
- `RoomChatHandler` - Chat messages
- `RoomUsersHandler` - User presence
- `RoomPermissionsHandler` - Rights management
- `AvatarEffectsHandler` - Avatar effects
- `RoomDataHandler` - Room data
- `PresentHandler` - Gift handling
- `GenericErrorHandler` - Error handling
- `PollHandler` - Polls
- `WordQuizHandler` - Word quizzes
- `RoomDimmerPresetsHandler` - Room lighting
- `PetPackageHandler` - Pet packages

## Room User Data

### UserDataManager

**Responsibilities:**
- Manages all users/pets/bots in room
- Provides lookups

**User Types:**
```actionscript
TYPE_USER = 1         // Human users
TYPE_PET = 2         // Pets
TYPE_BOT = 3         // Bots
TYPE_RENTABLE_BOT = 4 // Rentable bots
```

### RoomUserData

**For Users:**
```actionscript
roomObjectId:int      // Position in room
id:int               // User ID
name:String
figure:String
sex:String

// Group
groupID:String
groupName:String
groupStatus:int

// Moderation
isModerator:Boolean
activityPoints:int
```

**For Pets:**
```actionscript
petLevel:int
hasSaddle:Boolean
isRiding:Boolean
canBreed:Boolean
canHarvest:Boolean
canRevive:Boolean
hasBreedingPermission:Boolean
```

**For Bots:**
```actionscript
botSkills:Array
botSkillData:Array
```

## Perks System

### PerkManager

**Responsibilities:**
- Manages user perks/allowances
- Stores perk states

**How Perks Work:**

1. Server sends `PerkAllowancesEvent`
2. Populates `_perks` Dictionary
3. Each perk has:
   - `code` - Identifier string
   - `isAllowed` - Available?
   - `errorMessage` - If not allowed

**Key Methods:**
```actionscript
isPerkAllowed(code:String):Boolean
getPerkErrorMessage(code:String):String
get isReady:Boolean
```

**Common Perk Codes:**
- `FREE_FLOW_CHAT` - Floating chat bubbles
- `TRADE` - Trading enabled
- `GUILD_FORUMS` - Group forums
- (many more from server)

### Events

```actionscript
PerksUpdatedEvent  # Dispatched when perks change
```

## Badge System

### BadgeImageManager

**Responsibilities:**
- Loads badge images
- Creates scaled versions

**Methods:**
```actionscript
getBadgeImage(badgeId:String):BitmapData
getBadgeSmallImage(badgeId:String):BitmapData
getBadgeImageWithInfo(badgeId:String):BadgeInfo
getGroupBadgeImage(badgeId:String):BitmapData
getGroupBadgeSmallImage(badgeId:String):BitmapData
```

## Other Managers

### IgnoredUsersManager

- Manages ignored user list
- Handles ignore/unignore
- Syncs with server

### HabboGroupInfoManager

- Manages group badges
- Caches group info
- Requests on room entry

### UserTagsManager (_Str_8883)

- Manages user tags
- Requests from server
- Caches tags

## Server Communication

### Events Listened

| Event | Purpose |
|-------|---------|
| `UserObjectEvent` | Initial user data |
| `UserRightsMessageEvent` | Club level, security |
| `FigureUpdateEvent` | Avatar changes |
| `UserNameChangedMessageEvent` | Name changes |
| `UserTagsMessageEvent` | User tags |
| `PerkAllowancesEvent` | Perks/allowances |
| `AvailabilityStatusMessageEvent` | System status |

### Events Dispatched

```actionscript
SessionDataPreferencesEvent  # Preferences changed
```

## Integration Points

### Room Engine

```actionscript
RoomSessionManager → IRoomEngine
```

### Tracking

```actionscript
SessionDataManager → IHabboTracking
```

### Free Flow Chat

```actionscript
RoomSessionManager → IHabboFreeFlowChat
```

### Furniture Data

```actionscript
SessionDataManager
  → FurnitureDataParser
  → ProductDataParser
  → FurnitureData (floor/wall items)
  → ProductData (catalog items)
```

## Security Levels

### SecurityLevelEnum

```actionscript
NONE = 0
SECURITY_GUARD = 1
RESTRICTED = 2
MODERATOR = 3
GUIDE = 4
AMBASSADOR = 5
PARTNER = 6
ADMIN = 7
SUPER_ADMIN = 8
SUPER_USER = 9
```

## Club Levels

### HabboClubLevelEnum

```actionscript
NO_CLUB = 0    # No membership
CLUB = 1       # Standard HC
VIP = 2        # VIP member
```

Determined by:
- `clubDays > 0` or `clubPeriods > 0` → CLUB
- `isVIP == true` → VIP
