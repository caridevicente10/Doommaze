# Doommaze — Multiplayer

## Purpose
Define the online multiplayer experience and the technical plan for shared matches.

## Confirmed Goal
- Browser-based game opened through a shareable link.
- Target match size: **2–8 players**.
- Players should explore the same 3D map in one shared session.
- Match creation and joining should be straightforward.

## Important Hosting Detail
GitHub Pages can host the static browser client (HTML, CSS, JavaScript, and assets). It does **not** run a persistent real-time game server. Multiplayer therefore needs a separate server or hosted networking service.

## Core Features
- Create a match.
- Join a match using a room code or link.
- Show the current players in a lobby.
- Start a match when the required conditions are met.
- Synchronize player positions and rotations.
- Handle disconnects and reconnects.
- End a match and display results.

## Suggested Technical Approach
A real-time WebSocket-based server is a suitable starting point for a small browser game. The final provider and hosting plan are **not yet selected**.

The client should send player input or movement intent. The server should validate and distribute authoritative shared state where practical. Clients should interpolate remote-player movement to make it appear smooth.

## Data to Synchronize
- Room ID and match phase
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
- Keep the maximum room size at eight players unless the project goal changes.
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
4. Add match state and game-mode rules.
5. Test with two players.
6. Increase testing gradually up to eight players.
7. Test disconnects, reconnects, latency, and browser compatibility.

## Acceptance Checklist
- [ ] Two players can join the same room.
- [ ] Players see one another in the same map.
- [ ] Movement updates smoothly.
- [ ] Room capacity is enforced at eight players.
- [ ] Disconnect and reconnect behavior is understandable.
- [ ] Match state stays consistent.
- [ ] Multiplayer works while the client is hosted on GitHub Pages and the server is hosted separately.
