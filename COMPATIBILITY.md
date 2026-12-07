# ENCY Geometry Inspector - Compatibility and limitations

## Host and runtime

- Windows x64, .NET 10 desktop runtime and a compatible ENCY installation.
- Built with EncySoftware.CAMAPI.Sdk.Net 3.0.19. The Store determines installation eligibility; the current Store mapping for this SDK requires ENCY 3.2.3 or later.
- Installation and updates require a complete ENCY restart.

## Geometry and display

This release measures supported 3D model geometry. Circular model edges and arcs show radius and diameter. Supported toroidal and corner fillet faces show a radius; `≈` marks an estimate, and the value stays blank when the geometry does not support a reliable result. A face linked to exactly one CAD fillet operation can show that operation's **Construction radius**. Drawn sketch points, general curved-edge pair measurements, DXF entities, surface area, aggregate lengths and freeform surfaces are excluded.

Single-edge length is the current API curve length. Display precision is not a universal CAD-accuracy guarantee. Straight-edge and cylinder-axis measurements can use infinite supporting lines, and nonparallel disjoint cylinder axes show the count only. Reselect after a geometry edit.

The compact panel retains the accepted layout and folding behavior. Short/narrow layouts can trim secondary text with full tooltips. Vertex Hunter visibility, display-scale and scene behavior are not certified for every possible model or configuration.

## Distribution and update identity

Install through [ENCY Store](https://apps.encycam.com/extension/ency-geometry-inspector) or from `Caliper.dext` in this repository. The Store applies its normal integrity/licensing process and its listing may show a different version. The repository package retains SDK stamp license:461803 and is not evidence of general operation on other CAM licenses. Do not remove or bypass the stamp.

Package identity remains ENCY.Geometry.Inspector; role IDs remain Caliper.Global and Caliper.Utility.TogglePanel. Caliper.dll, module_path, unload mode and `%APPDATA%\ENCY SOFTWARE\Caliper` settings storage remain stable. These internal names are preserved for updates; the public product name is ENCY Geometry Inspector.

Version 0.2.1 (Release 04) was accepted in ENCY 3 Prime on the reference project (`R1.400 mm` on the reference face). The DLL from this package passed the readout checks offline. Actual installed-manager behavior on other machines remains a user check.
