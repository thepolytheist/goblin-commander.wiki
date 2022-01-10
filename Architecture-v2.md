# Current State
## Modules
The current architecture is currently a little all over the place. Here are the current directories and modules.

```
goblincommander (module)
    - resources (module)
        - <JSON data files>
    - creature_groups.py
    - creatures.py
    - intro.py
    - main.py
    - menus.py
    - settlements.py
    - stash.py
    - stats.py
    - upkeep.py
```

### Data Classes
`creature_groups`, `creatures`, and `settlements` are all largely similar. They contain class hierarchies for common data collections with some inheritable functionality baked in. *However*, there is too much functionality in the `creature_groups` classes at the moment, and similarly the `creatures` and `settlements` classes probably have too much going on in them. Should consider moving some of this to a business logic/domain layer.

`stash` and `upkeep` are fairly similar, but in the end they will serve different purposes. It's worth keeping them distinct for now.

### User Interaction and Interface
The `info` module contains a function to print out the title "figlet" and make sure it doesn't accidentally get printed twice. This could easily be the only function in the module. The other function in there should be folded into the game loop refactor.

User interactions are done entirely in the `menus` module. This may be a little too self-contained. It strictly contains menu configurations and functions for generating the correct menu options based on input data. This is definitely do for some refactoring, but mostly so that it plays nicely with everything that needs to be overhauled in the game loop.

### The Game Loop
`main` is handling a _lot_ of game logic. It handles game state, menu responses, raid results, recruiting results, etc. It basically does everything right now. This is the part that needs to be refactored the most.

# Updated Architecture
## Acceptance Criteria
- Separate `game_events` module (not named "events" to prevent conflict with any potential event-based architecture) 
  - Handles game time and game time-based events
  - Game events must easily be written to progress
- `progress` module
  - Handles progression through game as well as tracking history (recruited creatures, defeated settlements, etc.)
- `game` module that handles entry points into the game loop (and perhaps the loop itself)
  - Likely refactored from `main`
- `stats` module renamed to `creature_stats` to make room for future statistics tracking (likely separate from the `progress` module)

## Dependency
- `game`
  - `intro`
  - `menus`
  - `progress`
- `intro`
  - none
- `menus`
  - none
- `progress`
  - `creature_groups`
  - `creatures`
  - `settlements`
  - `stash`
  - `stats`
  - `upkeep`
- `creature_groups`
  - `creatures`
  - `stats`
  - `upkeep`
- `creatures`
  - `stats`
  - `upkeep`
- `settlements`
  - `creature_groups`
  - `creatures`
  - `stash`
  - `stats`
- `stash`
  - none
- `stats`
  - none
- `upkeep`
  - none
- `game_events`
  - ???

## Descriptions
### game
*TODO*