# Arkatori — Roblox Gameplay & Systems Programmer

**B.S. in Computer Science (Minor in Math)** | Austin, TX | Open to Full-Time & Contract Roles  
[LinkedIn](https://www.linkedin.com/in/jason-liu-tx/) • [Email](mailto:jwl1337@gmail.com) • [Roblox Profile](https://www.roblox.com/users/24778369/profile)

Gameplay and systems programmer specializing in high-concurrency Luau architecture, custom network replication, spatial optimization, combat systems, and reactive UI. Experienced in shipping and scaling live titles with **75M+ combined plays**.

---

## Tech Stack & Tooling

* **Languages:** Luau, Lua, C++, Java
* **Workflow & Toolchain:** Rojo, Git, Wally, Rokit / Aftman, Selene, VS Code / Zed
* **Libraries & Frameworks:** ProfileStore, Zap, DeltaCompress, Vide, React Luau / Roact, Rodux, Sift, Promise, Trove / Janitor, Cmdr, Iris

---

## Featured Shipped Projects

### 1. Anime Fighting Simulator — Gameplay Programmer
**60M+ Plays** | [Play on Roblox](https://www.roblox.com/games/100429474155186/Anime-Fighting-Simulator) | [🎥 Abilities, Boss Behavior & NPC Streaming Demo (1:56)](https://youtu.be/ZOg0qaRjlTI?si=_hmlNVQg3GYiVzUz)

* **Full-Stack Ability System & Cutscenes:** Engineered front-end and back-end ability pipelines featuring client-predicted execution, server-authoritative hit validation, synchronized camera/character cutscene playback, and low-overhead VFX/state replication.
* **Spatial Hashgrid NPC System:** Built a custom NPC management system via **Zap** and **DeltaCompress**, backed by spatial hashgrids to efficiently spawn and despawn NPCs based on player proximity, throttle simulation rates for out-of-view entities.
* **Cutscene-Driven Boss Encounters:** Architected multi-phase boss fights with scripted intro/phase cutscenes, telegraphing, and deterministic state transitions.
* **Memory & Lifecycle Management:** Standardized instance, VFX, and signal cleanup across ability and boss lifecycles using **Trove/Janitor** to prevent memory leaks during extended server uptimes. Caught memory leaks using the Developer Console to track client and server luau-heap snapshots and optimize growing memory categories.

---

### 2. Da Block — Lead Gameplay Programmer
**9.5M+ Plays** | [Play on Roblox](https://www.roblox.com/games/79419148732381/Da-Block) | [🎥 Heist, Vehicle Physics & UI Demo (1:50)](https://youtu.be/d2u-d_rSRgs?si=fyzmmxlAqQdJpLBn)

* **Dynamic NPC Behaviors:** Architected state-driven civilian and guard NPC AI featuring patrol routines, threat detection, and reactive crowd responses.
* **Vehicle-to-NPC Physics Interactions:** Engineered velocity-based collision detection, ragdoll state transitions, and impulse/knockback physics between players, player-driven cars, and world NPCs.
* **Bank Robbery Systems & UI:** Built the end-to-end bank heist loop—including vault cracking, alarm states, loot collection, and payout validation—paired with responsive progress, streaming-enabled support, and status UI.
* **Interactive Phone Popup UI:** Designed and programmed a modular in-game smartphone interface supporting real-time notifications, alert popups, live voice calling, and interactive app states.

---

### 3. Bunkr — Lead Gameplay Programmer
**235K+ Plays** | [Play on Roblox](https://www.roblox.com/games/83223130107896/Bunkr) | [🎥 Procedural World & AI Demo (1:00)](https://youtu.be/5JQDl0pXrCs?si=TK0ua5SsKWNsnZqO)

* **Procedural Map Generation:** Engineered a deterministic procedural generation pipeline to assemble modular map layouts, spawn points, and interactive world structures dynamically at runtime.
* **Custom Chunk & NPC Streaming:** Built a distance-based spatial chunk streaming system that dynamically loads and unloads map instances alongside active NPCs, keeping client memory and server simulation costs low across the largely growing map.
* **Custom NPC AI:** Developed lightweight, state-driven NPC behaviors and pathing integrated directly with the streaming lifecycle so distant entities sleep or stream out cleanly.
* **Reactive UI Architecture:** Built the front-end interface and state-driven HUD from scratch using **Vide** and **UI Labs / Hoarcekat** workflow.

---

### 4. Attack on Kyojin — Solo Developer (Programming, 3D Art & Animation)
**7M+ Plays** | [Play on Roblox](https://www.roblox.com/games/2621226403/Attack-on-Kyojin) | [🎥 Gameplay & Custom Rig Demo (0:58)](https://youtu.be/pu6yIASe8r8?si=h8HKzVRhwXmgPNvm)

* **Solo End-to-End Production:** Independently designed, engineered, and shipped the entire experience from scratch—handling all gameplay programming, 3D environment art, rigging, animation, and live updates to scale past **7M+ plays**.
* **Movement & Combat Systems:** Built responsive 3D ODM traversal physics, momentum mechanics, and server-validated combat/hitbox detection tuned for smooth client feel.
* **Custom Enemy AI & Rigs:** Modeled and rigged custom multi-part Titan character rigs in **Blender**, paired with state-driven target acquisition and limb-specific weak-point hitboxes.
* **Environment Modeling & Animation:** Created the entire game map and environment assets in **Blender** and authored all custom character, ODM traversal, and Titan animations directly in **Roblox Studio**.
