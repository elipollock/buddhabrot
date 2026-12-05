# Buddhabrot by hand

An interactive page for revealing the buddhabrot manually. Instead of rendering millions of random samples, you click (or hold and drag) on the complex plane to choose the sample points yourself. Each point that escapes the Mandelbrot set leaves its trajectory behind as faint dots, and the pattern slowly emerges.

## Running it

Open `index.html` in a browser. There are no dependencies and nothing to build.

## How it works

- **Sampling:** holding the mouse down samples points at a steady rate, scattered within the brush circle around the cursor. Points near the border of the Mandelbrot set give the longest, most interesting trajectories.
- **Layers:** there are three layers, each on its own tab, with its own colour, iteration range, dot size and brightness. A trajectory is drawn in a layer only if it escapes within that layer's iteration range. The visible layers are added together.
- **Global options:** show the Mandelbrot outline, mirror the plane, and sample into all layers at once.
- **Feedback:** each new trajectory flashes in its layer's colour; a grey ring means the sample was not drawn.
- **Saving:** "Save PNG" downloads the current picture.

Every sampled point is stored, so changing a layer's style or iteration range redraws the picture from the existing samples.
