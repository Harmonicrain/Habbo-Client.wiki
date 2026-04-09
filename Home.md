# Habbo Client Documentation

Welcome to the comprehensive documentation for the Habbo client codebase. This wiki provides detailed documentation of the architecture, systems, and patterns used in the ActionScript 3 client.

## Table of Contents

### Architecture
- [Architecture Overview](Architecture-Overview) - High-level system summary
- [Application Lifecycle](Application-Lifecycle) - Boot sequence, initialization, runtime
- [Component Model](Component-Model) - Sulake core framework
- [Directory Structure](Directory-Structure) - Package organization

### Core Systems
#### Room Engine
- [Room Engine Architecture](Room-Engine-Architecture) - Overview and components
- [Object Lifecycle](Room-Object-Lifecycle) - Create, update, dispose
- [Rendering](Room-Engine-Rendering) - RoomRenderer, canvases
- [Heightmaps](Heightmaps) - Tile geometry and positioning

#### Avatar System
- [Avatar Rendering](Avatar-Rendering) - AvatarImage, rendering pipeline
- [Figure Data](Figure-Data) - Figure strings, parsing
- [Actions and Animations](Avatar-Actions) - Animations, postures, gestures
- [Caching System](Avatar-Caching) - Cache hierarchy and management

#### Furniture System
- [Furniture Architecture](Furniture-Architecture) - Furniture logic and visualization
- [Interactions](Furniture-System-Interactions) - Click, use, state changes
- [Furniture Types](Furniture-Types) - Specialized furniture types

#### Networking
- [Networking](Networking) - Connection management, socket handling

### UI Framework
- [Window Manager](Window-Manager) - Window hierarchy and management
- [Widget System](Widget-System) - Room widgets and UI widgets
- [Event Handling](Event-Handling) - Mouse and keyboard events
- [Theming](Skinning-Theming) - Themes and XML layouts

### Features
- [Inventory](Inventory) - Furniture inventory management
- [Catalog](Catalog) - Shop system
- [Navigator](Navigator) - Room browser
- [Messenger](Messenger) - Chat and messaging
- [Quests](Quests) - Achievements and quests
- [Groups](Groups) - Guild system

### Asset Pipeline
- [Asset Libraries](Asset-Libraries) - Loading and management
- [Figure System](Figure-System) - Asset resolution

### Protocol
- [Wire Format](Wire-Format) - EvaWireFormat binary framing
- [Message Pattern](Message-Pattern) - Message structure and headers
- [Encryption](Encryption) - RC4 and Diffie-Hellman
- [Packet Reference](Packet-Reference) - Packet IDs and mappings

### Data Flows
- [Client-Server Communication](Client-Server-Communication) - Packet flow
- [Room Interactions](Room-Interactions) - Room enter/leave flow
- [Furniture Interactions](Furniture-Interactions) - Furniture click/use flow
- [Avatar Rendering Flow](Avatar-Rendering-Flow) - Figure to render pipeline

### Development
- [Coding Conventions](Coding-Conventions) - Code style and patterns
- [Troubleshooting](Troubleshooting) - Common issues and solutions

---

## Quick Reference

### Technology Stack
- **Language:** ActionScript 3
- **Framework:** Sulake Core (component-based)
- **Protocol:** Binary TCP with EvaWireFormat framing
- **Encryption:** RC4 stream cipher with Diffie-Hellman key exchange
- **Rendering:** Custom isometric sprite renderer

### Key Entry Points
| Class | File | Purpose |
|-------|------|---------|
| `HabboMain` | `src/HabboMain.as` | Bootstrap and component initialization |
| `Habbo` | `src/Habbo.as` | Main application controller |
| `HabboCommunicationManager` | `src/com/sulake/habbo/communication/HabboCommunicationManager.as` | Connection management |
| `RoomEngine` | `src/com/sulake/habbo/room/RoomEngine.as` | Room rendering engine |
| `AvatarRenderManager` | `src/com/sulake/habbo/avatar/AvatarRenderManager.as` | Avatar rendering |
| `HabboWindowManagerComponent` | `src/com/sulake/habbo/window/HabboWindowManagerComponent.as` | UI window management |

### Package Overview
```
com/sulake/
├── core/           # Sulake framework (runtime, communication, assets, windows)
└── habbo/          # Habbo-specific implementations
    ├── communication/   # Protocol, messages
    ├── room/             # Room engine
    ├── avatar/           # Avatar rendering
    ├── window/           # UI system
    ├── inventory/        # Inventory
    ├── catalog/         # Shop
    ├── navigator/       # Room browser
    ├── messenger/       # Chat
    └── [20+ more]       # Other features
```

---

## Contributing

When adding new documentation:
1. Follow the page structure in each section
2. Use ASCII diagrams for visual explanations
3. Include code examples from the actual codebase
4. Cross-reference related pages

---

*This documentation was generated from code analysis of the habbo-client-clean repository.*
