# Doommaze — Player and Controls

## Purpose
Define the player character, first-person camera, movement, interface, and match lifecycle.

## Current Prototype
The current `index.html` includes:
- First-person camera.
- WASD movement.
- Mouse-look using pointer lock.
- Shift to run.
- Basic wall collision.
- Escape / pointer-lock exit behavior.

The prototype is single-player at this stage. Health, respawning, multiplayer identity, and a full settings menu are not yet implemented.

## Movement Goals
- Responsive first-person movement.
- Consistent movement speed in all directions.
- Collision that prevents walking through walls.
- Camera pitch limits to prevent unnatural camera rotation.
- Clear pause and pointer-lock behavior.
- Movement should feel consistent across supported desktop browsers.

## Proposed Controls
| Action | Default control |
|---|---|
| Move forward | W |
| Move backward | S |
| Move left | A |
| Move right | D |
| Look | Mouse |
| Run | Shift |
| Pause / release mouse | Escape |

Controls should eventually be configurable.

## Player State
When gameplay systems are added, a player state may include:
- Player ID and display name
- Position and rotation
- Current movement state
- Health or match status, if used by the selected mode
- Selected futuristic equipment or utility item
- Score and team, if applicable
- Alive / waiting / respawning state

In multiplayer, the server must validate important shared state rather than trusting client values.

## HUD and Menus
Planned interface elements:
- Start screen and join/create match flow
- Crosshair or central aiming marker
- Match timer and score
- Player status
- Equipment status, if equipment is implemented
- Pause menu and settings
- Match-end screen

Only show information relevant to the selected game mode.

## Accessibility and Comfort
- Offer sensitivity settings.
- Keep interface text readable.
- Avoid excessive camera shake or flashing effects.
- Provide clear feedback for pause, errors, and connection loss.

## Acceptance Checklist
- [ ] Movement is smooth and predictable.
- [ ] Collision prevents wall clipping.
- [ ] Mouse-look works and can be released safely.
- [ ] Pause and resume work.
- [ ] HUD remains readable at common screen sizes.
- [ ] Player state can be synchronized in multiplayer.
- [ ] Rejoining or disconnecting does not leave a broken match state.
