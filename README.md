<div align="center">

<br>

<img src="./media/Logoaplha.png" alt="Banner principale del gioco" width="50%">

<br>

**Platform 3D · Windows · Build v[0.07.b] — Game Dev portfolio project**

<!-- BADGE / TAG IN CIMA ALLA PAGINA -->
<p align="center">
  <img src="https://badgen.net/badge/C%23/Programming/239120" alt="C#" />
  <img src="https://badgen.net/badge/Unity/Engine/111111" alt="Unity" />
  <img src="https://badgen.net/badge/Blender/3D%20Art/E87D0D" alt="Blender" />
<img src="https://badgen.net/badge/Krita/2D%20Art/A100B3" alt="Krita" />
  <img src="https://badgen.net/badge/Audacity/Audio Processing/0000CC" alt="Audacity" />
  <img src="https://badgen.net/badge/LMMS/Music/12B886" alt="LMMS" />
  <img src="https://badgen.net/badge/Build State/Playable/2EA44F" alt="Build" />
</p>

<p>
  <a href="#-goals">Goals</a> •
  <a href="#-features">Features</a> •
  <a href="#-systems">Systems</a> •
  <a href="#-Future-developments">Future Developments</a>
</p>

</div>

---

## 🎯 Goals

What started as a university coursework project grew into my **thesis**, serving as a practical sandbox to combine academic theory with real-world game production. Beyond delivering a playable build, my main goals were:

- **Full-Pipeline Proficiency:** Gaining hands-on experience across programming (**C#/Unity**), 3D asset creation (**Blender**), and audio/music production (**Audacity/LMMS**).
- **Architectural Rigor:** Treating a solo game like a production-grade software project—focusing on separation of concerns, design patterns, and maintainable C# systems.
- **Design-Driven Development:** Exploring different game design solutions and translating abstract ideas into responsive, testable gameplay mechanics.

<br>

---

## 🕹️ Features

- **[Visuals]:** Instead of a static 2D overlay, the main menu and pause menu are built as an interactive **3D diegetic / world-space scene** integrated with **Blender** assets and camera transitions in **Unity**. It sets the tone immediately and keeps visual continuity between the front-end and active gameplay.

<br>
<div align="center">
  <img src="./media/WEBP/MainMenu.webp" alt="Main Menu" width="70%">
</div>
<br>
<div align="center">
  <img src="./media/WEBP/PauseMenu.webp" alt="Pause Menu" width="70%">
</div>
<br>

- **[Level & Scene Transitions]:** The main level is structured around a vertical spiral following a golden-ratio projection, guiding the player's ascent organically through the space. The cinematic highlights how spatial composition, camera framing, and environmental landmarks work together to maintain clear readability and progression. The transition between two scenes is managed by a custom Scene Manager that uses a circular cartoon style fade in/out.

<br>
<div align="center">
  <img src="./media/WEBP/Level.webp" alt="Level Cinematic" width="70%">
</div>
<br>
<div align="center">
  <img src="./media/WEBP/SceneTransition.webp" alt="Level Transition" width="70%">
</div>
<br>

- **[Combat]:** Players can navigate freely across the area and engage enemies with melee punch attacks. To enhance game feel and emphasize each strike, collisions trigger stylized impact callouts alongside a brief hit stop (micro-freeze) that sells the weight and responsiveness of the combat loop.

<br>
<div align="center">
  <img src="./media/WEBP/Combat.webp" alt="Combat example" width="70%">
</div>
<br>

- **[Interactions & PowerUps]:** World interactions rely on a unified trigger architecture supporting two modes: explicit input-based interactions, where pressing a key near an interactable object opens a dialogue window, and automatic proximity triggers, used to seamlessly unlock core movement upgrades such as the double jump and dash.

<br>
<div align="center">
  <img src="./media/WEBP/InteractionPowerUp.webp" alt="Interaction example" width="70%">
</div>
<br>

- **[Action Camera]:** A dedicated sequence where the camera locks onto a fixed perspective, temporarily shifting the focus to pure platforming gameplay. By removing free camera control, this segment emphasizes precision, spatial timing, and clear level readability, challenging the player to make deliberate use of their movement abilities.

<br>
<div align="center">
  <img src="./media/WEBP/ActionCamera.webp" alt="Action Camera example" width="70%">
</div>
<br>

---

## 🧩 Systems

This repository hosts the playable build only; the source code is kept private. Below is an overview of the core technical systems implemented:

- **Hierarchical Character Controller (FSM)** Player movement and actions are driven by a Hierarchical Finite State Machine structured around root states and sub-states (e.g., separating broad locomotion contexts from granular actions). Rather than overloading state classes, the controller delegates responsibilities to dedicated handlers for collision detection (powered by a custom sensor kit), input buffering/processing, animation control, and state switching.

- **Event & Cinematic Orchestrator:** A centralized orchestration system coordinates interaction events, action sequences, and cinematics across the game world. It supports priority flags to resolve overlapping triggers cleanly and allows synchronous event execution, ensuring that camera shifts, animations, UI prompts, and gameplay locks stay tightly aligned.

- **Hierarchical Manager Architecture:** Core game systems are organized under a hierarchical manager structure designed to maximize decoupling. By isolating responsibilities across clearly scoped managers, individual features (combat, audio, UI, interactions, and progression) communicate without tight dependencies, simplifying debugging and future feature expansion.


---

## 🪄 Future Developments

The build includes an experimental version of a next-generation character controller aimed at improving movement precision and expanding traversal mechanics like diving, crouching, jump variations, and ledge grabbing and more!. 