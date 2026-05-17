# Attribution

This package contains 3D models of Hamburg landmarks for FlightGear 2024.x,
derived from public-sector open data.

## Source data

**Dataset:** LoD3.0-HH — Hamburg 3D building model, Level of Detail 3
(textured, geometrically accurate facades and roofs).

**Publisher:** Freie und Hansestadt Hamburg, Landesbetrieb Geoinformation
und Vermessung (LGV).

**Portal:** https://geoportal-hamburg.de/

**License:** Datenlizenz Deutschland – Namensnennung – Version 2.0
(dl-de/by-2.0). Full license text:
https://www.govdata.de/dl-de/by-2-0

**Mandatory source citation** (per dl-de/by-2.0 §2):

> © Freie und Hansestadt Hamburg, Landesbetrieb Geoinformation und
> Vermessung (LGV), Datenlizenz Deutschland – Namensnennung – Version 2.0,
> https://www.govdata.de/dl-de/by-2-0

## Modifications applied to the source data

The CityGML LoD3 source has been converted and adapted for use in
FlightGear. The following modifications were made (required disclosure
per dl-de/by-2.0):

- **Format conversion**: CityGML 2.0 → AC3D (`.ac`), per-building.
- **Coordinate transform**: UTM-32N / DHHN2016 absolute georeferencing
  → FlightGear local model space, with a fixed elevation offset of
  +4.5 m calibrated against TerraSync's existing Michel placement to
  align the CityGML footpoint with FG's terrain MSL.
- **Axis remapping**: `(E, N, H) → (X = oy - N, Y = H - oz, Z = ox - E)`,
  so models render with the FG `OBJECT_SHARED` heading=0 convention
  matching real-world orientation.
- **Surface flags**: AC3D `SURF 0x20` (backface-culled) applied to all
  polygons; outer-CCW reference order preserved from CityGML.
- **Per-building slicing**: Individual buildings were extracted from
  their tile-level CityGML files by `gml:id`. No geometry simplification
  or remeshing was performed; vertex counts and texture references are
  identical to the source.
- **Textures**: JPEG facade textures are redistributed unchanged from
  the LoD3-HH delivery; only filenames are organised under
  per-building subdirectories (`Models/hamburg/textures/<gml-id>/`).

## Buildings included

| Landmark              | gml:id                  | LGV Area |
|-----------------------|-------------------------|----------|
| St. Michaelis         | DEHHALKAJ0000owm        | 1        |
| Rathaus               | DEHHALKAJ0000pBE        | 1        |
| Elbphilharmonie       | DEHHALKAJ0000pTk        | 1        |
| Hauptbahnhof          | DEHHALKAJ0000zKy        | 1        |
| Volksparkstadion      | DEHHALKAP0001CRy        | 4        |
| Tanzende Türme        | DEHHALKA10007wzP        | 4        |
| Heinrich-Hertz-Turm   | _20231106230107_11      | 4        |
| Deichtorcenter        | DEHHALKAJ00012ce        | 4        |
| Radisson Dammtor      | DEHHALKAJ0000y9u        | 4        |
| Planetarium           | DEHHALKAP0007b5X        | 4        |
| Mundsburg Tower 1     | DEHHALKAP0007cPo        | 4        |
| Mundsburg Tower 2     | DEHHALKAP0007b1E        | 4        |
| Mundsburg Tower 3     | DEHHALKAP0007cG6        | 4        |
| Überseering 35        | DEHHALKAP0007dYX        | 4        |

## Licensing of derivative work

The converted AC3D models, JPEG textures and `.stg` placement files in
this package are derivative works of the LGV LoD3-HH dataset and are
therefore distributed under the **same** dl-de/by-2.0 license as the
source data. See `LICENSE` for the full license text.

If you redistribute this package or use the models in your own scenery,
you must keep this `ATTRIBUTION.md` (or an equivalent citation in your
own credits file) so the mandatory LGV source citation reaches end
users.

## Acknowledgements

- The FlightGear community for the `OBJECT_SHARED` / TerraSync mechanism
  that makes drop-in scenery overrides possible.
- LGV Hamburg for publishing the LoD3 dataset under an open license —
  without that, this package would not exist.
