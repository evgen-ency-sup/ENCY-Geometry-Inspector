# ENCY Geometry Inspector - 0.3.0 (Release 05)

Requires ENCY 3.4.1 or later. Install `Caliper.dext` over the previous version through ENCY 3's Extension Manager, then restart ENCY. Vertex Hunter is included.

- **Crossing holes.** Two cylindrical axes that are neither parallel nor intersecting now show the minimum angle between them and the shortest offset, for example `90.0°` with `Min Angle · offset 0.250 mm`. Before, the panel showed the count only.
- **Hole radius on the first click.** Cylindrical holes in imported models show their radius on the first click; before, some of them needed a second selection.
- **Torus and sphere radii** are read directly from ENCY's face geometry. Exact results carry no `≈` mark.
- **Vertex Hunter on larger parts:** up to 20,000 vertices and 100,000 model objects (before, it switched off above 2,048 vertices). It also scans the model fewer times per click, which shortens the delay on large models.
- Corner fillets and **Construction radius** work as in 0.2.1.

Checked by hand in ENCY 3.4.1 on an imported STEP part with about 6,000 model objects: hole radii on the first click, crossing-hole angles and offsets, and Vertex Hunter on parts with 2,111 and 5,980 vertices. The package carries the build machine's license stamp; compatibility with other licenses has not been verified.

Feedback: [GitHub Issues](https://github.com/evgen-ency-sup/ENCY-Geometry-Inspector/issues) or the [ENCY contact form](https://encycam.com/contacts/).
