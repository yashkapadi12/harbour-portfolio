# Yash Kapadi: DevOps portfolio

One app's journey, told in two animated 3D worlds. The button at the top switches between them:

- **Simple:** a developer at his desk makes an app, packs it in a box, has it checked, takes it by bike and hands it to a customer at the door.
- **Technical:** the same person codes at his desk, carries the code to a Docker build, walks it through the Jenkins gates, puts it on the cloud servers, where it opens as a live website, and sits down at the monitoring wall.

The sky and the 3D light follow one working day: sunrise while the code is written, daylight while it is packed and tested, sunset for the ride and dusk for the delivery. The hours are the `H` (light theme) and `N` (dark theme) lists in the `SKY` script, and the matching lamps are in `DAY`.

## Run it

Serve the folder with any static server, for example `python3 -m http.server`, and open the address it prints. There is no build step.

## 2D and 3D

The first screen starts as an animated SVG diagram. The Three.js view replaces it only after it has drawn a frame, and the diagram comes back if WebGL is missing, blocked or lost. Add `?view=2d` to the address to see the diagram on any device.

## Files

- `index.html`: the whole site. Work history and tools are the `jobs` and `yard` lists; each line holds the plain and the technical wording.
- `cv.html` and `Yash-Kapadi-CV.pdf`: the CV. After editing `cv.html`, print it to PDF again.
- `img/`: the 3D pictures and the opening film, modelled and rendered for this site in Blender
- `shop.jpg` and `shop-m.jpg`: the demo shop shown on the cloud in the Technical view. The shop and its products are made up. If the files are missing, a drawn page is shown instead.
- `three.min.js`: Three.js r128 (MIT licence), served from this site.

## Deploy

Vercel deploys every push to `main`. The framework preset is "Other" with no build command.
