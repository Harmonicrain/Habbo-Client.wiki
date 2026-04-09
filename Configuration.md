# Configuration

The Configuration system manages all client settings, feature flags, and server URLs. It's a hierarchical key-value store that loads from multiple sources.

## File Locations

### Core Classes
```
src/com/sulake/habbo/configuration/
└── HabboConfigurationManager.as    # Main implementation

src/com/sulake/core/runtime/
└── IHabboConfigurationManager.as   # Interface

src/com/sulake/iid/
└── IIDHabboConfigurationManager.as # Dependency ID
```

### Bootstrap
```
src/com/sulake/bootstrap/
└── HabboConfigurationManagerBootstrap.as
```

## Architecture

### Configuration Hierarchy (Priority Order)

```
1. Flashvars (HTML embed)     [HIGHEST - Read-only]
   ↓
2. Embedded binary config      [localization_configuration]
   ↓
3. Server external.variables.txt
   ↓
4. Override variables.txt      [LOWEST]
```

### Loading Flow

```
Stage 1: Flashvars
    ↓
Stage 2: Embedded localization_configuration
    ↓
Stage 3: external.variables.txt from server
    ↓
Stage 4: external.override.variables.txt (optional)
```

## Main Classes

### IHabboConfigurationManager Interface

**Methods:**

```actionscript
propertyExists(key:String):Boolean
getProperty(key:String, params:Dictionary=null):String
setProperty(key:String, value:String, readOnly:Boolean=false, verbose:Boolean=false):void
getBoolean(key:String):Boolean
getInteger(key:String, default:int):int
interpolate(value:String):String
updateUrlProtocol(url:String):String
```

### HabboConfigurationManager

**Key Features:**
- Dictionary-based key-value storage
- Property interpolation (`${key}` syntax)
- Parameter substitution (`%param%`)
- Read-only property protection
- HTTPS URL conversion

**Internal Properties:**
```actionscript
_configurations:Dictionary    # Key-value store
_Str_18739:int = 0x10000000  # Skip external configs flag
_Str_18181:int = 0x1000000    # Skip localization flag
```

## Configuration Sources

### 1. Flashvars (Stage 1)

Loaded from HTML embed parameters:

```actionscript
// Converts underscores to dots
loaderInfo.parameters["connection_info_host"] 
  → connection.info.host
```

These are marked as read-only and cannot be overwritten.

### 2. Embedded Binary (Stage 2)

Asset name: `localization_configuration`

Contains default client configuration embedded in the SWF.

### 3. External Variables (Stage 3)

URL: Defined by `external.variables.txt` config key

**Format:**
```
# Comments
key=value
another.key=value

# Feature flags
new.identity=0
talent.track.enabled=true
```

### 4. Override Variables (Stage 4)

Optional override file:
```
external.override.variables.txt
```

Can override any value from Stage 3.

## Key Configuration Keys

### Connection Settings

| Key | Type | Description |
|-----|------|-------------|
| `connection.info.host` | String | Server hostname |
| `connection.info.port` | String | Server port |
| `url.prefix` | String | Base URL for web resources |

### Asset URLs

| Key | Description |
|-----|-------------|
| `image.library.url` | Main image library |
| `image.library.playlist.url` | Playlist images |
| `navigator.thumbnail.url_base` | Room thumbnails |
| `group.badge.url` | Group badges |
| `flash.dynamic.download.url` | Dynamic furniture |
| `pet.dynamic.download.url` | Pet assets |

### Feature Flags

| Key | Default | Description |
|-----|---------|-------------|
| `new.identity` | 0 | Identity system version |
| `talent.track.enabled` | - | Talent track system |
| `chat.history.disabled` | - | Disable chat history |
| `simple.memenu.enabled` | - | Simplified Me menu |
| `guides.enabled` | - | Guide system |
| `room.enter.effect.enabled` | - | Room enter effects |
| `seasonalcurrencyindicator.enabled` | - | Seasonal currency UI |
| `diamonds.enabled` | - | Diamonds currency |
| `infostand.report.show` | - | Show report button |
| `handitem.give.enabled` | - | Hand item sharing |
| `relationship.status.enabled` | - | Relationship status |

