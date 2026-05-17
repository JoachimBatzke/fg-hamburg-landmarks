# Hamburg LoD3 Landmarks for FlightGear 2024.x

Textured, geometrically accurate 3D models of 14 Hamburg landmarks for
FlightGear 2024.x, derived from the City of Hamburg's open LoD3
building dataset.

![status: alpha](https://img.shields.io/badge/status-alpha-orange)
![FG version: 2024.1](https://img.shields.io/badge/FlightGear-2024.1-blue)
![license: dl--de/by--2.0](https://img.shields.io/badge/license-dl--de%2Fby--2.0-green)

## What's included

14 landmarks covering Hamburg's most recognisable buildings:

- **Innenstadt**: St. Michaelis, Rathaus, Elbphilharmonie, Hauptbahnhof
- **Stadion / west**: Volksparkstadion
- **HafenCity / east**: Deichtorcenter, Tanzende Türme
- **St. Pauli / north**: Heinrich-Hertz-Turm (Fernsehturm), Planetarium,
  Radisson Dammtor
- **Uhlenhorst / north-east**: Mundsburg Tower 1/2/3, Überseering 35

All models are placed at their real-world coordinates with correct
heading and elevation. Where the default TerraSync World Scenery 3.0
ships a generic stand-in, the LoD3 model can replace it (see
"TerraSync conflicts" below).

## Screenshots

St. Michaelis (Michel) close-up, with Elbphilharmonie in the background:

![Michel close-up, Elphi in background](screenshots/michel-closeup.png)

Rathaus, with Michel rising behind it:

![Rathaus, Michel in background](screenshots/rathaus-michel.png)

Rathaus from the opposite side — Elbphilharmonie and Michel both visible:

![Rathaus with Elphi and Michel in background](screenshots/rathaus-elphi-michel.png)

Hauptbahnhof from low altitude, Mundsburg towers on the horizon:

![Hauptbahnhof with Mundsburg towers in background](screenshots/hauptbahnhof.png)

All shots: FlightGear 2024.1.5, default TerraSync World Scenery 3.0 +
this package layered on top.

## Package layout

```
flightgear-hamburg-lod3/
├── Models/hamburg/
│   ├── <gml-id>(<alias>).ac        14 AC3D models
│   └── textures/<gml-id>/*.jpg     facade textures
├── Objects/
│   ├── e000n50/e009n53/3105763.stg 7 buildings (longitude 9..10°)
│   └── e010n50/e010n53/3122144.stg 7 buildings (longitude 10..11°)
├── README.md
├── LICENSE
└── ATTRIBUTION.md
```

## Installation

### Requirements

- FlightGear 2024.1 or newer (tested on 2024.1.5, Windows 11).
- Default TerraSync World Scenery 3.0 enabled (this package **adds to**
  TerraSync; it doesn't replace it).

### Drop-in install

1. Download or `git clone` this repository to a folder of your choice,
   e.g. `C:\Users\<you>\Documents\FlightGear\CustomScenery\Hamburg-LoD3\`.
   The folder should contain `Models/` and `Objects/` directly.
2. In the FlightGear launcher: **Add-ons → Additional scenery folders →
   Add**, select the `Hamburg-LoD3` folder.
3. **Important:** move the new entry **above** the TerraSync entry in
   the list. FlightGear searches scenery paths in order, first match
   wins.
4. Start FG. Recommended starting position: **EDDH (Hamburg Airport)**
   or **EDHI (Finkenwerder)**.

After loading, fly towards the Elbe — the Elbphilharmonie, Michel and
Rathaus should be visible from 5–10 km out.

### TerraSync conflicts

A few LoD3 buildings overlap with custom models that the default
TerraSync ships:

| Landmark            | TerraSync object that overlaps |
|---------------------|--------------------------------|
| St. Michaelis       | `StMichaelis.xml`              |
| Elbphilharmonie     | `Elbphilharmonie.ac`           |
| Volksparkstadion    | `AOLArena.ac`                  |
| Heinrich-Hertz-Turm | `HeinrichHertzTurm.ac`         |

Without cleanup you will see **both** the LoD3 model and the TerraSync
stand-in, slightly offset and Z-fighting. Two options:

- **Live with it** — they're not destructive, just visually busy at
  close range. Fine for most users.
- **Suppress the TerraSync version** — open the relevant TerraSync
  tile `.stg` (under
  `<TerraSync>\Objects\e000n50\e009n53\3105763.stg` and the equivalent
  for `e010n50\e010n53\3122144.stg`) and comment out the matching
  `OBJECT_*` line with `#`. Note that TerraSync may re-sync and undo
  this on the next FG start; a more durable fix is available in the
  upstream dev repo (see "How this was built" below).

## Recommended view positions

| Landmark        | lat       | lon       | alt (ft AGL) | heading |
|-----------------|-----------|-----------|--------------|---------|
| Elbphilharmonie | 53.5413   | 9.9842    | 200          | 270°    |
| St. Michaelis   | 53.5484   | 9.9786    | 300          | 0°      |
| Rathaus         | 53.5504   | 9.9923    | 250          | 180°    |
| Hauptbahnhof    | 53.5530   | 10.0067   | 250          | 270°    |
| Volksparkstadion| 53.5871   | 9.8986    | 400          | 90°     |

## How this was built

This package is the output of a CityGML→AC3D pipeline that slices
individual buildings out of the LoD3-HH dataset and converts them to
FlightGear's `OBJECT_SHARED` format. The full pipeline (Python tooling,
calibration notes, axis-mapping rationale, TerraSync suppression tool)
lives in a separate dev repository — please open an issue if you'd
like a pointer or want to contribute additional landmarks.

## What this package is *not*

- **Not** a full LoD2 city-fill. The default TerraSync OSM-Buildings
  data continues to draw the surrounding non-landmark buildings.
- **Not** an EDDH airport overhaul. This is city scenery only; the
  airport itself is covered by other community projects.
- **Not** an LGV product or affiliation. The data comes from LGV under
  an open license; the conversion and packaging are an independent
  community project.

## Reporting issues

Please open a GitHub issue with:

- FlightGear version,
- a screenshot,
- the view position (`/sim/view/longitude-deg`, `latitude-deg`,
  `altitude-ft`) so the problem is reproducible.

## License & attribution

- **3D models / textures / `.stg`**: Datenlizenz Deutschland –
  Namensnennung – Version 2.0 (dl-de/by-2.0).
  Source: Freie und Hansestadt Hamburg, Landesbetrieb Geoinformation
  und Vermessung (LGV).

See [`LICENSE`](LICENSE) for the full license text and
[`ATTRIBUTION.md`](ATTRIBUTION.md) for the **mandatory** source
citation that must be reproduced when redistributing or building on
this package.

The source dataset is available from
[geoportal-hamburg.de](https://geoportal-hamburg.de/) — search for
"3D-Stadtmodell LoD3".
