# Doommaze — Project Goals

## Vision

Build **Doommaze**, a browser-based, multiplayer first-person maze shooter inspired by the fast-paced feel and maze exploration of classic *DOOM*, with modern 3D visuals.

The game should be easy to open through a web link, without requiring players to install a desktop application.

## Main Goals

1. **Browser-based gameplay**
   - Run in a modern web browser.
   - Provide a shareable link so players can access the game easily.
   - Keep the controls simple and responsive.

2. **Modern 3D maze**
   - Create an atmospheric first-person 3D environment.
   - Include connected corridors, rooms, turns, and larger central areas.
   - Add lighting, shadows, textures, and visual details to make the maze easier and more interesting to explore.
   - Build additional maps after the first maze prototype.

3. **Multiplayer**
   - Support **2–8 players** in a shared game session.
   - Show other players moving through the same map.
   - Keep player movement and game-state updates synchronized.
   - Add a way to create or join a match.

4. **Classic arena-shooter feel**
   - Focus on quick movement, exploration, and competitive matches.
   - Add game mechanics and visual effects that fit an arcade-style experience.
   - Keep the presentation original rather than copying DOOM's protected assets, maps, sounds, or branding.

5. **Reliable publishing**
   - Store the project source code in the public GitHub repository.
   - Use GitHub Pages to publish the browser client.
   - Use a separate compatible server or hosting service for real-time multiplayer networking, because GitHub Pages only hosts static files.

## Development Roadmap

### Phase 1 — Maze Prototype
- [x] Create the initial HTML first-person maze.
- [x] Add basic WASD movement and mouse-look controls.
- [x] Upload the prototype to the GitHub repository.
- [ ] Enable GitHub Pages and confirm the public game link works.
- [ ] Test movement, collision, and performance in the browser.

### Phase 2 — Improve the 3D World
- [ ] Improve wall, floor, and ceiling materials.
- [ ] Add more lighting and environmental details.
- [ ] Expand the maze and create additional map layouts.
- [ ] Add a start screen, pause screen, and basic settings.

### Phase 3 — Multiplayer Foundation
- [ ] Choose and set up a real-time multiplayer server.
- [ ] Create player sessions and room joining.
- [ ] Synchronize player positions and rotations.
- [ ] Test a match with multiple players, working toward the 2–8 player target.

### Phase 4 — Gameplay
- [ ] Add health and match rules.
- [ ] Add original, age-appropriate arcade-style gameplay mechanics.
- [ ] Add a scoreboard and match results.
- [ ] Add respawning and match restart functionality.

### Phase 5 — Testing and Release
- [ ] Test on different browsers and screen sizes.
- [ ] Fix bugs and improve performance.
- [ ] Test multiplayer stability with up to eight players.
- [ ] Publish a stable version and share the game link.

## Current Project Status

**Current milestone:** Phase 1 — Maze Prototype.

The first-person maze prototype has been uploaded as `index.html` in this repository. The next immediate task is to enable GitHub Pages, verify that the game opens from its public URL, and test the maze in a browser.

## Definition of Success

Doommaze will meet its main goal when players can open a shared browser link, join the same match with 2–8 players, explore the same modern 3D maze together, and play a stable multiplayer arcade-style game.

---

*This document is the project's living goal and roadmap. Update the checkboxes as features are completed.*
