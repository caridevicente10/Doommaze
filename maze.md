# Doommaze — Maze and World Design

## Confirmed Design Decisions
- **Layout:** A mix of corridors and large rooms.
- **Atmosphere:** Dark, industrial, and mysterious.
- **Map count:** Several different maps.
- **Destructible environment:** No. Keep the environment intact during matches.

## Purpose
Define how Doommaze maps are built, explored, tested, and expanded.

## Current Prototype
- One fixed, grid-based maze is currently in `index.html`.
- The map is rendered as a first-person 3D environment with Three.js.
- The current layout contains corridors, turns, wall sections, and connected open spaces.
- The player can move with WASD, look with the mouse, and run with Shift.
- Wall collision is handled against the grid.
- The prototype is not yet a collection of finished maps.

## World Style
The world should feel dark, industrial, and mysterious. Possible visual elements include:
- Heavy metal wall panels and industrial structures.
- Concrete or metal floors.
- Pipes, vents, cables, machinery, and large structural supports.
- Controlled pools of light, warning lights, and shadowed corners.
- Distinctive room shapes and landmarks to make navigation easier.

These are art-direction suggestions; individual map details can be chosen during level design. Use original assets and visual identity.

## Map Structure
Each map should combine:
- **Corridors:** provide routes, connections, and moments of navigation.
- **Large rooms:** create recognizable spaces and areas where players can maneuver.
- **Landmarks:** help players understand where they are.
- **Alternative routes:** where practical, avoid making every encounter depend on one narrow passage.

Maps should be represented using a documented grid or another clear layout format.
- Solid cells represent walls.
- Open cells represent walkable floor.
- Spawn locations should be separated enough to avoid immediate overlap.
- Collision should match visible geometry.

## Multiple Maps
Doommaze should eventually include several distinct maps rather than only one large map. Each should have its own layout while following the same industrial atmosphere.

Recommended order:
1. Finish and test the current prototype map.
2. Create a second map with a noticeably different route structure.
3. Add further maps after the map-selection and loading systems are ready.

## Intact Environment
Map geometry and important environmental structures should remain intact during matches. Destructible walls and destructible environment objects are **not planned**. This keeps navigation and map balance consistent.

## Lighting and Navigation
- Use atmospheric lighting without making routes impossible to see.
- Give important rooms recognizable visual identities.
- Keep the contrast between walls, floors, doors, and interactive objects clear.
- Avoid visual effects that obscure players or important paths.

## Multiplayer Map Requirements
- Test every spawn location for fairness.
- Avoid spawn points that look directly into an unavoidable narrow route.
- Ensure all intended routes are accessible to every player.
- Keep the map geometry consistent for all players in a match.

## Acceptance Checklist
- [ ] The first map has a mix of corridors and large rooms.
- [ ] The industrial atmosphere is consistent and readable.
- [ ] No unintended gaps or places where the player gets stuck.
- [ ] Collision matches visible geometry.
- [ ] Environment geometry remains intact during matches.
- [ ] Several distinct maps are created and selectable.
- [ ] Spawn points and routes are tested for all supported modes.
- [ ] Maps run smoothly in supported browsers.
