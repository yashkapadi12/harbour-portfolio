# Yash Kapadi: DevOps portfolio

One app's journey, told in two animated 3D scenes. The button at the top switches between them:

- **Simple:** a developer at his desk makes an app, packs it in a box, has it checked, takes it by bike and hands it to a customer at the door.
- **Technical:** the same person codes at his desk, carries the code to a Docker build, walks it through the Jenkins gates, puts it on the cloud servers, where it opens as a live website, and sits down at the monitoring wall.

The scene stays on screen and the camera moves in on each step as you scroll. The positions are the `SHOTS` list in the script.

## Run it

Serve the folder with any static server, for example `python3 -m http.server`, and open the address it prints. There is no build step.

## Films

Each mode has one looping film, rendered in Blender for this site, with a still picture shown first. The still stays if the film can't load or the visitor asked for reduced motion.

## Files

- `index.html`: the whole site. Work history and tools are the `jobs` and `yard` lists; each line holds the plain and the technical wording.
- `cv.html` and `Yash-Kapadi-CV.pdf`: the CV. After editing `cv.html`, print it to PDF again.
- `img/`: the 3D pictures and the opening film, modelled and rendered for this site in Blender

## Deploy

Vercel deploys every push to `main`. The framework preset is "Other" with no build command.
