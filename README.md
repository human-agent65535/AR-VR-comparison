# AR / VR Comparison

[![Open the comparison](https://img.shields.io/badge/open%20it-in%20your%20browser-3ddc97)](https://human-agent65535.github.io/AR-VR-comparison/?mode=split)
[![Try it on a Quest](https://img.shields.io/badge/WebXR-try%20it%20on%20a%20Quest-5ab8ff)](https://human-agent65535.github.io/AR-VR-comparison/headset.html)

[![The same room seen by one eye, through Quest 3, VR Glasses and XREAL AURA](docs/images/ar-vr.svg)](https://human-agent65535.github.io/AR-VR-comparison/?mode=split)

**How much of the room do you still see with a headset on?** Spec sheets answer with
one number in degrees. This shows it: the same 3D apartment through **Quest 3**, **VR
Glasses** and **XREAL AURA**, side by side, with the frame, the tint and the edges where
the picture stops.

**[Open it in your browser →](https://human-agent65535.github.io/AR-VR-comparison/?mode=split)**
Nothing to install. It works on a phone, in English and Chinese.

## What you can try

- **Swap headsets** and watch the visible area grow and shrink around the same scene.
- **Change what you are looking at:** a cinema screen, a globe, a desk full of windows, or
  a test grid.
- **Change the light:** day, dusk or night over the city.
- **See it with your eyes:** add short-sightedness or astigmatism, with and without lens
  inserts.
- **Look around** by dragging, or by moving your phone.
- **Step inside** on a Quest with WebXR, using controllers or your hands.

## How far to trust it

This is a teaching tool, not a measurement. Field-of-view figures come from the makers
where they publish them, and every guess is labelled as one. The AURA's width and height,
for example, are worked out from its single published number. Comfort, fit and lens
distortion cannot be judged from a simulation.

Every value and its source is in [`src/device-data.js`](src/device-data.js), and
[how the simulator models the view](docs/how-it-models-the-view.md) explains the rest.

## Run it yourself

You need Node.js 22 or later.

```sh
npm ci
npm run build
python3 -m http.server 8080 --bind 127.0.0.1 --directory dist
```

Then open `http://127.0.0.1:8080/`. A phone or headset needs HTTPS for motion and WebXR.
Tests, the project layout and publishing are in
[docs/development.md](docs/development.md).

## Credits

- 3D rendering by [Three.js](https://threejs.org/) (MIT). Its license ships with every
  build as `THREE-LICENSE.txt`.
- Earth imagery from NASA Earth Observatory / Blue Marble, with coastlines from Natural
  Earth as a fallback. See [`public/EARTH-DATA-LICENSE.txt`](public/EARTH-DATA-LICENSE.txt).
  The globe is a local demonstration. It is not Google Earth and does not use Google's
  imagery or SDK.
- Headset models are illustrative reconstructions, not official CAD files. Links to
  hardware references keep the attribution of their publishers.
