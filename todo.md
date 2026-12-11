# Doommaze — Development To-Do List

This checklist tracks implementation work. Update it when a task is actually completed and tested.

## Phase 1 — Verify the Existing Prototype
- [ ] Enable GitHub Pages from the `main` branch and root folder.
- [ ] Confirm the public page loads.
- [ ] Test WASD movement and mouse-look.
- [ ] Test wall collision around the full map.
- [ ] Check browser console for errors.
- [ ] Test performance on the target devices.

## Phase 2 — Finish the Design Decisions
- [ ] Choose the maze layout direction.
- [ ] Choose the visual atmosphere.
- [ ] Decide whether the game will have one map, several maps, or generated maps.
- [ ] Decide whether any environment objects can be destructible.
- [ ] Choose the fictional equipment style and item list.
- [ ] Decide whether enemies are included.
- [ ] Choose Free-for-All, teams, or both.
- [ ] Confirm which optional game modes belong in the first release.

## Phase 3 — Improve the Browser Game
- [ ] Rename prototype title and HUD to Doommaze.
- [ ] Improve map materials, lighting, and visual landmarks.
- [ ] Improve collision and movement feel.
- [ ] Add start, pause, and settings screens.
- [ ] Add map selection if multiple maps are approved.
- [ ] Add a basic HUD and match state.

## Phase 4 — Multiplayer
- [ ] Choose a WebSocket server or hosted multiplayer service.
- [ ] Set up server hosting separately from GitHub Pages.
- [ ] Implement room creation and joining.
- [ ] Add player names and lobby display.
- [ ] Synchronize player movement.
- [ ] Add disconnect and reconnect handling.
- [ ] Test with two players, then scale toward eight.

## Phase 5 — Gameplay and Polish
- [ ] Implement the approved game mode(s).
- [ ] Add scoring and match results.
- [ ] Add approved fictional equipment and pickups.
- [ ] Add optional enemies only if confirmed.
- [ ] Test fairness and performance.
- [ ] Fix bugs and document known limitations.

## Release Checklist
- [ ] Public game link works.
- [ ] No private keys or server secrets are stored in the client repository.
- [ ] Controls and match rules are documented.
- [ ] Multiplayer has been tested with the intended player count.
- [ ] README explains how to play and where to report issues.
- [ ] The project goal document reflects the actual release state.
