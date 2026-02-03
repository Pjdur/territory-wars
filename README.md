# Territory Wars

A fast-paced, real-time strategy game built with pure HTML5 Canvas and JavaScript. Command your tiles, manage your reserves, and dominate the grid against three aggressive AI opponents.

## How to Play

- Objective: Capture as many tiles as possible before the timer runs out.
Capture: Drag from one of your tiles to an adjacent neutral or enemy tile to send 50% of your troops.
- Production: Tiles automatically generate troops over time up to a maximum capacity.
- Reserves: You accumulate "Reserve Funds" over time. Use them to instantly boost a single tile or mass-deploy across your entire empire.
- Auto-Combat: Toggle Auto-Combat mode to allow your frontline tiles to automatically expand into weak territory.

## Key Features

- Adaptive AI: Three AI bots with "Emergency Fund" logic. They become more aggressive and deploy instant reinforcements if they are close to being eliminated.
- Strategic Balancing: Different troop caps for humans and bots to provide a challenging but fair experience.
- Real-time Combat: Smooth particle effects and projectile animations to make it more fun.
- Custom Difficulty: A settings menu to change troop caps, game speed, and Ai aggression on the fly.

## Technology Stack

- Frontend: HTML5, CSS3 (Tailwind CSS for UI)
- Engine: Custom Canvas 2D Rendering Loop
- Styling: Tailwind CSS via CDN

## Installation

No build process required! Simply clone the repository and open index.html in any browser.

```bash
git clone [https://github.com/Pjdur/territory-wars.git](https://github.com/Pjdur/territory-wars.git)
cd territory-wars
open index.html
```

## License

All the code is open-source and available under the MIT License.