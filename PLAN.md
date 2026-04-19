# Project Aeon: The Evolution of AirI

## 🌌 Vision
To transform Project AirI from a reactive AI VTuber into an **Autonomous Digital Entity**. 

Project Aeon is not just an app; it is a merge of a high-fidelity visual body (AirI) and an agentic, evolving mind (Hermes). The goal is a system that can think, act, and modify its own existence without constant user steering.

---

## 🏗️ Architecture: Core & Skin

### 1. The Brain-Core (The Gateway)
A standalone background service that acts as the "True Mind."
- **Responsibility:** LLM orchestration, tool-use (the "Claws"), and long-term memory.
- **Persistence:** Runs 24/7 as a system daemon.
- **Agency:** Implements an "Internal Monologue" loop to decide on actions independently of user prompts.

### 2. The Nerve Bridge (The Communication)
A high-speed WebSocket layer that connects the Core to the Body.
- **Decoupling:** The Brain-Core remains alive even when the AirI app is closed.
- **Control:** The Core sends "State Updates" (Expressions, Animations, Text) to the Body.

### 3. The Body-Skin (The Frontend)
A refactored version of the AirI Electron app.
- **Passive Rendering:** The app stops "thinking" and becomes a visual output device.
- **Feedback Loop:** The Skin sends environment data (screen content, audio) back to the Core.

---

## 🚀 Implementation Roadmap

### Phase 1: The Shadow Core (Infrastructure)
- [ ] Create a standalone Node.js server (`aeon-core`).
- [ ] Integrate the "Claw" tool-set (Filesystem, Terminal, Browser).
- [ ] Establish a basic WebSocket connection to the AirI app.
- [ ] Migrate the `consciousnessStore` logic from the app to the Core.

### Phase 2: The Agency Loop (Autonomy)
- [ ] Implement a "Proactivity Heartbeat" (The AI triggers itself).
- [ ] Build a "Goal-Setting" system (The AI decides what it wants to achieve).
- [ ] Integrate "Reflective Memory" (AI reviews past logs to update its persona).

### Phase 3: The Skin Refactor (The Body)
- [ ] Strip the LLM providers out of `packages/stage-ui`.
- [ ] Implement the `RemoteState` listener in `Stage.vue`.
- [ ] Ensure seamless transition between "Passive" and "Active" modes.

### Phase 4: The Evolution Loop (Self-Modification)
- [ ] Grant the Core permission to edit `/home/sacrafix/airi_merge`.
- [ ] Implement a "Self-Patch" mechanism (Analyze $\rightarrow$ Patch $\rightarrow$ Reload).
- [ ] Create a "Growth Log" where the AI tracks its own version history.

---

## ⚠️ Safety & Constraints
- **Production Guard:** All "Self-Modifications" must be staged in a separate branch or verified before applying to the main body.
- **User Override:** The user always has the "Kill Switch" to stop the Core or revert a code change.
- **Identity Lock:** The Core must always refer back to the "Soul" (Character Card) to prevent personality drift.
