# Old School Racing Game

A retro, pseudo-3D racing game drawn entirely on an HTML5 canvas. You drive a small car down an endless winding road with mountains on the horizon, controlling speed and steering with the arrow keys while a speedometer shows how fast you're going.

![Old School Racing Game screenshot](Screenshot%20of%20Car.png)

## Features

- Pseudo-3D road with random curves, striped ground and road lines that scroll with your speed
- Parallax mountain background that shifts as the road curves
- Arrow-key controls: **Up** to accelerate, **Down** to brake, **Left/Right** to steer
- Simple physics: acceleration, braking, friction and a top speed
- Car body that leans when turning
- Analogue-style speedometer HUD drawn on the canvas
- No images or libraries: everything is drawn with the Canvas 2D API

## Tech stack

- HTML5 Canvas
- CSS3
- Vanilla JavaScript

## How to run

**Live demo:** https://amithviswas.github.io/Old-Car-Game/

Or run it locally:

```bash
git clone https://github.com/amithviswas/Old-Car-Game.git
cd Old-Car-Game
```

Then open `index.html` in any modern browser. No build step or install is needed.

## Project structure

```
Old-Car-Game/
├── index.html             # Canvas element
├── style.css              # Page background and centring
├── script.js              # Rendering, road generation, controls and HUD
└── Screenshot of Car.png  # Preview image
```

## Author

**Amith Viswas Reddy**

- Portfolio: [avr-portfolio-m5.netlify.app](https://avr-portfolio-m5.netlify.app)
- GitHub: [@amithviswas](https://github.com/amithviswas)
- LinkedIn: [amith-viswas-reddy](https://www.linkedin.com/in/amith-viswas-reddy)

## License

Released under the [MIT License](LICENSE).
