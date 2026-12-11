# Doommaze — Game Modes and Match Rules

## Confirmed Design Decision
Doommaze should include **both Free-for-All and team matches**.

## Multiplayer Target
The project goal is to support 2–8 players in browser-based matches.

## Confirmed Modes

### Free-for-All
- Every player competes individually.
- Each player has an individual score.
- The match ends when the timer expires or another configured condition is met.
- The highest score wins.

### Team Match
- Players are assigned to teams.
- Teams share a score or objective.
- Team sizes should be balanced when possible.
- The match ends when the timer or objective condition is reached.

The lobby should let the host choose the mode before starting the match.

## Possible Future Modes
- **Time Trial:** explore a map and complete a route as quickly as possible.
- **Objective Control:** teams compete to hold designated areas.
- **Cooperative Exploration:** players work together to complete map objectives.

These are future ideas only and are not part of the confirmed first-release scope.

## Match Flow
1. Open the game.
2. Create or join a room.
3. Wait in the lobby.
4. Host selects a mode and map.
5. Players confirm readiness.
6. Match begins.
7. Match ends when its rules are met.
8. Results are displayed.
9. Players can return to the lobby or play again.

## Match Settings
Potential settings:
- Selected map
- Selected mode
- Match duration
- Player limit (maximum eight)
- Score target, if applicable
- Private or invite-only room

Settings should have sensible defaults and be validated by the server.

## Fairness
- All players in a match use the same rules.
- The server determines the official score and match result.
- Team assignment should avoid unfair team sizes.
- Spawn locations should be tested for each map and mode.

## Acceptance Checklist
- [ ] Lobby displays players and room status.
- [ ] Host can select Free-for-All or team mode.
- [ ] Match starts and ends reliably.
- [ ] Score and timer remain synchronized.
- [ ] Results are shown consistently to all players.
- [ ] Players can return to the lobby and start another match.
