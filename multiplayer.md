# Doommaze — Multiplayer

## Confirmed Design Decisions
- Target match size: **2–8 players**.
- Both **Free-for-All** and **team matches** should be available.
- Players share the same map and match session.

## Purpose
Define the online multiplayer experience and the technical plan for shared matches.

## Important Hosting Detail
GitHub Pages can host the static browser client (HTML, CSS, JavaScript, and assets). It does **not** run a persistent real-time game server. Multiplayer therefore needs a separate server or hosted networking service.

## Core Features
- Create a match.
- Join a match using a room code or link.
- Show current players in a lobby.
- Let the host select Free-for-All or team mode.
- Start a match when the required conditions are met.
- Synchronize player positions and rotations.
- Handle disconnects and reconnects.
- End a match and display results.

## Game Modes
### Free-for-All
Each player competes individually. The match tracks each player's score and determines an individual winner using the selected match rules.

### Team Matches
Players are assigned to teams. Teams compete using a shared score or objective. Team sizes should be balanced where possible.

The lobby should let the host choose the mode before starting a match.

## Suggested Technical Approach
A real-time WebSocket-based server is a suitable starting point for a small browser game. The final provider and hosting plan are **not yet selected**.

The client should send player input or movement intent. The server should validate and distribute authoritative shared state where practical. Clients should interpolate remote-player movement to make it appear smooth.

## Data to Synchronize
- Room ID and match phase
- Selected game mode and map
- Player IDs and display names
- Player positions and rotations
- Team or score data, if the selected mode needs them
- Shared match timer and result
- Relevant pickup or objective state

Avoid sending unnecessary data every frame. Choose update rates and message formats based on testing.

## Reliability and Fairness
- Validate room membership on the server.
- Validate important gameplay events server-side.
- Handle stale connections and duplicate join attempts.
- Prevent a disconnected player from occupying a slot forever.
- Enforce a maximum room size of eight players.
- Do not rely on GitHub Pages for server-side authority.

## Privacy and Safety
- Do not collect unnecessary personal information.
- Use temporary display names or randomly assigned player names by default.
- Do not expose server secrets or private keys in browser code or the GitHub repository.
- Provide a simple way to leave a match and report technical problems.

## Development Stages
1. Choose a multiplayer server/provider.
2. Build room creation and joining.
3. Synchronize player presence and movement.
4. Add Free-for-All and team rules.
5. Test with two players.
6. Increase testing gradually up to eight players.
7. Test disconnects, reconnects, latency, and browser compatibility.

## Acceptance Checklist
- [ ] Two players can join the same room.
- [ ] Players see one another in the same map.
- [ ] Movement updates smoothly.
- [ ] Both Free-for-All and team modes can be selected.
- [ ] Room capacity is enforced at eight players.
- [ ] Disconnect and reconnect behavior is understandable.
- [ ] Match state stays consistent.
- [ ] Multiplayer works with the client on GitHub Pages and the server hosted separately.
