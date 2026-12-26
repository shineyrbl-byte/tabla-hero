# Tabla Hero

A concert in four lanes. Hit the bols in time, or the crowd goes home.

**Play it: https://shineyrbl-byte.github.io/tabla-hero/**

![Tabla Hero](screenshot.png)

## How to play

Hit each bol when it reaches the drums: D, F, J and K, or tap the lanes. Good timing makes the crowd bigger. Mistakes send people home. Four songs, each easy or hard.

## How it works

All the sound is made in the browser: falling sine waves for the tabla, and filtered waves for the harmonium. The notes follow the sound clock, so the picture and the music stay together. A hit is perfect within 55 milliseconds. The tunes were written for this game.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
