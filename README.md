# Cloud Line

An endless cable-car ride at sunrise above a sea of clouds, made entirely in code. No images, no 3D models, no audio files: one 35 kB HTML file.

![Cloud Line](media/demo.gif)

**Live: https://heybono.github.io/cloud-line/**

| dawn | golden | dusk | night |
|---|---|---|---|
| ![dawn](media/dawn.png) | ![golden](media/golden.png) | ![dusk](media/dusk.png) | ![night](media/night.png) |

Full-quality clips: [`media/demo.mp4`](media/demo.mp4) (1920×1080) and [`media/demo_portrait.mp4`](media/demo_portrait.mp4) (1080×1920).

## Controls

- **Click**: turn the synthesized sound on or off (wind, cable hum, a soft pad, and the rumble of the sheaves at every pylon)
- **H**: hide or show the hint
- **1–4**: jump to dawn, golden hour, dusk or night

The day cycle runs on its own: dawn, golden hour, dusk, stars, then dawn again, about 90 seconds per loop.

## How it works

- **Raw WebGL2, no libraries.** The whole world is drawn by one full-screen fragment shader. A second pass does the post-processing. Nothing is downloaded.
- **Sphere tracing of signed distance fields** for the gondolas, the lattice pylons and the cable grips. Pylons and cabins are repeated along the line with domain repetition, so the line never ends.
- **Heightfield raymarching** for the mountains: ridged fractal noise with a valley carved along the cable line. Rice terraces come from quantizing the height into steps. Flooded paddies reflect the sky with a Fresnel term, and soft shadows are marched toward the sun.
- **A volumetric cloud sea.** A noise heightfield gives the cloud tops, and the shader marches through them with Beer–Lambert absorption, a light sample toward the sun for self-shadowing, and a forward-scattering "silver lining" on thin, backlit edges.
- **Analytic sky.** A horizon-to-zenith gradient plus sun glow lobes, the sun and moon discs, hashed twinkling stars and a faint Milky Way. Colours come from keyframes on the sun's elevation.
- **Screen-space god rays.** The scene pass writes a sun-visibility mask into the alpha channel. A radial blur toward the sun's screen position turns it into light shafts through the pylons and cabins.
- **Filmic post.** Mip-chain bloom, ACES tone mapping, a light colour grade, vignette and animated film grain.
- **Adaptive resolution.** The scene renders into a half-float target whose size follows the measured frame time. The post pass always runs at full resolution. The value-noise lookup table is a 256×256 texture filled from a seeded PRNG at startup.

### Deterministic capture

`index.html?t=12.5&capture=1` renders exactly one frame for time `t` (in seconds) with the UI hidden. The page exposes `window.renderAt(t)`, so a headless browser can step through frames one by one. The videos above were made that way at 30 fps and encoded with ffmpeg.

## Run locally

Any static file server works:

```sh
python3 -m http.server 8000
# open http://localhost:8000/
```

Opening `index.html` directly from disk also works in most browsers.

## About

This scene was built with an AI coding agent (Claude). The agent wrote the code, rendered test frames, looked at them, and iterated on light, clouds and composition. A human chose the concept and reviewed the result.

## License

[MIT](LICENSE)
