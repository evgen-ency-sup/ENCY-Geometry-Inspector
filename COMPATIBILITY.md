# ENCY Geometry Inspector - Compatibility and limitations

## Host and runtime

- Windows x64, .NET 10 desktop runtime and ENCY 3.4.1 or later.
- Built with EncySoftware.CAMAPI.Sdk.Net 3.0.23. This version reads torus and sphere faces through the face API of that SDK, which older ENCY builds do not provide. For ENCY builds older than 3.4.1, keep version 0.2.1.
- Installation and updates require a complete ENCY restart.

## Geometry and display

This release measures supported 3D model geometry. Circular model edges and arcs show radius and diameter. Torus, sphere and supported corner fillet faces show a radius; `≈` marks an estimate, and the value stays blank when the geometry does not support a reliable result. A face linked to exactly one CAD fillet operation can show that operation's **Construction radius**. Drawn sketch points, general curved-edge pair measurements, DXF entities, surface area, aggregate lengths and freeform surfaces are excluded.

Cylindrical holes of imported models can reach ENCY as spline faces that ENCY recognizes as cylinders on demand. The inspector asks ENCY to recognize such a face before reading it; the first such selection in a session can take about a second.

Single-edge length is the current API curve length. Display precision is not a universal CAD-accuracy guarantee. Straight-edge and cylinder-axis measurements can use infinite supporting lines. Nonparallel cylinder axes that do not intersect show the minimum angle and the shortest offset between the axes. Reselect after a geometry edit.

The compact panel retains the accepted layout and folding behavior. Short/narrow layouts can trim secondary text with full tooltips. Vertex Hunter reads parts with up to 20,000 vertices and 100,000 model objects; on larger models it stays off. Vertex Hunter visibility, display-scale and scene behavior are not certified for every possible model or configuration.

## Distribution and update identity

Install from `Caliper.dext` in this repository or through [ENCY Store](https://apps.encycam.com/extension/ency-geometry-inspector). The Store applies its normal integrity/licensing process and its listing may show a different version. The repository package retains SDK stamp license:461803 and is not evidence of general operation on other CAM licenses. Do not remove or bypass the stamp.

Package identity remains ENCY.Geometry.Inspector; role IDs remain Caliper.Global and Caliper.Utility.TogglePanel. Caliper.dll, module_path, unload mode and `%APPDATA%\ENCY SOFTWARE\Caliper` settings storage remain stable. These internal names are preserved for updates; the public product name is ENCY Geometry Inspector.

Version 0.3.0 (Release 05) was checked by hand in ENCY 3.4.1 on an imported STEP part: hole radii on the first click, crossing-hole angles and offsets, and Vertex Hunter on parts with 2,111 and 5,980 vertices. Actual installed-manager behavior on other machines remains a user check.
