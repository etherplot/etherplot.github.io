# Plot: online figure maker for Ether

**Use it here: https://etherplot.github.io**

Plot makes publication-quality, multi-panel scientific figures in the web browser.
It works with ETHER output or any column-based data file (`.dat`, `.txt`, `.csv`, …).

Nothing is uploaded: your data files are read and plotted inside your own browser.

## Part of ETHER

Plot is one of the utility programs of **[ETHER](https://github.com/mukkelian/Ether)**,
where it lives in the folder `utility/Plot`.

**ETHER** (Efficient Tool for THermodynamics Exploration via Relaxations) is an open-source
Monte Carlo simulation package for studying temperature-dependent magnetic properties of
spin systems: phase transitions, critical behaviour and complex magnetic structures.

- **Spin models:** Ising and XYZ (Heisenberg-type) spins, with exchange couplings (including
  anisotropic components), single-ion anisotropy and a Zeeman field.
- **Lattices:** builds the spin lattice from a structure file (`structure.vasp`); exchange
  parameters, including DMI, can be read from [TB2J](https://github.com/mailhexu/TB2J).
- **Methods:** Metropolis Monte Carlo with over-relaxation and parallel tempering.
- **Utilities:** Adaptive Mesh (non-uniform temperature grids) and Plot.

ETHER is open source under GPL-2.0. Code, documentation and citation details are in the
[ETHER repository](https://github.com/mukkelian/Ether). If ETHER helps your work, please cite it.

## Features

- Up to 26 graphs per figure, labelled (a)–(z) automatically
- Several curves per graph, with error bars, line and point styles, and colours
- Axis labels in plain text or LaTeX, with bold and italic options
- Per-graph axis ranges, log scales, data offsets, legend position and reference lines
- Figure size in cm and fonts in pt, for true journal size
- Export as PNG, JPEG, PDF or SVG at any resolution
- Save and load sessions (all settings and data in one `.json` file)

## Offline version

For use without internet, download `Plot.html` from the
[Ether repository](https://github.com/mukkelian/Ether/tree/main/utility/Plot)
and open it in a web browser. The full user guide is the README in that folder.

## Files in this repository

| File | Purpose |
|---|---|
| `index.html` | The whole application (about 55 KB). The plotting, LaTeX and PDF libraries load from public CDNs. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |
