# ENCY Geometry Inspector - User guide

This guide describes version 0.3.0.

## Selection

Select supported 3D model geometry in the viewport. A single supported edge can show Length; a circular edge or arc and a supported cylindrical face can show R and diameter. A torus, sphere or supported corner fillet face shows R; `≈` marks an estimate. When a measured radius is unavailable and the face links to exactly one CAD fillet operation, the panel shows that operation's **Construction radius**. A single vertex asks for a second object. Exactly two supported objects can show a pair measurement. Three or more objects show the complete selection count without an aggregate measurement.

Click an empty area to clear the selection. Reselect objects after editing their geometry.

## Measurement rules

| Selection | Supported result |
|---|---|
| Two model vertices | Point-to-point distance. |
| Vertex and plane | Distance to the supporting plane. |
| Vertex and straight edge | Distance to the finite segment. |
| Two straight edges | Supporting-line distance or the acute contact/intersection angle, according to orientation. An intersection outside the finite edges can still give an angle. |
| Straight edge and plane | Supporting-line distance or acute angle, according to orientation. |
| Parallel planes | Distance between the supporting planes. |
| Parallel cylindrical axes | Distance between the infinite axes. |
| Intersecting cylindrical axes | Acute angle. |
| Crossing cylindrical axes (neither parallel nor intersecting) | Minimum angle between the axes as the main value, with the shortest offset between them: `Min Angle · offset 0.250 mm`. |
| Cylindrical axis and plane | Distance when parallel, or angle for a supported nonparallel relationship. |
| Cylindrical axis and straight edge | Distance or acute angle between their infinite supporting lines. |
| Vertex and cylindrical face | Shortest distance to the infinite cylinder axis, not the surface wall. Radius and face trim height do not change this axis measurement. |

Only geometry actually exposed in a supported form by ENCY is measured. A face must provide suitable cylindrical geometry for cylinder-axis measurements; a fillet radius alone does not establish a cylinder axis.

Results use millimetres and degrees. Displayed decimal places are formatting, not a guarantee of original CAD accuracy. See [Compatibility](COMPATIBILITY.md) for exclusions.

## Panel and Vertex Hunter

Use the panel arrow to fold or unfold it. Use the **ENCY Geometry Inspector** utility to show or hide the panel.

Vertex Hunter is part of the same extension. Its button enables or disables vertex targeting; the settings menu adjusts the crosshair radius from 4 to 8 logical units. These screen units account for display scaling and do not change ENCY's own selection radius. Vertex Hunter handles parts with up to 20,000 vertices; on larger parts it stays off. Separate VertexProbe installation is unnecessary.

Short or narrow windows may trim secondary text; use the full tooltip. Restart ENCY after updating. Report problems through [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-Geometry-Inspector/issues) or the [ENCY contact form](https://encycam.com/contacts/).
