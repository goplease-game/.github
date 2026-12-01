## Hi there 👋

This is the development hub of **go, please**.

### ✨ About the Project
A turn-based, hex-grid tactical PvP game with deterministic gameplay.

🎮 Play the game: [game.gopl.dev](https://game.gopl.dev)

For rules and mechanics, see [GAMEPLAY.md](../GAMEPLAY.md)

### 🏗️ Architecture
* **[Client](https://github.com/goplease-game/client)**: the game client (desktop and browser)\
  _Stack_: [Go](https://go.dev), [Ebitengine](https://ebitengine.org/), [EbitenUI](https://github.com/ebitenui/ebitenui)
* **[Game Server](https://github.com/goplease-game/game-server)**: WebSocket server for matches: matchmaking, game logic and bot\
  _Stack_: [Go](https://go.dev)
* **[Content Server](https://github.com/goplease-game/content-server)**: website and API: users, leaderboards, replays and game content\
  _Stack_: [Go](https://go.dev), [PostgreSQL](https://www.postgresql.org/), [templ](https://templ.guide/), [Tailwind](https://tailwindcss.com/)

![Architecture](architecture.drawio.svg)

### 🚧 Project Status
The game is actively developed and fully playable, but still in an early stage. Features, balance, and mechanics may change frequently.

### 🤝 How to get involved
We don't have formal contribution guidelines yet. We would be happy if you:

* Report bugs
* Suggest features and balance changes
* Discuss ideas and provide feedback on [Discord](https://discord.gg/zNCBEnvKQ)

For small fixes, open a PR directly. For larger changes, open an issue or ping us on Discord first.

### 🔗 Community
Join our [Discord Server](https://discord.gg/zNCBEnvKQ) for discussions, feedback, and announcements.

### 🗺️ Roadmap
See [ROADMAP.md](../ROADMAP.md) for planned features and improvements.
