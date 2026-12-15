# Particle Life 3D

An interactive 3D particle-life simulation that runs entirely in the browser. Thousands of particles of several species attract or repel each other according to a small rule matrix, and from those simple rules, swimmers, rotating disks, cells, chains and crystal-like clumps emerge.

It is a single self-contained `index.html` file: no build step, no dependencies, no server.

![Particle Life 3D snapshot](docs/snapshot.png)

## Quick start

1. Clone or download the repository.
2. Open `index.html` in any modern browser (desktop or mobile).

Or serve it locally if you prefer:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

If the project is hosted with GitHub Pages, it works there as is.

## How it works

- **Species and rules.** There are 2 to 7 species. A `K × K` matrix says how strongly each species (row) is pulled toward or pushed away from each other species (column). Values are `-1, -0.5, 0, 0.5, 1`: blue means attraction, red means repulsion.
- **Force profile.** Every pair of particles within the reach radius interacts. At very short range (inside the *core size*) particles always repel so they don't overlap. Beyond that, the force follows a triangular curve scaled by the matrix entry, peaking mid-range.
- **Wrap-around cube.** Space is a periodic cube, so a particle leaving one face re-enters from the opposite one. Distances use the minimum-image convention.
- **Fast neighbour search.** A uniform grid (cell list) means each particle only checks nearby cells instead of all other particles.
- **Dynamics.** Velocity is damped by friction each step, updated by the net force, and optionally pulled toward the centre by a gravity term. Occasional random "bursts" and a vibration term keep the system lively.
- **Rendering.** Plain 2D canvas with a software 3D projection. Particles are depth-sorted, nearer ones are brighter and larger, and optional fading trails show recent motion.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Rotate | Drag | Drag |
| Zoom | Scroll wheel | Pinch |
| Exit full screen | `Esc` | Exit full screen button |

### Buttons

- **Auto-rotate**: toggle the slow automatic camera spin.
- **Pause / Resume**, **Restart**: control the simulation or re-seed it with the current rules.
- **Full screen**: hide the panels and show only the simulation.
- **New rules**: generate a random rule matrix.
- **Mutate**: randomly nudge a few matrix entries.
- **Presets**: Spinning disk, Swimmers, Core & shell cell, Two bodies colliding, Breathing blob, Comets & rings (2D rules), Cyclic chase, Chains, Clumps, Symmetric (crystals).
- **Start layout**: random cube, ball, shell, two clusters, layers, spinning disk, or ring.
- **Rule matrix**: click any cell to cycle its value.

### Sliders

Particles, Species, Reach, Force, Friction kept, Core size, Particle size, Trail length, Central gravity, Burst speed, Vibration, Speed limit, Time speed ×.

## Sharing rules with a rule code

The current rule matrix is shown as a short code in the text box, in the form `K:v1,v2,...` where `K` is the number of species and the values are the matrix entries doubled (so they are integers from `-2` to `2`). Copy it to save an interesting rule set, and paste it back and press **Load** to restore it.

Example (the default "Comets & rings" rules):

```
5:0,-2,1,2,-1,2,-2,1,1,2,2,-1,-1,2,1,1,-2,-1,-1,1,1,2,2,1,-2
```

## Tips

- Lower **Particles** if the simulation feels slow on a phone or older laptop; raise **Time speed ×** to fast-forward.
- Try **Mutate** repeatedly on a preset you like to explore nearby behaviours.
- Rules that look static at first can become interesting after a few seconds, so give them time, or try a different start layout.

## Project structure

```
.
├── index.html        # the whole app: HTML, CSS and JavaScript
├── docs/
│   └── snapshot.png  # screenshot used in this README
└── README.md
```

## Browser support

Any modern browser with HTML5 canvas and Pointer Events support (Chrome, Edge, Firefox, Safari, and their mobile versions). The page follows your system light or dark theme.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).

Copyright 2026 Nazım Dugan
