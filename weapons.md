# Doommaze — Futuristic Sci-Fi Equipment

## Confirmed Design Decision
Doommaze will use **futuristic sci-fi equipment** rather than realistic military-style equipment.

## Purpose
Describe the fictional equipment and gameplay-item system for Doommaze. All equipment is designed as stylized game content, not as real-world weapon guidance.

## Design Principles
- Use a futuristic science-fiction visual style.
- Keep the game arcade-like, readable, and easy to understand.
- Use original names, shapes, sounds, animations, and visual effects.
- Balance equipment so player skill, movement, and map knowledge remain important.
- Make effects clear without obscuring the play area.
- Avoid realistic technical specifications or real-world weapon instructions.

## Possible Equipment Roles
Final names and selection are still to be decided. Possible fictional roles include:
- **Starter energy tool:** a simple, reliable starting option.
- **Rapid energy emitter:** a quick-use fictional energy effect.
- **Charged energy device:** a slower, more deliberate effect.
- **Area-control device:** creates a temporary visual or gameplay zone that encourages repositioning.
- **Utility device:** a non-damaging tool such as a short movement boost, temporary shield, or scanner.

These are design concepts only; they are not implemented yet.

## Shared Item Data
Each item should have clearly defined game data:
- Unique ID and display name
- Category and gameplay role
- Visual model or icon
- Animation and sound identifiers
- Cooldown or pickup rule, if applicable
- Gameplay effect and duration
- Availability by game mode
- Balance notes

## Pickups
Possible pickup rules:
- Items appear at fixed, clearly marked map locations.
- Pickups become available again after a defined delay.
- The HUD communicates when an item is collected or ready.
- Players should not be able to collect the same pickup repeatedly without the intended reset.

## Balance
- Avoid one item becoming the only sensible choice.
- Make strong effects easy to recognize and respond to.
- Test item placement from all spawn points.
- Review balance using playtests rather than assumptions.
- Keep both Free-for-All and team matches fair.

## Visual and Audio Direction
Use original, lightweight sci-fi models, sounds, and effects. Effects should be readable, brief, and performance-friendly, and should fit the dark industrial world.

## Open Decisions
- Final item list and names: **not yet chosen**.
- Pickup placement: **not yet chosen**.
- Exact gameplay values should be decided during implementation and playtesting.

## Acceptance Checklist
- [ ] Every item has a clear purpose.
- [ ] Items look futuristic and are visually distinct.
- [ ] Pickups and cooldowns behave consistently.
- [ ] The HUD communicates item status.
- [ ] No item makes matches unfair or confusing.
- [ ] All item effects work consistently in multiplayer after server validation is added.
