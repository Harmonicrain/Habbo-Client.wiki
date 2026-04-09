# Avatar Editor

The Avatar Editor allows users to customize their Habbo character, including hair, clothing, accessories, and colors. It provides a visual interface for editing the avatar figure string.

## File Locations

### Main Component
```
src/com/sulake/habbo/avatar/
├── HabboAvatarEditor.as                # Main editor controller
├── HabboAvatarEditorManager.as        # Manager/coordinator
├── AvatarEditorView.as                # Main UI view
├── AvatarEditorMessageHandler.as      # Server communication
└── _Str_5523.as                      # Saver callback interface
```

### Categories (Model/View)
```
src/com/sulake/habbo/avatar/
├── common/
│   ├── CategoryBaseModel.as
│   ├── IAvatarEditorCategoryModel.as
│   ├── AvatarEditorGridView.as
│   ├── AvatarEditorGridPartItem.as
│   ├── AvatarEditorGridColorItem.as
│   └── CategoryData.as
├── head/
│   ├── HeadModel.as
│   └── HeadView.as
├── torso/
│   ├── TorsoModel.as
│   └── TorsoView.as
├── legs/
│   ├── LegsModel.as
│   └── LegsView.as
├── generic/
│   ├── BodyModel.as
│   └── BodyView.as
├── hotlooks/
│   ├── HotLooksModel.as
│   └── HotLooksView.as
├── effects/
│   ├── EffectsModel.as
│   ├── EffectsView.as
│   └── AvatarEditorGridViewEffects.as
└── figuredata/
    ├── FigureData.as
    └── FigureDataView.as
```

### Wardrobe (Saved Outfits)
```
src/com/sulake/habbo/avatar/wardrobe/
├── WardrobeModel.as
├── WardrobeView.as
├── WardrobeSlot.as
├── Outfit.as
└── OutfitView.as
```

### Structure/Figure Data
```
src/com/sulake/habbo/avatar/structure/figure/
├── SetType.as
├── Palette.as
├── PartColor.as
├── FigurePartSet.as
└── IFigurePartSet.as
```

### Events & Enums
```
src/com/sulake/habbo/avatar/
├── events/
│   └── AvatarUpdateEvent.as
└── enum/
    ├── AvatarEditorFigureCategory.as
    ├── AvatarEditorSideCategory.as
    └── AvatarEditorInstanceId.as
```

## Architecture

```
HabboAvatarEditorManager
    └── HabboAvatarEditor (per instance)
        ├── AvatarEditorView
        │   ├── CategoryTabs
        │   ├── AvatarPreview
        │   └── GridView + ColorPalette
        ├── Category Models (per tab)
        │   ├── BodyModel
        │   ├── HeadModel
        │   ├── TorsoModel
        │   ├── LegsModel
        │   ├── HotLooksModel
        │   └── EffectsModel
        ├── WardrobeModel
        └── FigureData
```

## Main Classes

### HabboAvatarEditorManager

**Responsibilities:**
- Manages multiple editor instances
- Handles dependency injection
- Opens/closes editor windows
- Coordinates between instances

**Key Methods:**
```actionscript
openEditor(instanceId:int):HabboAvatarEditor
closeEditor(instanceId:int):void
getEditor(instanceId:int):HabboAvatarEditor
```

**Instance IDs:**
```actionscript
OWN_AVATAR_EDITOR = 1     # User's own avatar
FURNITURE_AVATAR_EDITOR = 2  # Furniture (mannequins)
BOT_EDITOR = 3            # Bot editing
DEV_TOOL_EDITOR = 100     # Development tools
```

### HabboAvatarEditor

**Responsibilities:**
- Core controller for a single editor session
- Manages categories and figure data
- Handles gender switching
- Saves figure changes to server

**Key Properties:**
```actionscript
_gender:String                    # "M" or "F"
_figureString:String             # Current figure
_categories:Map                   # Category models
_sideContents:Map                 # Wardrobe panel
_editorSaver:ISaveCallback        # Save callback
```

**Key Methods:**
```actionscript
openWindow():void
closeWindow():void
selectGender(gender:String):void
saveCurrentSelection():void
getCategoryModel(categoryId:String):IAvatarEditorCategoryModel
```

### AvatarEditorView

**Responsibilities:**
- Creates main editor window
- Manages tab navigation
- Renders avatar preview
- Handles user interactions

**Window Structure:**
```
AvatarEditorFrame
├── Header (title, close button)
└── AvatarEditorContent
    ├── avatar_name          # Username display
    ├── avatar_name_change  # Name change button
    ├── mainTabs           # Category tabs
    ├── figureContainer    # Avatar preview
    ├── grid_container     # Parts grid
    ├── palette_template   # Color palette
    ├── sideContainer      # Wardrobe panel
    ├── save               # Save button
    ├── cancel             # Cancel button
    └── rotate_avatar      # Rotation button
```

### FigureData

**Responsibilities:**
- Manages avatar figure data
- Parses/generates figure strings
- Stores part selections and colors

**Figure String Format:**
```
hr-100.hd-180-7.ch-215-66.lg-270-79.sh-305-62
```

**Part Types (Constants):**
```actionscript
FACE = "hd"      # Face/head
HR = "hr"        # Hair
HA = "ha"        # Hair accessory
HE = "he"        # Hair extension
EA = "ea"        # Eye accessory
FA = "fa"        # Face accessory
CH = "ch"        # Chest/torso
CC = "cc"        # Chest color
LG = "lg"        # Legs
SH = "sh"        # Shoes
WA = "wa"        # Waist
```

## Categories

### AvatarEditorFigureCategory

