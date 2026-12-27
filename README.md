<div align="center">

# Sound Galaxy

**Your mic, turned into a little galaxy.**

Turns microphone input into a moving galaxy of particles in real time.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/Sound-Galaxy)

**[Website](https://soundgalaxy.senvor.dev/)**

<a href="https://soundgalaxy.senvor.dev/"><img src="images/preview.png" alt="Sound Galaxy running in the browser" width="800" /></a>

</div>

---

## What is it?

Sound Galaxy turns your Mic into a little Galaxy. Open it, allow the mic, and make some noise. Music, clapping, talking, whatever. The galaxy reacts to the Sound in real time.

It listens to your mic and splits the sound into 3 parts, each with its own color:

- **Pink = bass**, low booming sounds
- **Green = mid**, voices and most instruments
- **Blue = treble**, high sounds like hi-hats and whistles

When one part of the sound gets louder, its color gets bigger and moves more. Quiet means a calm galaxy, loud means chaos.

## Why I Built It

I wanted to make something you can actually play with instead of just looking at it. Music already feels like it has colors and movement, so I tried to show that on screen.

## Features

- **Mic auto adjust**, so it works whether you're quiet or loud.
- **Trails and stars** that follow the movement.
- **HUD** that shows what's going on.
- **Help screen** with **H**.
- **Tap to start** on phones.
- **Dark and light themes** with the button in the corner. It remembers your pick.

## Controls

- **Click or tap anywhere** - turn on the mic
- **H** - help on or off
- **Theme button** - switch between dark and light

## Getting Started

### Dependencies

- A modern browser (Chrome, Firefox, Edge or Safari) and a mic
- [p5.js](https://p5js.org/) v1.9.4 and p5.sound, pulled in from a CDN so there's nothing to install
- A local server for running it locally, like Python's

### Installing

```
git clone https://github.com/Senvor/Sound-Galaxy.git
cd Sound-Galaxy
```

There's no build step and no packages.

### Running it

- The quickest way is the live link at https://soundgalaxy.senvor.dev/, then allow the mic.
- To run it locally, start a local server inside the folder:

```
python -m http.server 8000
```

Then head to http://localhost:8000

## Help

- Nothing moving? Click or tap the page once, the mic only starts after that.
- Mic blocked? Allow microphone access for the site in your browser settings and reload.
- Running it from a file? Use a local server instead, browsers usually won't give the mic to a page opened as a file.

## Tech Stack

- **p5.js** - draws the galaxy, trails and stars
- **p5.sound (FFT)** - reads the mic and splits it into bass, mid and treble
- **JavaScript, HTML** - the page and the visuals' logic
- **GitHub Pages** - hosting

## Project Structure

```
Sound-Galaxy/
├── index.html    # the page, loads p5.js and p5.sound
├── script.js     # mic input, FFT and the galaxy visuals
├── images/       # favicons and the README preview
├── CNAME         # custom domain for GitHub Pages
└── LICENSE
```

## What I Learned

- How FFT splits sound into bass, mid and treble
- Mic permissions work differently on phones, which is why you tap to start
- Making the mic level adjust itself so it doesn't look dead or maxed out

## AI Usage

I used AI to help debug and clean up parts of the code. The idea, design and the way it looks and feels are mine.

## License

This project is licensed under the [MIT License](LICENSE). You're free to use, modify, and share it, as long as the original copyright notice is kept.
