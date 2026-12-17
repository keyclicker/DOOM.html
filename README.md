<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)"
            srcset="docs/images/logo-dark.svg">
    <img src="docs/images/logo.svg" alt="DOOM.html" width="361">
  </picture>
</p>

<p align="center">
  Doom in one 230 KB HTML file. Bring your own WAD.
</p>

<p align="center">
  <a href="#build">
    <img src="docs/images/badge-c.svg" alt="C"></a>
  <a href="#build">
    <img src="docs/images/badge-wasm.svg" alt="WebAssembly"></a>
  <a href="#play">
    <img src="docs/images/badge-single-file.svg" alt="Single file"></a>
</p>

<p align="center">
  <a href="https://files.keyclicker.dev/DOOM.html">Play online</a> ·
  <a href="#build">Build</a> ·
  <a href="#display">Display</a> ·
  <a href="#credits-and-license">Credits</a>
</p>

DOOM.html compiles id Software's Linux Doom source to WebAssembly.
The launcher, software renderer, music synthesizer and CRT filters
travel together in a single file.

Save the page, open it offline and pick your game data. Your WAD stays
on your machine. The browser keeps separate saves for each game.

![The DOOM.html launcher waiting for a WAD](docs/images/preview.png)

<p align="center">
  <em>Choose a WAD from your device to start the game.</em>
</p>

## Play

Open [DOOM.html](https://files.keyclicker.dev/DOOM.html) in a browser
and drop a WAD onto the launcher. Click the game to capture the mouse
and enter fullscreen. The port has been tested with shareware Doom 1.9,
The Ultimate Doom and Doom II 1.9.

For offline play, save the engine file and double-click it. You can
launch it directly from a USB drive.

## Build

Install GNU Make 4.3 or newer, Emscripten, Python 3, `cpp`, Terser and
Zopfli.

```sh
git clone https://github.com/keyclicker/DOOM.html.git
cd DOOM.html
make
```

Open `build/doom-engine.html`. This build contains the engine and the
WAD picker. Game data is separate.

See [building and testing](docs/building.md) for the development
build, packaging options, compression and browser tests. Only share
the engine-only file. Keep builds containing your own WADs private.

## Display

The game starts with the original software renderer, a 320 × 200 image
at 4:3 and a 35 Hz simulation. Open **Extra Options** in the main menu
to try another preset.

| Preset | What changes |
| --- | --- |
| Default | Original rendering and controls |
| Emulation | Adds the Clean CRT filter |
| Modern | WebGL, native resolution, widescreen, free look and WASD |

See the [browser port notes][web] for controls, shaders, audio and
performance details.

## Credits and license

The engine uses [GPL-2.0][license]. See [id Software's release notes][id]
and the credits for [libraries][lib] and [shaders][shaders]. Game data
remains subject to its own license and is not included.

[web]: web/README.md
[license]: LICENSE.TXT
[id]: docs/README.TXT
[lib]: lib/README.md
[shaders]: shaders/README.md
