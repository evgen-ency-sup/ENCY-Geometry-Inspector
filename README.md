# ENCY Geometry Inspector

**Compact 3D measurements from your selection in ENCY.**

ENCY Geometry Inspector shows supported measurements in a compact viewport panel. Select model geometry to inspect lengths, distances, angles, radii and diameters. Vertex Hunter is included for easier model-vertex selection.

## Current version: 0.3.0 (Release 05)

Requires ENCY 3.4.1 or later. What is new since 0.2.1 is listed in the [Changelog](CHANGELOG.md) and the [Release notes](RELEASE_NOTES.md).

## Features

- Single-edge API curve length; radius and diameter of supported cylindrical faces, circular model edges and arcs. Cylindrical holes in imported models show their radius on the first click.
- Torus and sphere radii read directly from ENCY's face geometry, and radii of supported corner fillets, including rounded surfaces in imported models. `≈` marks an estimated radius; when the geometry does not support a reliable result, the value stays blank.
- **Construction radius:** when a measured radius is unavailable and the face links to exactly one CAD fillet operation, the inspector shows that operation's radius.
- Distances or angles for supported pairs of model vertices, straight edges, planes and cylindrical axes.
- **Crossing holes:** for two cylindrical axes that are neither parallel nor intersecting, the minimum angle between them and the shortest offset between the axes.
- Shortest distance from a model vertex to a cylindrical face's infinite axis, independent of selection order.
- Full selection counts; three or more objects show the count only.
- A compact, folding panel and integrated Vertex Hunter with an adjustable 4-8 logical-unit radius. Vertex Hunter handles parts with up to 20,000 vertices.

Distances involving straight edges or axes may use infinite supporting lines. Read the [User guide](USER_GUIDE.md) before interpreting a result as a physical gap.

## Install or update

1. Save your work and completely close ENCY.
2. Install `Caliper.dext` from this repository through ENCY's Extension Manager (**Install from file**), or install or update through [ENCY Store](https://apps.encycam.com/extension/ency-geometry-inspector). The Store listing is managed separately and may show a different version.
3. Restart ENCY and open a model.
4. Use the **ENCY Geometry Inspector** utility to show or hide the panel.

Vertex Hunter is already included. Disable an older standalone VertexProbe installation before using the integrated Hunter. For ENCY builds older than 3.4.1, keep version 0.2.1. See [Compatibility](COMPATIBILITY.md) for host, geometry and distribution limits.

The repository holds `Caliper.dext` and its payload `Caliper.dll` and `Caliper.settings.json`. The package carries the SDK stamp of the build machine's CAM license 461803; operation on other licenses has not been verified. Internal filenames do not change the displayed product name. `publication/` keeps the Store submission record of 0.1.0-preview.22.

## Support and feedback

Report extension problems or request improvements through [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-Geometry-Inspector/issues). You can also send ENCY product feedback through the official [ENCY contact form](https://encycam.com/contacts/). See [Support](SUPPORT.md) for reporting details.
