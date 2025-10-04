## Rust Module Family Cheat Sheet

### 0. Who is who?
- **Parent** → the module that declares `mod child;` (in a binary crate, that’s usually `main.rs`).
- **Child** → the file or folder brought in by that `mod`.
- **Siblings** → modules declared by the same parent (`board`, `snake`, `score` if all declared in `main.rs`).
- **Neighbors** → any other module in the crate that can visit once something is `pub`.

### 1. House layout
```
src/
├─ main.rs                // Parent (roof of the house)
├─ game/                  // Child named `game`
│  ├─ mod.rs              // Game’s parent room
│  ├─ movement.rs         // Game’s child (sibling inside game family)
│  └─ logic.rs            // Another game sibling
└─ score/                 // Child named `score`
   ├─ mod.rs              // Score’s parent room
   └─ ui.rs               // Score’s child
```

### 2. Parent introduces the kids (`main.rs`)
```rust
mod game;   // “I have a child named game.”
mod score;  // “I have a child named score.”

pub use score::ui::ScoreOverlay; // optional nickname for the neighbors
```

### 3. Each family introduces its own kids (`mod.rs`)
```rust
// game/mod.rs
pub mod movement;  // “movement is open to other families.”
mod logic;         // “logic stays private to the game family.”

// score/mod.rs
pub mod ui;        // “ui is open to other families.”
```

### 4. Talking within the same family (siblings under one parent)
```rust
// game/movement.rs wants to reach game/logic.rs
use super::logic::step_snake;
// super = “ask my parent (game), then my sibling (logic)”
```

### 5. Talking to other families (global neighbors)
```rust
// score/ui.rs wants GameStepEvent from game/movement.rs
use crate::game::movement::GameStepEvent;
// crate:: = “ask the roof (parent) about another child”
```

### 6. Handing out nicknames (short paths)
```rust
// main.rs
pub use game::movement::GameStepEvent;

// anywhere else
use crate::GameStepEvent; // thanks to the nickname
```

### 7. Summary
- `mod child;` → parent introduces the child; Rust loads `child.rs` or `child/mod.rs`.
- `pub mod child;` → parent leaves the door open so neighbors can visit.
- `super::child::Thing` → sibling in the same family asks the parent for its brother/sister.
- `crate::child::Thing` → module anywhere in the crate asks the top-level parent about another child.
- `pub use child::Thing;` → parent hands out a nickname so everyone can refer to the child directly.
