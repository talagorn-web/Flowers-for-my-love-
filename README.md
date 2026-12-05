# Flowers for Maria 🌸

A voxel lily bouquet rendered in real time with Python and OpenGL, with a dedication text overlay.
Made with love by **kir2x (محمد لاجورني)**.

## Install

```
py -m pip install pygame-ce PyOpenGL numpy
```

## Run

```
py kir2x.py
```

## Controls

|Key / Input  |Action                               |
|-------------|-------------------------------------|
|Mouse drag   |Rotate                               |
|Scroll       |Zoom                                 |
|Space        |Pause spin                           |
|R            |New random bouquet                   |
|1 / 2 / 3 / 4|Style: stargazer / white / pink / mix|
|S            |Save PNG                             |
|Esc          |Quit                                 |

## Customize

Edit the top of `kir2x.py`:

- `TITLE_TEXT`, `SUBTITLE_TEXT`: the dedication text
- `SCALE`: voxel detail (1 = fast/chunky, 2 = detailed, 3 = very fine)

## License

All rights reserved. See <LICENSE>.