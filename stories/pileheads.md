# PILEHEADS

**A physical-first card game, engineered for digital multiplayer.**

PILEHEADS is a 58-card shedding game for 2–5 players, combining a custom illustrated deck, fast tactical interruptions, bot opponents and private online multiplayer. The browser version is live at [pileheads.com/play](https://pileheads.com/play), and the source is public at [CartShift/pileheads](https://github.com/CartShift/pileheads).

**Role:** product design, game mechanics, full-stack engineering, interactive UI, testing and infrastructure.

## The engineering

- **Canonical deterministic rules engine** with move validation, bots and seeded simulations for edge cases.
- **Server-authoritative multiplayer** with private hand information, room revisions, reconnect and same-room rematches.
- **WebSocket updates** for live room state, with the rules engine as the source of truth.
- **Next.js, React and TypeScript** tabletop, with Node.js services and Neon PostgreSQL.
- **Email capture** after a completed first round, with double opt-in, so players who finish a game can be brought back for the physical deck launch.

## The interesting trade-off

**Game logic must win over animation.** A player cannot gain or lose a turn because an animation is slow. The rules engine and server decide what happened; the UI renders that committed outcome. This also prevents effects from accidentally exposing another player's hidden cards.

## Current status

Active product in playtesting and launch preparation: live online play, physical deck in supplier sampling, and email capture in production. No commercial release date has been announced.
