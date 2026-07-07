[Engineering_Containment-README.md](https://github.com/user-attachments/files/29729147/Engineering_Containment-README.md)
# Engineering Containment Tool — V1.43

A single-file, browser-based calculator for sizing cable containment systems — conduit, trunking, cable tray, and basket/ladder — with real-time fill-ratio compliance checking, EMI separation distances, and mechanical/bend-radius data.

No install, no build step, no server. Open `index.html` in any modern browser and it runs entirely client-side.

---

## What it does

**1. Containment Sizing & Fill Calculation**
- Select system type: Conduit (closed), Trunking (lidded), Cable Tray (open), or Basket/Ladder (open)
- For conduit: choose material/standard bore (PVC, GI Medium, GI Light)
- Define cable category (Data/Cat6, Fiber Optic, Power), containment width/height, spare capacity %, planned cable runs, and cable outer diameter
- Live output: usable internal dimension, fill ratio %, standards-based max fill, physical maximum cable count, and maximum cable tension
- Pass/fail compliance indicator updates as values are entered

**2. Visual Cross-Section**
- Canvas-rendered cross-section of the containment profile showing cable packing at the entered fill level, redrawn on every input change and on window resize

**3. Technical Data Panel**
- Internal area, max cable tension, and minimum operational bend radius, calculated live
- Reference summary table of minimum bend-radius multiples (× cable O.D.) for Fiber Optic, Cat6A/BTP, and Power (single, unarmoured, armoured) cables — install vs. operational values

**4. EMI Separation Panel (EN 50174-2)**
- Select data cable category (Cat 5/5e, Cat 6/6a, Cat 7/7a) and containment type (Conduit, Trunking, Tray/Basket)
- Enter number of adjacent power circuits
- Outputs minimum recommended separation distance per EN 50174-2 guidance

---

## Tech notes

- Pure HTML/CSS/vanilla JavaScript — no frameworks, no dependencies, no external network calls
- All colours are hardcoded hex values; fonts are system fonts (no external font loading required)
- Fully responsive layout with resize-aware canvas redraw
- Accessibility: ARIA labels/roles on key inputs and live regions for results

## Usage

1. Download `index.html`
2. Open it directly in Chrome, Edge, or Firefox
3. Adjust the containment setup fields on the left — results and the cross-section diagram update instantly
4. Use the EMI panel at the bottom to check power/data separation distances independently

## Disclaimer

This tool provides indicative engineering calculations based on common industry standards (fill ratios, bend radii, EN 50174-2 separation guidance). It is intended as a design-assist reference, not a substitute for project-specific engineering sign-off or the applicable local code/standard in force for a given jurisdiction.
