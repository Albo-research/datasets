# datasets

Public floor plan and interior datasets in one format, so every Albo model trains and is tested on the same data.

This repo holds code and specs only. No dataset files live here: each source is downloaded from its owner under its
own terms, then converted locally.

## Status

Writing the common format and the first converter (Swiss Dwellings).

## Sources

| Dataset | What it has | Access | Licence |
| --- | --- | --- | --- |
| Swiss Dwellings | Apartment plans with room types and geometry | Public download (Zenodo) | CC BY 4.0 |
| Modified Swiss Dwellings (MSD) | Floor plan generation benchmark built from Swiss Dwellings | Public download | See source |
| RPLAN | About 80k residential plans | Academic request | Research only |
| LIFULL HOME'S | Large set of Japanese plans | Request through NII | Research only |
| CubiCasa5K | 5k scanned plans with dense annotations | Public download | CC BY-NC 4.0 |
| FloorPlanCAD | CAD drawings with labelled symbols | Public download | See source |
| 3D-FRONT / 3D-FUTURE | Furnished 3D rooms and furniture models | Request | Research only |
| Structured3D | Photoreal 3D houses with structure labels | Request | Academic |

Each licence will be read and recorded before its converter is merged. This table is a starting list; the `licence`
field on each sample is the record that counts.

## Common format (draft)

One JSON record per floor:

```json
{
  "id": "swiss-dwellings/12345/0",
  "source": "swiss-dwellings",
  "licence": "CC-BY-4.0",
  "region": "CH",
  "units": "m",
  "boundary": [[0, 0], [12.4, 0], [12.4, 9.1], [0, 9.1]],
  "rooms": [
    { "id": "r1", "type": "bedroom", "polygon": [[0, 0], [3.2, 0], [3.2, 3.6], [0, 3.6]] }
  ],
  "openings": [
    { "type": "door", "between": ["r1", "r2"], "position": [3.2, 1.1], "width": 0.9 }
  ],
  "graph": { "edges": [["r1", "r2", "door"]] }
}
```

- `rooms[].type` uses one shared vocabulary; each converter maps its source's labels to it.
- `graph` lists which rooms connect and how (door, opening, wall), for graph-based models.
- `source` and `licence` sit on every record, so a training set can be filtered by licence at any time.
- `region` is the country code where the building stands, so models can learn local norms and be tested per market.

## Citing

Use of each dataset follows its owner's citation request, listed in that source's converter.
