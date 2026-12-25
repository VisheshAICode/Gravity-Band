# Gravity Band

**Nobody is playing this song. Only gravity.**

A bright orange horn throws steel balls into the air. Each one lands on a marimba bar, a brass bell, a bass bar or a drum, exactly on the beat. Together, 272 falling balls play a whole song.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- 272 balls, one for every note of the song
- Every throw is solved backwards: the code knows when and where a ball must land, then finds the speed it needs
- 41 things to hit: 19 marimba bars, 11 brass bells, 6 bass bars, 4 drums and a cymbal
- Bars dip and glow when they are hit, then the ball bounces into a chrome ring and rolls away
- Live sound: the page plays a note only when its ball lands
- Play it yourself: press a letter key or click a bar, and the machine throws a ball for you
- No 3D model files, no image files, no sound files

## Technologies

JavaScript, Three.js, WebGL2 (GLSL shaders) and the Web Audio API.

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox with graphics acceleration turned on.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Gravity_Band.zip` anywhere.

## Run it

**Easy way:** double-click `index.html` and press **Let them fall**. The finished program is already built in `band.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| **Let them fall**, or `Enter` | Start the song from the beginning |
| `1` to `4` | Jump to Drop, Groove, Melody or Storm |
| Letter keys | Throw a ball at a marimba bar |
| Click a bar, bell or drum | Throw a ball at it |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `Space` | Pause |

You hear your note about one second after the key press, because the ball has to fly first.

After 19 seconds the song ends and the machine is yours to play.

**About the sound:** the page makes its sound with small synthesizers. The music in the reel is the same song with the same timing, played with recorded instrument samples, so it sounds richer.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Gravity_Band/
├── index.html
├── style.css
├── band.js             the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         scene, light, camera and controls
    ├── score.js        the song, written as text
    ├── flight.js       solves every throw backwards
    ├── machine.js      bars, bells, drums, rings and horn
    ├── sound.js        small synthesizers
    └── finish.js       glow, film colour and grain
```

## How it works

1. `score.js` holds the song as lines of notes, 16 steps in a bar.
2. Each note has a time and a place. `aim` in `flight.js` works out how fast a ball must leave the horn to be there at that moment.
3. `where` gives the position of a ball at any time, so the animation never drifts away from the music.
4. When a ball lands, its bar dips, glows and rings.

The bounce off the bar and the roll along the ring are choreographed with formulas. The balls do not collide with each other.

## Make it yours

- Write your own song: change `RIFF`, `LOW` and `TUNE` in `src/score.js`. New notes get their own bars automatically
- Gravity: `G` in `src/flight.js`. Lower numbers give slow, floating throws
- Colours: the materials in `src/machine.js`
- Camera: `SHOTS` in `src/main.js`

## Licence note

`band.js` contains Three.js, which is published under the MIT licence.
