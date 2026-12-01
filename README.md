# F3 Movements

A quick reference for F3 movements: the exercises called in the gloom. Each one has an illustration, step-by-step instructions, form checks, ways to make it easier or harder, and a video link.

Built by a new guy (FNG) to learn the Exicon. Corrections are welcome. Open an issue or a pull request.

## Run it locally

It's a static site with no build step.

```bash
python3 -m http.server 4317
```

Then open http://localhost:4317.

## Project layout

- `index.html`: the page (markup, styles, and app logic)
- `movements.js`: the movement data (name, steps, form checks, scaling, video)
- `img/`: one illustration per movement

## Adding a movement

1. Add an illustration to `img/` (black line art on white works best).
2. Add an entry to `movements.js` with the same fields as the others.

Movement names follow the [F3 Exicon](https://f3nation.com/exicon). Find a workout at [f3nation.com](https://f3nation.com/).
