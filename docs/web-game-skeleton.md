# Web-game skeleton conventions

General structure rules (change locality, flat start, feature folders,
named exports, banned junk-drawer names) are in `../AGENTS.md`; this
file holds only the game-specific skeleton.

## Skeleton

```
game/
  README.md  AGENTS.md
  docs/spec.md            # invariants: core verbs, failure, economy
  public/                 # fixed-name assets copied as-is
  src/
    main.ts               # entry: explicit initialization, wiring only
    scenes/               # flow: menu, play, result, pause
    entities/             # objects: player, enemy, pickup
    systems/              # cross-object rules: collision, spawning, scoring
    core/                 # engine-free pure logic, most testable
    services/             # platform SDK wrapped in one file per portal
    assets/               # imported sprites, audio, fonts
  tests/                  # cross-feature integration and e2e
  tools/                  # build, packaging, asset conversion scripts
```

## Rules

- scenes/ owns flow only: which screen, transitions, pause/resume.
  Gameplay rules do not live in scenes.
- entities/ owns one object kind each: its state, update, rendering
  hookup. Entities do not reach into other entities; cross-object
  interaction goes through systems/.
- systems/ owns rules spanning objects: collision, spawning,
  scoring, difficulty ramp. A system reads entity state and applies
  the rule; it does not own rendering.
- core/ is engine-free pure logic: grid math, level generation,
  solver, scoring formulas. No DOM, no canvas, no portal SDK. This is
  the most testable layer and carries unit tests beside the code.
  Dependency direction: scenes/entities/systems may import core/;
  core/ imports nothing from them.
- services/ wraps each platform SDK in one file (one per game
  portal, plus plain web). Swapping portal means editing one file;
  gameplay code calls the service interface, never the SDK directly.
- Named exports only, no default export: a wrong import name fails
  loudly instead of silently binding the wrong thing.
- Each feature folder has a clear public exit; other code imports
  through it, not into internals. An index file is the usual form,
  not mandatory for tiny features.
- Start flat for small prototypes; introduce scenes/entities/systems
  when files cohere around those roles, not on day one.
