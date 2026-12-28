# Yash Kapadi: DevOps portfolio

One app's journey, told in two animated 3D worlds. The button at the top switches between them:

- **Plain words:** a small smiling app travels round a turntable with a giant phone. It is built from blocks, boxed, checked, given a home and used by people.
- **Tech words:** the same journey as a DevOps pipeline, with a Docker build, Jenkins gates, cloud server racks and a monitoring wall.

## Run it

Serve the folder with any static server, for example `python3 -m http.server`, and open the address it prints. There is no build step.

## 2D and 3D

The first screen starts as an animated SVG diagram. The Three.js view replaces it only after it has drawn a frame, and the diagram comes back if WebGL is missing, blocked or lost. Add `?view=2d` to the address to see the diagram on any device.

## Files

- `index.html`: the whole site. Work history and tools are the `jobs` and `yard` lists; each line holds the plain and the technical wording.
- `cv.html` and `Yash-Kapadi-CV.pdf`: the CV. After editing `cv.html`, print it to PDF again.
- `three.min.js`: Three.js r128 (MIT licence), served from this site.

## Deploy

Vercel deploys every push to `main`. The framework preset is "Other" with no build command.
