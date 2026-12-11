# Doommaze — Arcade Equipment and Gameplay Items

## Purpose
Describe the fictional equipment and gameplay-item system for Doommaze. All equipment is designed as stylized game content, not as real-world weapon guidance.

## Design Principles
- Keep the game arcade-like, readable, and easy to understand.
- Use original names, shapes, sounds, and visual effects.
- Avoid realistic technical specifications or real-world weapon instructions.
- Balance equipment so that player skill, movement, and map knowledge remain important.
- Make visual effects clear without obscuring the play area.

## Equipment Categories
Possible fictional categories (final selection is pending):
- **Starter item:** a simple, reliable option available to every player.
- **Rapid-energy item:** a quick-use fictional energy effect with modest impact.
- **Charged-energy item:** a slower, more deliberate energy effect.
- **Area-control item:** a temporary visual or gameplay zone that encourages players to reposition.
- **Utility item:** a non-damaging tool such as a short boost, temporary shield, or scanner.

These are concepts only; none should be treated as implemented until added to the game code.

## Shared Item Data
Each item should have clearly defined game data:
- Unique ID and display name
- Category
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
- Make powerful effects easy to recognize and avoid.
- Test item placement from all spawn points.
- Review balance using playtests rather than assumptions.

## Visual and Audio Direction
Use original, lightweight effects that fit the chosen world theme. Effects should be readable, brief, and performance-friendly.

## Open Decisions
- Realistic, futuristic, or mixed fictional visual style: **not yet chosen**.
- Final item list and names: **not yet chosen**.
- Whether pickups are fixed or randomized: **not yet chosen**.
- Exact gameplay values should be decided during implementation and playtesting.

## Acceptance Checklist
- [ ] Every item has a clear purpose.
- [ ] Items are visually distinct.
- [ ] Pickups and cooldowns behave consistently.
- [ ] The HUD communicates item status.
- [ ] No item makes matches unfair or confusing.
- [ ] All item effects work in multiplayer after server validation is added.