### Configuration with Defaults

| Key | Default | Usage |
|-----|---------|-------|
| `chat.history.item.max.count` | 150 | Max chat history |
| `games.highscores.viewSize` | 8 | Leaderboard rows |
| `latencytest.interval` | 20000 | Latency test (ms) |
| `toolbar.tracking.max.events` | 100 | Max tracking events |
| `room.enter.effect.delay` | 4000 | Effect delay (ms) |
| `room.enter.effect.duration` | 2000 | Effect duration (ms) |

### Hardcoded Fallbacks

```actionscript
client.fatal.error.url = "${url.prefix}/flash_client_error"
game.center.error.url = "${url.prefix}/log/gameerror"
```

## Access Patterns

### Dependency Injection

Most components receive configuration via constructor:

```actionscript
public function RoomChatWidget(
    k:IRoomWidgetHandler, 
    _arg_2:IHabboWindowManager, 
    _arg_3:IAssetLibrary, 
    _arg_4:IHabboLocalizationManager, 
    _arg_5:IHabboConfigurationManager  // <-- Injected
) {
    this._configurationManager = _arg_5;
}
```

### Via Component Dependency

```actionscript
new ComponentDependency(
    new IIDHabboConfigurationManager(), 
    function (k:IHabboConfigurationManager):void { 
        _config = k; 
    }
)
```

### Via Context

```actionscript
context.configuration.getProperty("stories.image_url_base")
```

### Direct Access in Component

```actionscript
this.getProperty("my.config.key");
this.getBoolean("feature.enabled");
this.getInteger("max.items", 100);
```

## Interpolation & Parameter Substitution

### Property Interpolation

```actionscript
// Config:
// url.prefix = "https://example.com"
// client.fatal.error.url = "${url.prefix}/error"

interpolate("${url.prefix}/error") 
// Returns: "https://example.com/error"
```

### Parameter Substitution

```actionscript
// Config:
// base.url = "https://example.com"
// page.url = "%base.url%/page"

getProperty("page.url", {base: "https://other.com"})
// Returns: "https://other.com/page"
```

## Default Value Handling

### getBoolean()

Returns `false` if property doesn't exist:

```actionscript
override public function getBoolean(k:String):Boolean
{
    var _local_2:String = (this._configurations[k] as String);
    if (_local_2 == null) return false;
    return (_local_2 == "1") || (_local_2.toLowerCase() == "true");
}
```

### getInteger()

Returns provided default if property doesn't exist:

```actionscript
override public function getInteger(k:String, _arg_2:int):int
{
    var _local_3:String = (this._configurations[k] as String);
    if (_local_3 == null) return _arg_2;
    return int(_local_3);
}
```

### getProperty()

Returns empty string if null:

```actionscript
if (_local_3 == null) return "";
```

## HTTPS Switching

The configuration manager can upgrade HTTP URLs to HTTPS based on settings:

```actionscript
updateUrlProtocol(url:String):String
```

Converts `http://` to `https://` if configured.

## Systems Using Configuration

| System | Usage |
|--------|-------|
| RoomEngine | Asset URLs, room settings |
| Avatar Render | Figure data URLs |
| Catalog | Product URLs, feature flags |
| Navigator | Thumbnail URLs |
| Toolbar | Icon visibility flags |
| Tracking | Analytics settings |

## Example Configuration File

```
# Connection
connection.info.host=game.habbo.com
connection.info.port=30000

# URLs
url.prefix=https://habbo.com
image.library.url=https://images.habbo.com
flash.dynamic.download.url=https://dcr.club.myhabbo.com/

# Features
new.identity=0
talent.track.enabled=true
diamonds.enabled=true
relationship.status.enabled=true
room.enter.effect.enabled=true

# Limits
chat.history.item.max.count=150
games.highscores.viewSize=8
room.enter.effect.delay=4000
```
