# Free Flow Chat

The Free Flow Chat system provides the iconic floating chat bubble experience in Habbo rooms. Unlike traditional chat windows, chat messages appear as animated bubbles that float above avatars in the room.

## File Locations

### Main Component
```
src/com/sulake/habbo/freeflowchat/
├── HabboFreeFlowChat.as              # Main component
├── IHabboFreeFlowChat.as            # Interface
├── ChatViewController.as            # View orchestration
└── _Str_5523.as                    # Saver callback
```

### Data Layer
```
src/com/sulake/habbo/freeflowchat/data/
├── ChatItem.as                      # Chat message model
├── ChatEventHandler.as              # Incoming chat events
└── RoomSessionEventHandler.as       # Room session events
```

### Viewer/Display
```
src/com/sulake/habbo/freeflowchat/viewer/
├── ChatFlowViewer.as                # Main display container
├── ChatBubbleFactory.as             # Bubble creation/pooling
├── simulation/
│   ├── ChatFlowStage.as             # Bubble physics/gravity
│   ├── ChatFlowGravity.as           # Gravity simulation
│   ├── ChatBubbleSimulationEntity.as
│   └── ChatBubbleSimulationWithLimitedWideRect.as
└── visualization/
    ├── ChatBubble.as                # Single bubble render
    ├── PooledChatBubble.as          # Reusable bubble
    └── style/
        ├── ChatStyle.as             # Style config
        ├── ChatStyleLibrary.as      # Style management
        └── ChatColours.as           # Color mapping
```

### History
```
src/com/sulake/habbo/freeflowchat/history/
├── ChatHistoryBuffer.as             # History storage
└── visualization/
    ├── ChatHistoryTray.as           # Pull-down tray
    ├── ChatHistoryScrollView.as     # Scrollable view
    └── entry/
        ├── ChatHistoryEntryBitmapBubble.as
        └── ChatHistoryRoomChangeEntry.as
```

## Architecture

```
HabboFreeFlowChat (Component)
    ├── ChatViewController
    │   └── ChatFlowViewer
    │       ├── ChatFlowStage (simulation)
    │       │   └── PooledChatBubble[]
    │       └── ChatBubbleFactory (pool)
    ├── ChatHistoryBuffer
    │   └── ChatHistoryTray
    ├── ChatEventHandler
    └── RoomSessionEventHandler
```

## Main Classes

### HabboFreeFlowChat

**Responsibilities:**
- Core component managing all free flow chat functionality
- Coordinates viewer and history components
- Handles chat bubble creation and positioning
- Manages room session lifecycle

**Key Properties:**
- `_chatEventHandler` - Processes incoming chat
- `_roomEventHandler` - Handles room enter/leave
- `_chatHistoryBuffer` - Stores message history
- `_chatFlowStage` - Bubble simulation/physics
- `_chatFlowViewer` - Display container
- `_chatBubbleFactory` - Creates and pools bubbles
- `_perkAllowed` - Whether FREE_FLOW_CHAT is enabled

**Key Methods:**
```actionscript
roomEntered():void          # Initialize when entering room
roomLeft():void            # Cleanup when leaving room
insertChat(item:ChatItem):void  # Add new bubble
getScreenPointFromRoomLocation(pos:IVector3d):Point
selectAvatarWithChatItem(item:ChatItem):void
```

### ChatBubbleFactory

**Responsibilities:**
- Creates `PooledChatBubble` for active chat
- Creates `ChatBubble` for history view
- Manages object pooling for performance
- Loads and caches avatar images

**Key Methods:**
```actionscript
createPooledBubble(item:ChatItem):PooledChatBubble
createHistoryBubble(item:ChatItem):ChatBubble
recycle(bubble:PooledChatBubble):void  # Return to pool
```

### ChatFlowStage

**Responsibilities:**
- Manages bubble physics simulation
- Applies gravity (bubbles float upward)
- Handles collision detection
- Manages bubble lifecycle (fade in/out)

**Modes:**
- **Gravity Mode**: Bubbles float up with configurable speed
- **Line-by-Line Mode**: Bubbles stack vertically (room setting)

**Parameters:**
- Scroll speed: Fast (3s), Normal (6s), Slow (12s)
- Cleanup after 5-10 seconds off-screen

### PooledChatBubble

**Responsibilities:**
- Reusable chat bubble instance
- Animated movement from room position to screen
- Auto-hides after timeout
- Handles avatar click selection
- Supports link clicking

**Message Format:**
```
<b>Username: </b>Message text
```

**States:**
- Animating from room position to screen
- Displaying (floating with gravity)
- Fading out

## Chat Data Model

### ChatItem

```actionscript
class ChatItem {
    userId:int           # Sender user ID
    roomId:int           # Room ID
    text:String          # Message text
    chatType:int         # Type (SPEAK, SHOUT, WHISPER, etc.)
    links:Array          # Clickable links
    style:int            # Chat style ID
    timeStamp:uint        # Message timestamp (ms)
    roomLocation:IVector3d  # 3D position in room
    forcedColor:*        # Custom color override
    forcedScreenPos:*   # Screen position override
    forcedFigure:*      # Custom avatar figure
    forcedName:*        # Custom username
    extraParam:*        # Extra (mute duration, etc.)
}
```

### Chat Types

| Type | Constant | Description |
|------|----------|-------------|
| 0 | SPEAK | Normal chat |
| 1 | SHOUT | Shouted (extra bold) |
| 2 | WHISPER | Private (italic) |
| 3 | RESPECT | Received respect |
| 4 | SAY | NPC/bot speech |

## Chat Styles

