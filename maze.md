# Doommaze — Maze and World Design

## Purpose
Define how Doommaze maps are built, explored, tested, and expanded. This document describes the intended design; it does not mean every feature is implemented yet.

## Current Prototype
- The project currently contains one fixed, grid-based maze in `index.html`.
- The map is rendered as a first-person 3D environment with Three.js.
- The current layout contains corridors, turns, wall sections, and connected open spaces.
- The player can move with WASD, look with the mouse, and run with Shift.
- Wall collision is handled against the grid.

## Design Direction
The confirmed project direction is modern 3D browser gameplay inspired by classic maze shooters. The exact art theme and final map layout are still **to be decided**.

Suggested starting direction:
- Mix corridors with larger rooms so exploration and navigation both matter.
- Use readable landmarks, lighting, and distinct room shapes to help players recognize locations.
- Keep routes understandable and avoid dead ends that feel unfair in competitive matches.
- Use original textures, geometry, names, and visual identity.

## Map Structure
Maps should be represented as a grid or another clearly documented layout format.
- A solid cell represents a wall.
- An open cell represents walkable floor.
- Spawn locations must be separated enough to avoid immediate player overlap.
- Important areas should have more than one route where practical.
- Doors, lifts, secret routes, and interactive objects are future options, not current features.

## Environment and Atmosphere
Pending user choice:
- Dark industrial / mysterious
- Futuristic sci-fi facility
- Fantasy-inspired environment
- A combination of styles

The final visual theme should be consistent within each map and readable during fast movement.

## Map Count and Generation
Pending user choice:
- One carefully designed map
- Several hand-designed maps
- Procedurally generated layouts

Recommended development order: finish and test the current hand-designed map first, then add more maps or generation only after the basic movement and collision are reliable.

## Destructible Environment
Pending user choice. If destruction is added, begin with non-essential decorative objects. Destruction must not trap players, break navigation, or make the map unfair.

## Gameplay and Accessibility
- Provide clear visual contrast between walls, floors, doors, and interactive areas.
- Keep lighting atmospheric without making navigation impossible.
- Ensure spawn points and routes are tested from every player's perspective.
- Test keyboard/mouse controls and consider touch controls only if mobile support becomes a goal.

## Acceptance Checklist
- [ ] Player can navigate every intended route.
- [ ] No unintended gaps or places where the player gets stuck.
- [ ] Collision matches visible geometry.
- [ ] Spawn points are safe and reasonably balanced.
- [ ] Major rooms and routes are visually recognizable.
- [ ] The map runs smoothly in supported browsers.
- [ ] Multiplayer movement can be tested on the same map once networking exists.

## Open Decisions
The map layout preference, visual atmosphere, number of maps, and destructible-environment preference need the user's confirmation.
