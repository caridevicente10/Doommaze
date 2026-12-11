# Doommaze — Project Goals

## Vision
Build **Doommaze**, a browser-based, multiplayer first-person maze shooter inspired by the fast-paced exploration and arena action of classic maze shooters, with modern 3D visuals.

The game should be easy to open through a shareable web link, without requiring players to install a desktop application.

## Confirmed Design Decisions
- **Map layout:** A mix of corridors and large rooms.
- **Atmosphere:** Dark, industrial, and mysterious.
- **Maps:** Several different hand-designed maps.
- **Destructible environment:** No. Keep the environment intact.
- **Equipment style:** Futuristic sci-fi equipment and visual effects.
- **Multiplayer modes:** Both Free-for-All and team matches.
- **Extra ideas:** None supplied so far.

## Main Goals

1. **Browser-based gameplay**
   - Run in a modern web browser.
   - Provide a shareable link so players can access the game easily.
   - Keep the controls simple and responsive.

2. **Modern 3D world**
   - Create atmospheric first-person 3D environments.
   - Build several distinct maps.
   - Use connected corridors, larger rooms, turns, and recognizable landmarks.
   - Use a dark industrial and mysterious visual direction.
   - Keep map geometry intact during matches; destructible environments are not planned.

3. **Multiplayer**
   - Support **2–8 players** in a shared game session.
   - Offer both Free-for-All and team matches.
   - Show other players moving through the same map.
   - Keep player movement and match-state updates synchronized.
   - Add a way to create or join a match.

4. **Futuristic arcade equipment**
   - Use original fictional sci-fi equipment and effects.
   - Keep gameplay readable, balanced, and responsive.
   - Create original names, models, sounds, and effects.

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

### Phase 2 — Build the World
- [ ] Develop a dark industrial visual style.
- [ ] Refine the first map with a mix of corridors and large rooms.
- [ ] Create additional distinct maps.
- [ ] Keep map geometry non-destructible.
- [ ] Add a start screen, pause screen, and basic settings.

### Phase 3 — Multiplayer Foundation
- [ ] Choose and set up a real-time multiplayer server.
- [ ] Create player sessions and room joining.
- [ ] Synchronize player positions and rotations.
- [ ] Implement both Free-for-All and team match rules.
- [ ] Test a match with multiple players, working toward the 2–8 player target.

### Phase 4 — Gameplay
- [ ] Add health and match rules as appropriate to the selected modes.
- [ ] Add original futuristic sci-fi equipment and visual effects.
- [ ] Add a scoreboard and match results.
- [ ] Add respawning and match restart functionality.

### Phase 5 — Testing and Release
- [ ] Test on different browsers and screen sizes.
- [ ] Fix bugs and improve performance.
- [ ] Test multiplayer stability with up to eight players.
- [ ] Publish a stable version and share the game link.

## Current Project Status
**Current milestone:** Phase 1 — Maze Prototype.

The first-person maze prototype is in `index.html`. The next immediate task is to enable GitHub Pages, verify that the game opens from its public URL, and test the maze in a browser.

## Definition of Success
Doommaze will meet its main goal when players can open a shared browser link, join the same match with 2–8 players, choose Free-for-All or teams, explore one of several dark industrial 3D maps together, and enjoy balanced futuristic arcade gameplay.

---
*This document is the project's living goal and roadmap. Update the checkboxes as features are completed and tested.*
