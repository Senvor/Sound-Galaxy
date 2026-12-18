<div align="center">

# Sound Galaxy

**Your mic, turned into a little galaxy.**

Turns microphone input into a moving galaxy of particles in real time.

![Hackatime](https://hackatime.hackclub.com/api/v1/badge/U0B4TE3MN1G/Senvor/Sound-Galaxy)

**[Live Preview](https://soundgalaxy.senvor.dev/)**

<a href="https://soundgalaxy.senvor.dev/"><img src="images/preview.png" alt="Sound Galaxy running in the browser" width="800" /></a>

</div>

---

## What is it?
Sound Galaxy turns your mic into a little galaxy. Open it, allow the mic, and make some noise. Music, clapping, talking, whatever. The galaxy reacts to the sound in real time.

## Why I Built It
I wanted to make something you can actually play with instead of just look at. Music already feels like it has colors and movement, so I tried to show that on screen.

## How it works
It listens to your mic and splits the sound into 3 parts, each with its own color:
- Pink = bass. Low booming sounds
- Green = mid. Voices and most instruments
- Blue = treble. High sounds like hi-hats and whistles

When that part of the sound gets louder, its color gets bigger and moves more. Quiet = calm galaxy, loud = chaos.

## Features
- Mic auto adjust, so it works whether you're quiet or loud
- Trails + stars that follow the movement
- A HUD that shows what's going on
- Press H for help
- Tap to start on phones

## Getting Started
Open the live link and allow the mic.
Or locally:
```
git clone https://github.com/Senvor/Sound-Galaxy.git
cd Sound-Galaxy
python -m http.server 8000
```
Then open http://localhost:8000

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
