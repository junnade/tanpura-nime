# Tanpura

A tanpura you play with your hands, in the browser. Right hand strums (index finger = Sā strings, middle finger = Pa). Left hand pinches to change Key, Bloom, Synth and Mode: pinch a fingertip to the thumb, then move your hand up or down.

Four concentric point-cloud rings sit behind your silhouette, one per string, starting from the centre: Pa is the middle ring and each Sā steps one ring further out. Each strum makes its ring vibrate and flare in thermal colours, then cool back to grey.

Everything runs on your device. The camera feed is never uploaded.

## Files

- `index.html` is the whole site (no build step, no installs).

## Try it on your own computer first

Cameras only work on `https://` addresses or `localhost`, so double-clicking `index.html` may not work. From this folder run:

    python3 -m http.server 8000

then open http://localhost:8000 in Chrome or Edge.

## Put it online with GitHub Pages

1. Create a new repository on GitHub (public is simplest).
2. Upload `index.html` (and this README) to the top level of the repository.
3. In the repository, go to **Settings → Pages**.
4. Under "Build and deployment", set **Source** to **Deploy from a branch**, pick the `main` branch and the `/ (root)` folder, then **Save**.
5. After a short wait, the Pages screen shows the address, usually `https://<your-username>.github.io/<repository-name>/`.

GitHub's own instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

To update the site later, replace `index.html` in the repository; it republishes automatically.

## Notes

- Works best in current Chrome or Edge on a laptop or desktop with a webcam.
- Libraries load from public CDNs at fixed versions: MediaPipe Hands 0.4.1675469240, MediaPipe Selfie Segmentation 0.1.1675465747, MediaPipe Camera Utils 0.3.1675466862, Tone.js 14.8.49.
- If the person-cutout can't load, the rings still work; the camera image just shows faintly instead of as a silhouette.
- Your room shows dimmed behind the rings. Adjust `brightness(.5)` on `#video` in the CSS to taste.