### Available Styles

The system supports many bubble styles:

**Normal Styles:**
- `normal`, `normal_blue`, `normal_red`, `normal_purple`
- `normal_pink`, `normal_grey`, `normal_green`, `normal_yellow`
- `normal_sky_blue`, `normal_dark_turquoise`, `normal_dark_yellow`

**Bot/Guide Styles:**
- `bot`, `bot_guide`, `bot_rentable`, `bot_frank_large`

**Special Styles:**
- `hearts`, `gothicrose`, `goat`, `piglet`, `parrot`, `pirate`
- `sausagedog`, `santa`, `skeleton`, `skelestock`, `staff`
- `ambassador`, `radio`, `console`
- `storm`, `dragon`, `zombie_hand`, `steampunk_pipe`
- `firingmylazer`, `fortune_teller`, `generic`, `bats`, `notification`

### ChatStyle Properties

```actionscript
class ChatStyle {
    backgroundBitmap     # 9-slice scaled background
    pointerBitmap       # Speech bubble tail
    textMargins         # Text padding
    textFormat          # Text styling
    iconImage           # Avatar face position
    colorOverlay        # User color tinting
    overlapRect         # Stacking position
    htmlAllowed         # Allow HTML in text
    linkColor           # Link text color
}
```

## Events

### Incoming Events

| Event | Handler | Description |
|-------|---------|-------------|
| `RoomSessionChatEvent.RSCE_CHAT_EVENT` | ChatEventHandler | New chat message |
| `RoomSessionEvent.CREATED` | RoomSessionEventHandler | Room created |
| `RoomSessionEvent.STARTED` | RoomSessionEventHandler | Room started |
| `RoomSessionEvent.ENDED` | RoomSessionEventHandler | Room ended |

### Initialization Events

| Event | Description |
|-------|-------------|
| `PerkAllowancesEvent` | Check FREE_FLOW_CHAT perk |
| `RoomEntryInfoMessageEvent` | Room entered - clear chat |
| `GetGuestRoomData` | Room chat settings |
| `RoomChatSettingsMessageEvent` | Room-specific settings |
| `AccountPreferencesEvent` | User chat preferences |

### Outgoing Messages

| Composer | Purpose |
|----------|---------|
| `SetChatPreferencesMessageComposer` | Enable/disable |
| `SetChatStylePreferenceComposer` | Set preferred style |

## History System

### ChatHistoryBuffer

**Responsibilities:**
- Stores chat messages for recall
- Manages buffer size limits
- Provides scrollable history access

### ChatHistoryTray

**Responsibilities:**
- Pull-down tray on left side
- Toggle via tab handle
- Scrollable with drag support
- Shows history with user avatars

**Layout:**
```
ChatHistoryTray
├── TabHandle (toggle)
├── ScrollView
│   └── ChatHistoryEntryBitmapBubble[]
└── ScrollBar
```

## Dependencies

### Required
```actionscript
IIDHabboWindowManager  # Required
IIDRoomSessionManager  # Required
IIDHabboCommunicationManager  # Required
```

### Optional
```actionscript
ISessionDataManager
IAvatarRenderManager
IRoomEngine
IHabboNavigator
IHabboModeration
IRoomUI
IHabboGameManager
IHabboLocalizationManager
IHabboToolbar
```

## Integration

### Room UI Integration

```actionscript
// In RoomDesktop.as
this._freeFlowChat = IHabboFreeFlowChat(
    this.context.getComponent(IHabboFreeFlowChat)
);
if (this._freeFlowChat != null) {
    this._chatView = this._freeFlowChat.displayObject;
    this.addChild(this._chatView);
}
```

### External Usage

| Component | Usage |
|-----------|-------|
| RoomUI | Gets display object for rendering |
| RoomDesktop | Gets interface reference |
| RoomToolsWidget | Chat settings |
| ChatStyleSelector | Style selection UI |
| RoomChatInputView | Input styling |

## Object Pooling

### Pool Operation

1. **Create**: Factory creates bubble for new message
2. **Use**: Bubble displays and animates
3. **Fade Out**: After timeout, bubble fades
4. **Recycle**: Factory reclaims bubble to pool
5. **Reuse**: Next message reuses pooled bubble

**Benefits:**
- Reduces GC pressure
- Improves performance
- Smooth animations

## Screen Positioning

### Coordinate Conversion

```actionscript
getScreenPointFromRoomLocation(roomPos:IVector3d):Point
```

**Process:**
1. Get 3D room position from chat item
2. Convert to screen coordinates via RoomEngine
3. Adjust for room camera offset
4. Position bubble above avatar head

### Bubble Placement

- Bubbles spawn at avatar head position
- Animate upward with gravity simulation
- Stack to avoid overlap using overlapRect
- Fade out after display duration

## Configuration

### Room Chat Settings

| Setting | Options | Description |
|---------|---------|-------------|
| Scroll Speed | Fast/Normal/Slow | Bubble float speed |
| Mode | Gravity/Line-by-Line | Bubble behavior |
| Chat Style | Per-room | Default style |

### User Preferences

- FREE_FLOW_CHAT perk required for feature
- Per-user style preference stored
- Can be disabled via preferences

## Binary Assets

### Embedded Resources

| Asset | Description |
|-------|-------------|
| `HabboFreeFlowChatCom_chatstyles_xml.bin` | Style definitions |
| Various bubble backgrounds | 9-slice scaled bitmaps |
| Various pointer images | Speech bubble tails |

## No XML Layouts

The Free Flow Chat system uses **no XML layouts**. All UI is created programmatically in ActionScript for maximum control over animations and physics.
