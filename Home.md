# Habbo Client Documentation

Welcome to the comprehensive technical documentation for the **Habbo Client** — a large-scale multiplayer game client built in ActionScript 3 using the Sulake Core framework. This wiki covers architecture, core systems, networking protocol, UI framework, and data flows.

> **Note:** This documentation is auto-generated from code analysis of the habbo-client-clean repository.

---

## Getting Started

### Technology Stack

| Component | Technology |
|-----------|------------|
| **Language** | ActionScript 3 |
| **Framework** | Sulake Core (component-based) |
| **Protocol** | Binary TCP with EvaWireFormat framing |
| **Encryption** | RC4 stream cipher with Diffie-Hellman key exchange |
| **Rendering** | Custom isometric sprite renderer |
| **Total Files** | ~9,800+ ActionScript files |

### Quick Entry Points

| Class | File | Purpose |
|-------|------|---------|
| `HabboMain` | `src/HabboMain.as` | Bootstrap & component initialization |
| `Habbo` | `src/Habbo.as` | Main application controller |
| `HabboCommunicationManager` | `src/com/sulake/habbo/communication/HabboCommunicationManager.as` | Connection management |
| `RoomEngine` | `src/com/sulake/habbo/room/RoomEngine.as` | Room rendering engine |
| `AvatarRenderManager` | `src/com/sulake/habbo/avatar/AvatarRenderManager.as` | Avatar rendering |
| `HabboWindowManagerComponent` | `src/com/sulake/habbo/window/HabboWindowManagerComponent.as` | UI window management |

---

## Architecture

The client uses a **component-based architecture** with dependency injection through the Sulake Core framework.

### Core Subsystems

```
┌─────────────────────────────────────────────────────────────────────┐
│                         HABBO CLIENT                                │
├─────────────────────────────────────────────────────────────────────┤
│  HabboMain (Bootstrap)                                             │
│         │                                                          │
│         ▼                                                          │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    SULAKE CORE FRAMEWORK                     │   │
│  │   ICore Runtime │ Component System │ Event Dispatcher       │   │
│  └─────────────────────────────────────────────────────────────┘   │
│         │                                                          │
│         ├──────────────────────┬──────────────────────┐           │
│         ▼                      ▼                      ▼           │
│  ┌─────────────┐        ┌─────────────┐        ┌─────────────┐    │
│  │ COMMUNICATION│        │ ROOM ENGINE │        │ AVATAR SYSTEM│   │
│  │ Socket/     │        │ RoomMgr/    │        │ AvatarRender │   │
│  │ Encryption  │        │ Renderer    │        │ Manager      │   │
│  └─────────────┘        └─────────────┘        └─────────────┘    │
│         │                      │                      │            │
│         ▼                      ▼                      ▼            │
│  ┌─────────────┐        ┌─────────────┐        ┌─────────────┐    │
│  │  WINDOW MGR │        │  INVENTORY  │        │   CATALOG   │    │
│  └─────────────┘        └─────────────┘        └─────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
```

### Key Documentation

- **[Architecture Overview](Overview)** — High-level system design and subsystem relationships
- **[Directory Structure](Directory-Structure)** — Package organization and file layout
- **[Application Lifecycle](Application-Lifecycle)** — Boot sequence from SWF load to Hotel View
- **[Component Model](Component-Model)** — Dependency injection and component lifecycle

---

## Core Systems

### Room Engine
The heart of the Habbo client — renders isometric hotel rooms.

- **[Room Engine Architecture](Room-Engine-Architecture)** — Overview and components
- **[Object Lifecycle](Room-Engine-Object-Lifecycle)** — Create, update, dispose
- **[Rendering](Room-Engine-Rendering)** — RoomRenderer and canvases
- **[Heightmaps](Room-Engine-Heightmaps)** — Tile geometry and positioning

### Avatar System
Renders user avatars and pets.

- **[Avatar Rendering](Avatar-System-Rendering)** — AvatarImage and rendering pipeline
- **[Figure Data](Avatar-System-Figure-Data)** — Figure strings and parsing
- **[Actions and Animations](Avatar-System-Actions)** — Animations, postures, gestures
- **[Caching System](Avatar-System-Caching)** — Cache hierarchy and management

### Furniture System
Manages room furniture and interactions.

- **[Furniture Architecture](Furniture-System-Architecture)** — Furniture logic and visualization
- **[Interactions](Furniture-System-Interactions)** — Click, use, state changes
- **[Furniture Types](Furniture-System-Types)** — Specialized furniture types

### Networking
Client-server communication.

- **[Networking Overview](Networking)** — Connection management, socket handling

---

## UI Framework

### Window Manager
Multi-layer architecture for all windows and dialogs.

- **[Window Manager](Window-Manager)** — Window hierarchy and management
- **[Widget System](Widget-System)** — Room widgets and UI widgets
- **[Event Handling](Event-Handling)** — Mouse and keyboard events
- **[Theming](Skinning-Theming)** — Themes and XML layouts

---

## Protocol & Networking

### Wire Format
Binary protocol used over TCP.

- **[Wire Format](Wire-Format)** — EvaWireFormat binary framing
- **[Message Pattern](Message-Pattern)** — Message structure and headers
- **[Encryption](Encryption)** — RC4 and Diffie-Hellman
- **[Packet Reference](Packet-Reference)** — Packet IDs and mappings

---

## Features

| Feature | Description |
|---------|-------------|
| **[Inventory](Inventory)** | Furniture inventory management |
| **[Catalog](Catalog)** | Shop system |
| **[Navigator](Navigator)** | Room browser |
| **[Messenger](Messenger)** | Chat and messaging |
| **[Quests](Quests)** | Achievements and quests |
| **[Groups](Groups)** | Guild system |

---

## Asset Pipeline

- **[Asset Libraries](Asset-Libraries)** — Loading and management
- **[Figure System](Figure-System)** — Asset resolution

---

## Data Flows

Understanding how data moves through the system:

- **[Client-Server Communication](Client-Server-Communication)** — Packet flow
- **[Room Interactions](Room-Interactions)** — Room enter/leave flow
- **[Furniture Interactions](Furniture-Interactions)** — Furniture click/use flow
- **[Avatar Rendering Flow](Avatar-Rendering-Flow)** — Figure to render pipeline

---

## Development

- **[Coding Conventions](Coding-Conventions)** — Code style and patterns
- **[Troubleshooting](Troubleshooting)** — Common issues and solutions

---

## Contributing

When adding new documentation:

1. Follow the page structure in each section
2. Use ASCII diagrams for visual explanations
3. Include code examples from the actual codebase
4. Cross-reference related pages

---

*This documentation was generated from code analysis of the habbo-client-clean repository.*