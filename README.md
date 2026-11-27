# Spinning ASCII Art

A collection of terminal animations that render ASCII and Braille art as
spinning 3D scenes. They use only the Python standard library and support
adjusting to the current terminal size.

![Preview of the colored ASCII art](./image-ascii.png)

## Scripts

- `spin_ascii_card.py` — spins a colored ASCII-art card using ray sampling.
- `spin_ascii_cloud.py` — renders colored ASCII art as a 3D point cloud.
- `spin_braille.py` — converts Braille text into a rotating relief scene.

## Requirements

- Python 3
- A terminal that supports ANSI colors
- Optional: true-color or 256-color terminal support

## Run

From the project directory:

```bash
python3 spin_ascii_card.py
python3 spin_ascii_cloud.py
python3 spin_braille.py
```

Each script defaults to the included art:

- `spin_ascii_card.py` and `spin_ascii_cloud.py` use `image-ascii.html`.
- `spin_braille.py` uses `message2.txt`.

### Custom art

Pass a custom art file as the first argument:

```bash
python3 spin_ascii_card.py path/to/art.html
python3 spin_ascii_cloud.py path/to/art.txt
python3 spin_braille.py path/to/art.txt
```

The ASCII scripts accept the included HTML format or plain text. Plain text
uses the character luminance ramp internally. The Braille script accepts UTF-8
text containing Unicode Braille characters.

Color mode can be selected explicitly:

```bash
python3 spin_ascii_card.py --256
python3 spin_ascii_card.py --truecolor
python3 spin_ascii_cloud.py --256
python3 spin_ascii_cloud.py --truecolor
```

For Braille art with dots on a light background, use `--invert`:

```bash
python3 spin_braille.py message2.txt --invert
```

Press `Ctrl+C` to stop an animation.
