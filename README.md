# Projector Lens Hood Studio

A browser-based parametric design tool for custom 3D-printable projector lens hoods.

## Features

- Single visor opposite the mounting clamp, or two opposed side visors
- Adjustable lens diameter, collar, visor, clamp and hardware parameters
- Interactive 3D STL preview and a schematic 2D drawing
- Mesh information including triangle count, open and duplicate edges, volume and dimensions
- Downloadable STL for inspection in a slicer
- Responsive desktop and phone layouts

## Use

Open the published GitHub Pages website, choose a visor configuration, adjust the parameters, inspect the 3D and 2D views, and download the STL. The browser loads Pyodide, NumPy and Three.js from external CDNs, so an internet connection is needed for initialization.

**Before printing and installation:** Check the exported STL in a slicer, verify dimensions and printability, and evaluate material, attachment, clearances, and safety for your application. See [Disclaimer and safety notice](DISCLAIMER.md).

## Licensing

The original Lens Hood Studio application code is offered under the [MIT License](LICENSE), **provided that the repository owner has the necessary rights to license all original code**. Third-party dependencies retain their own licenses; see [Third-party software acknowledgements](THIRD_PARTY_NOTICES.md).

## Safety

This is a design aid, not a certified structural or rigging tool. Equipment installed or suspended above audiences may be subject to specific safety standards, rigging requirements and local regulations. Users are responsible for ensuring secure mounting, suitable secondary retention where required, and compliance with applicable requirements. Read the [full disclaimer](DISCLAIMER.md) before using generated parts.
