# Carnot Cycle Interactive Simulator

A self-contained local web page for teaching the Carnot cycle using an ideal-gas model.

## What is included

- `index.html` — the complete simulator in one file: HTML + CSS + JavaScript.
- No external dependencies.
- Works offline once downloaded.

## Fastest way to run

1. Download and unzip the package.
2. Open the folder.
3. Double-click `index.html`.

This works because the simulator does not need any backend server.

## Recommended local hosting method

If you want to host it locally like a real webpage:

```bash
cd carnot-cycle-local-simulator
python -m http.server 8000
```

Then open this in your browser:

```text
http://localhost:8000/index.html
```

## VS Code method

1. Open the folder in VS Code.
2. Install the “Live Server” extension.
3. Right-click `index.html`.
4. Click “Open with Live Server”.

## How to edit

Open `index.html` in any code editor. The file is divided into:

- `<style>` section: visual design.
- `<body>` section: page structure.
- `<script>` section: simulator calculations and animation.

Important formulas used:

- Ideal gas: `PV = nRT`
- Isothermal heat: `Q = nRT ln(Vfinal/Vinitial)`
- Adiabatic relation: `TV^(gamma - 1) = constant`
- Carnot efficiency: `eta = 1 - TC/TH`

## Suggested classroom use

- Ask students what happens to efficiency when `TC` decreases.
- Ask students what happens to work output when the expansion ratio increases.
- Pause the animation at each stage and discuss heat/work transfer.
- Compare the P-V loop and T-S rectangle.
