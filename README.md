# SISO — Snake In Snake Out

**SISO (Snake In Snake Out)** is a fast-paced, arcade-style browser twist on the classic Snake game created by **Oluwatosin Bajomo**. Collect food, navigate glowing obstacles, and dodge fireballs from stage bosses across 10 vibrant stages and three escalating difficulty modes.

🎮 **[Play SISO Live](https://v0-siso-4.vercel.app)**

---

## Features

* **10 Unique Stages & Boss Fights:** Eat 10 foods in each stage to summon the stage boss. Dodge its incoming fireball volleys (starting at 5 fireballs in Stage 1 and increasing by 1 each stage) to advance.
* **Dynamic Obstacles:** Starting from Stage 2, glowing stage-themed obstacles appear on the board and grow more challenging as you progress.
* **Automatic Difficulty Progression:** Start on **Easy**, **Medium**, or **Hard**. Clearing all 10 stages on Easy automatically promotes you to Medium, and clearing Medium advances you straight into Hard mode.
* **Second-Chance Rewarded Continue:** Lose a life? Choose to retry immediately or watch a 15-second spotlight screen to recover `+1` life and keep your run alive.
* **Custom Web Audio Synthesizer:** Built-in procedural sound effects with selectable intro themes (*Snake Charmer*, *Arcade Fanfare*, *Synthwave Rise*, *Chiptune Jingle*), eating effects, crash sounds, and volume controls.
* **Play Anywhere:** Responsive layout supporting **Arrow keys / WASD**, **on-screen directional pad**, and **touch swipe controls** on mobile and desktop browsers.

---

## How to Play

1. **Choose Your Difficulty:** Select **Easy** (Slow & steady), **Medium** (Balanced), or **Hard** (Lightning fast), and customize your sound effects.
2. **Collect 10 Foods:** Guide your snake to eat 10 foods while avoiding walls, glowing obstacles, and your own tail.
3. **Survive the Boss:** Once 10 foods are eaten, the stage boss appears at the top of the arena and launches fireballs toward your snake. Dodge every fireball to clear the stage.
4. **Conquer All Modes:** Beat Stage 10 to advance to the next difficulty tier and claim the ultimate SISO victory.

---

## Controls

| Platform | Movement | Pause / Resume |
| :--- | :--- | :--- |
| **Desktop** | `Arrow Keys` or `W A S D` | `Space`, `P`, or `Esc` |
| **Mobile / Tablet** | Swipe on the board or tap the on-screen D-Pad | Tap the center pause button |

---

## Tech Stack

* **HTML5 Canvas** for 60fps rendering, particle bursts, and animated intro visuals
* **Vanilla JavaScript (ES6+)** for game loop, collision detection, and state management
* **Web Audio API** for zero-dependency procedural music and sound effects
* **CSS3** with responsive viewport scaling and safe-area support
* **Hosted on Vercel** with continuous deployment from GitHub

---

## Author

Created by **Oluwatosin Bajomo** ([@TosineBadges](https://github.com))
