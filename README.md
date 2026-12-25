# Parking digital twin: Rani Kamlapati station, Bhopal

An interactive 3D model of a real station car park, traced from one satellite image.
Everything is in a single file, `index.html`, which opens in any modern browser (it needs internet access to load Three.js).

## What it shows

- 76 parking spaces in 8 rows, laid out like the source image
- 16 premium spaces (gold, the row nearest the railway station) and 60 normal spaces (blue), with a legend
- Price on click or tap: ₹60 / hour premium, ₹30 / hour normal
- A 3D car in every occupied space; no car means the space is empty
- **On photo** view: the traced spaces drawn over the source image, to check the layout
- **As in photo** and **Busy sample** occupancy, plus a button to mark any space occupied or empty

Prices and the busy pattern are sample data. Nothing is live.

## How it works

1. **Trace.** Each painted centre line is stored as start and end pixel coordinates plus a bay count (`ROWS` in `index.html`).
2. **Generate.** `buildSpaces()` splits each line into bays and works out every bay's centre, angle and size.
3. **Scale.** Pixels are converted to metres with one constant, `M_PER_PX`.
4. **Render.** Three.js draws the spaces, cars and surroundings. The photo uses the same coordinates, so both line up.
5. **Interact.** A raycast finds the clicked space and shows its ID, type, price and status.

## Assumptions

- Scale is estimated by taking the painted bay pitch as 2.5 m. It has not been surveyed.
- Row G has no visible paint, so its bays are inferred from the parked cars.
- Some faded bay lines were completed using the spacing of the clear ones.
- Cars parked outside the marked rows are not modelled. Building heights are approximate.

## Files

- `index.html`: the digital twin (code, data and embedded image)
- `source-image.jpg`: the source image

## Credits

Source image: Google Earth, © 2026 Airbus. 3D library: [Three.js](https://threejs.org) (MIT). Built with help from Claude (AI).
