# Doommaze — Enemies and Game AI

## Purpose
Record optional non-player characters and simple game-AI ideas for future modes.

## Current Status
Enemies are **not part of the current prototype**. The first priority is to finish the maze, player controls, and multiplayer foundation. The user has not yet requested enemies as a core feature.

## Design Context
If enemies are added later, their visual design should fit Doommaze's dark industrial and mysterious atmosphere. Any equipment or effects used by AI characters should follow the game's fictional sci-fi art direction.

## Design Goals
- Give each type a recognizable role and visual silhouette.
- Make behavior understandable and predictable.
- Use simple navigation that respects the map's walls and corridors.
- Keep difficulty fair for the selected game mode.
- Use original fictional designs and effects.

## Possible Roles
- **Patroller:** follows a simple route through a designated area.
- **Sentinel:** watches a location and reacts when a player enters its zone.
- **Chaser:** follows a player within a limited area and gives clear warning cues.
- **Objective guardian:** protects a point or item in a future objective mode.

These are optional concepts, not confirmed features.

## AI Systems
Potential systems include:
- Waypoint or grid-based navigation.
- Basic state machine: idle, patrol, investigate, pursue, return.
- Line-of-sight checks that respect walls.
- Simple difficulty settings.
- Server-controlled behavior if enemies appear in multiplayer.

## Multiplayer Considerations
For shared matches, enemy state should be controlled consistently by the server or a single authoritative simulation. Avoid each client independently deciding enemy positions or outcomes.

## Acceptance Checklist
- [ ] Enemies navigate without passing through walls.
- [ ] Their behavior is readable to players.
- [ ] They do not block essential routes unfairly.
- [ ] Performance remains stable.
- [ ] Multiplayer clients see consistent enemy state.

## Open Decision
Whether Doommaze should include enemies at all, and whether they belong in a separate cooperative mode, is **not yet decided**.
