# Oil Burner Nozzle Calculator

[Webpage https://thomas-engineering.github.io/oil-nozzle-calculator/](https://thomas-engineering.github.io/oil-nozzle-calculator/)

A single-file web page (HTML, CSS and JavaScript, no dependencies) for light heating oil (Heizöl EL) nozzles.
Enter two of the three values nominal size (gph), oil pressure (bar) and power (kW); the third is calculated.

The page is available in German (default) and English. Use the switch at the top right.

## Features

- Oil temperature 20–80 °C with stored density and viscosity (20 °C = no preheating, 60 °C = with preheating)
- Danfoss LE valve in the nozzle (pump pressure +1.6 bar, tolerance ±6 %)
- Only available standard sizes are offered (Fluidics table, Danfoss LE nozzles)
- Tolerance band, boiler output with and without condensing
- Warnings for low pump pressure (Weishaupt service, Buderus BE/BE-A)
- Touch friendly (plus/minus buttons, sticky result bar on phones), light and dark mode
- Formulas, constants and sources are shown at the end of the page

## Usage

Open `index.html` in a browser. Some browser extensions block `file://` pages; in that case serve the folder, for example:

```sh
python3 -m http.server 8000
```

and open `http://localhost:8000/index.html`.

## Claude artifact

`tools/make_artifact.py` prepares the page for publishing as a Claude artifact (host-supplied document skeleton, theme tokens for the viewer's light/dark choice):

```sh
python3 tools/make_artifact.py   # writes dist/oelduesen-rechner.html
```

Edit `index.html` and regenerate; do not edit the generated file.

## Notes

- All values are guide values, see the disclaimer on the page. The nozzle manufacturer's data sheet and measurements on the plant remain decisive.
- The code is meant to stay human readable and easy to edit: German texts are in the HTML, English texts and all messages are in the `STR` dictionary in the script. Code comments are written in English.
- This page was created with Claude Code.

## License

MIT, see [LICENSE](LICENSE).
