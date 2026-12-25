# One-motor beetle

<img src="images/walking.gif" width="720" alt="An orange and cream beetle with yellow legs and big jaws walks across a green floor">

A beetle that walks on four legs with one small motor. Two cranks drive all four legs, and there is no program and no computer in it. Flip the switch and off it goes, straight ahead.

**The first version has been printed. This one hasn't.** The first print had loose hip pins, a cover that was hard to open and tight eyes, so those parts were redrawn. The animation shows the designed motion. Have someone qualified check the design and wiring before you rely on it.

**[Build it](BUILD.md)**: 14 steps with pictures, about 80 g of filament, four small solder joints and no screws.

## What you need

- [N20 dual shaft worm gear motor](https://us.store.bambulab.com/products/n20-dual-shaft-worm-gear-motor), Bambu Lab LA009
- [Power switch](https://us.store.bambulab.com/products/power-switch-module-with-2pin-xh2-54-connector-1pcs), Bambu Lab XA007
- [AAA battery contacts](https://us.store.bambulab.com/products/aaa-battery-spring-contact-plate-with-ph2-0-connector), Bambu Lab IA008
- 2 AAA batteries
- Heat-shrink tube, solder and electrical tape

## Print

| File | What's in it |
|---|---|
| [all-parts-dots.3mf](print/all-parts-dots.3mf) | Everything. Start here. |
| [1-small-parts-dots.3mf](print/1-small-parts-dots.3mf) | Only the new axles, clips and eyes, if you printed the first version |
| [2-body-dots.3mf](print/2-body-dots.3mf) | Only the new body, for the same reason |

The knees print already joined. Leave the parts lying as they are, and turn supports off. The dots show which leg goes where.

## Where it walks

On flat, hard, slightly grippy floors. The feet lift only about 3 mm, so carpet stops it.

## The design files

`design/` holds the source of every part as plain text: the sizes, shapes and how they fit together. The parts were designed with Claude in its 3D Builds tool, and the text is written for that tool. To print, you only need the files in `print/`.

## License

[MIT](LICENSE). Build it, change it, share it.
