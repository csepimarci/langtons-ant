# Langton's Ant: infinite grid

An ant sits in the middle of an endless black grid and follows two rules:

| Square it's on | Turn  | Then                      |
|----------------|-------|---------------------------|
| dark           | right | light it up (light blue)  |
| lit            | left  | switch it off (dark again)|

…then it steps forward one square. Repeat, as fast as the browser allows.

For roughly the first 10,000 steps the ant makes what looks like chaos. Then it
suddenly settles into a repeating 104-step pattern and builds a diagonal
"highway" that goes on forever.

**▶ Live demo: [csepimarci.github.io/langtons-ant](https://csepimarci.github.io/langtons-ant/)**

## Run it

- **Online:** open the [live demo](https://csepimarci.github.io/langtons-ant/), hosted on GitHub Pages from `main`.
- **Locally:** it's a single file with no dependencies: download `index.html` and open it in a browser.

## Controls

| Input            | Action                                  |
|------------------|-----------------------------------------|
| scroll / `+` `-` | zoom                                    |
| drag             | pan                                     |
| `space`          | pause / play                            |
| `S`              | single step (pauses)                    |
| `R`              | reset                                   |
| `F`              | fit the whole pattern on screen         |
| `A`              | follow the ant                          |
| `H`              | hide the panel                          |

The speed slider goes from 1 step per frame up to **MAX**, which runs as many
steps as fit in each frame (tens of millions per second on a typical machine).

## How it works

- The grid is infinite: it's stored as sparse 64×64 chunks of bits, created
  only where the ant has been. That keeps memory small while the highway grows.
- The simulation loop keeps all its state in local variables and only touches
  the chunk map when the ant crosses a chunk boundary.
- Rendering writes straight into one `ImageData` buffer. When you zoom far out,
  each chunk is drawn as a single dot, so the frame rate stays smooth even with
  billions of steps behind the ant.
- Once the highway forms, the pattern behind the ant repeats. Chunks the ant
  has left far behind are de-duplicated, so identical chunks share one copy
  (copy-on-write if the ant ever comes back).
- A safety cap stops the run before the tab uses too much memory. That's
  billions of steps, long after the highway has formed.

## Tech

One HTML file with plain JavaScript and the Canvas 2D API. No libraries, no build step.