| Category | ID | Description |
|----------|-----|-------------|
| GENERIC | "generic" | Body/face |
| HEAD | "head" | Hair, accessories |
| TORSO | "torso" | Shirts, jackets |
| LEGS | "legs" | Pants, shoes |
| HOTLOOKS | "hotlooks" | Style suggestions |
| WARDROBE | "wardrobe" | Saved outfits |
| EFFECTS | "effects" | Avatar effects |

### Category Data Generation

```actionscript
generateDataContent(category:String, gender:String):CategoryData
```

**Process:**
1. Get SetType from figure structure
2. Get available colors from palette
3. Filter by gender and club level
4. Create grid items for each part
5. Create color items for palette

## Wardrobe System

### WardrobeModel

**Responsibilities:**
- Manages saved outfits
- Syncs with server

**Key Methods:**
```actionscript
getOutfits():Vector.<Outfit>
saveOutfit(slotId:int, outfit:Outfit):void
deleteOutfit(slotId:int):void
```

### WardrobeView

**Responsibilities:**
- Displays saved outfits as slots
- Allows outfit selection

## Effects System

### EffectsModel

**Responsibilities:**
- Manages available avatar effects
- Handles effect activation

**Available Effects:**
- Animated effects (sparkles, flames, etc.)
- Duration management
- Club requirement checking

## Events

### Server-to-Client

| Event | Handler | Description |
|-------|---------|-------------|
| `WardrobeMessageEvent` | AvatarEditorMessageHandler | Wardrobe data |
| `AvatarEffectAddedMessageEvent` | Handler | Effect added |
| `AvatarEffectActivatedMessageEvent` | Handler | Effect activated |
| `AvatarEffectExpiredMessageEvent` | Handler | Effect expired |
| `CheckUserNameResultMessageEvent` | Handler | Name validation |
| `UserRightsMessageEvent` | Handler | Club level update |

### Client-to-Server

| Composer | Purpose |
|----------|---------|
| `UpdateFigureDataMessageComposer` | Save figure |
| `SaveWardrobeOutfitMessageComposer` | Save outfit |
| `GetWardrobeMessageComposer` | Load wardrobe |
| `CheckUserNameMessageComposer` | Validate name |

### Internal Events

| Event | Description |
|-------|-------------|
| `AvatarEditorEvent.AVATAR_EDITOR_READY` | Editor initialized |
| `AvatarUpdateEvent` | Figure updated |
| `RoomWidgetAvatarEditorMessage.RWCM_OPEN_AVATAR_EDITOR` | Open editor |
| `RoomWidgetAvatarEditorMessage.RWCM_GET_WARDROBE` | Get wardrobe |

## Integration

### Dependencies

```actionscript
IIDHabboWindowManager
IIDHabboCommunicationManager
IIDHabboInventory
IIDHabboCatalog
IIDAvatarRenderManager
ISessionDataManager
IHabboLocalizationManager
```

### Inventory Integration

```actionscript
// Figure set ownership check
hasFigureSetIdInInventory(setId:int):Boolean

// Effect management
getAvatarEffects():Vector.<AvatarEffect>
getLastActivatedEffect():AvatarEffect
setEffectSelected(effectId:int):void
deselectAllEffects():void
```

### Avatar Render Integration

```actionscript
// Create avatar for preview
createAvatarImage(figure:String, gender:String):IAvatarImage

// Get figure data
getFigureData():IFigureData
getPalette(paletteId:int):IPalette
```

### Catalog Integration

```actionscript
// Club purchases
openClubCenter():void
openCatalogPage(pageId:String):void
```

## Figure String Format

### Structure

```
part-type-partID-colorID.part-type-partID-colorID...
```

### Examples

```
# Basic figure
hr-100.hd-180-7.ch-215-66.lg-270-79.sh-305-62

# Full figure with all parts
hr-100-1.hd-180-7-1.ea-1-1.ha-1-1.ch-215-66-1.lg-270-79-1.sh-305-62-1
```

### Part Encoding

```
[part-type]-[part-id]-[color-id](-[club-level])
```

## Gender Switching

```actionscript
selectGender(gender:String):void
```

**Process:**
1. User clicks gender toggle
2. Current figure converted to new gender
3. Category models regenerate with new gender data
4. Avatar preview updates
5. Available parts filtered by gender

## Styling

### Layout Structure

**AvatarEditorFrame:**
- Window frame with title bar
- Close button
- Resize handles

**AvatarEditorContent:**
- Main tab context window
- Grid container for parts
- Palette container for colors
- Avatar preview container
- Action buttons

### Assets

- Avatar preview background
- Grid item thumbnails
- Color swatches
- Tab icons
- Button states

## Club Membership

### Club-Only Content

- Some clothing items require Club membership
- Some effects require HC
- Check via `clubLevel` in figure set data

### Validation

```actionscript
// Check if part requires club
isClubPart(setId:int):Boolean

// Get minimum club level required
getClubLevel(setId:int):int
```

## Name Change

### Flow

1. User clicks name change button
2. Opens `AvatarEditorNameChangeView`
3. User enters new name
4. Sends `CheckUserNameMessageComposer`
5. Server validates availability
6. If valid, allow save

### View

```
AvatarEditorNameChangeView
├── NameInput
├── SuggestionList
│   └── AvatarEditorNameSuggestionListRenderer
├── ConfirmButton
└── CancelButton
```

## Avatar Preview

### Rendering

```actionscript
// Create preview image
_avatarImage = _avatarRenderManager.createAvatarImage(
    figureString,
    gender,
    AvatarScaleType.LARGE
);

// Listen for ready
public function avatarImageReady():void
```

### Controls

- **Rotate**: Click rotate button or drag
- **Zoom**: Mouse wheel (if enabled)
- **Direction**: Face left/right
