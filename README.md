# Australian vector basemap

[Latest release](https://github.com/4wdsec/club-maps/releases/latest) ·
[Download the manifest](https://github.com/4wdsec/club-maps/releases/latest/download/australia.json) ·
[All releases](https://github.com/4wdsec/club-maps/releases)

Build a map of Australia that you can style and host yourself. One
**PMTiles v3** file contains [Shortbread 1.0](https://shortbread-tiles.org/schema/1.0/)
vector tiles of roads, tracks, towns, water, buildings and other features.
The club uses it in a trip planner. You can use it independently with a
PMTiles reader or tile server, without WordPress or a club account.

## What can I build?

- **A trip map** showing your own GPX tracks, campsites or survey points over a road map.
- **A custom web map** highlighting tracks, sealed roads or waterways with your own colours and labels.
- **An offline field map** in an application that can read a local PMTiles archive and style Shortbread tiles. Store fonts, icons and styles locally too.

For directions between stops, use the [Australian driving graph](https://github.com/4wdsec/club-routing).
For hillshade and contour lines, add [Australian terrain](https://github.com/4wdsec/club-terrain-australia).
Each dataset works independently.

## Get the map

Open **[Releases](https://github.com/4wdsec/club-maps/releases/latest)**.
The map is about **1 GB**. GitHub's **Code → Download ZIP** contains the
repository files only. The map assets are attached to the release.

> **Using the Club Membership Management plugin?** As a site administrator, choose **Activity Settings → Route planner · Australian map → Install detailed map**. The plugin can download and update the map automatically. You can skip the manual steps below.

### Download with Python 3

[**Download the Python script**](https://raw.githubusercontent.com/4wdsec/club-maps/main/download_maps.py) · [View the script on GitHub](download_maps.py)

1. Save `download_maps.py` in your chosen folder. You can keep all three
   downloaders together. If the link opens as text, use
   **Save Link As** or open the script on GitHub and choose **Download raw file**.
2. Open a terminal in that folder. Run `python3 download_maps.py` on macOS or Linux,
   or `py -3 download_maps.py` on Windows. No additional Python packages are needed.
3. The script verifies each part and saves `australia.pmtiles` in a subfolder named
   after the release tag.

Run the same command again to resume an interrupted download. Keep
`australia.json` and the release folder together. Start in a new folder to
download a newer release.

<details>
<summary>Show the Python script</summary>

```python
#!/usr/bin/env python3
"""Download and verify the Australian vector basemap (about 1 GB).

The three Australian data downloaders can share one folder.
Run this script again in the same folder to resume the pinned release.
See https://github.com/4wdsec/club-maps for data credits and usage.
"""

import argparse
import hashlib
import json
import re
from pathlib import Path
from urllib.request import urlopen

BASE = "https://github.com/4wdsec/club-maps/releases"


def fetch(tag, name, size, digest):
    print("Downloading", name, flush=True)
    with urlopen(f"{BASE}/download/{tag}/{name}", timeout=120) as response:
        data = response.read(size + 1)
    if len(data) != size or hashlib.sha256(data).hexdigest() != digest:
        raise ValueError(f"Size or SHA-256 mismatch for {name}")
    return data


def main():
    manifest = Path("australia.json")
    if not manifest.exists():
        with urlopen(f"{BASE}/latest/download/{manifest}", timeout=60) as response:
            raw = response.read()
        json.loads(raw)
        manifest.write_bytes(raw)

    m = json.loads(manifest.read_bytes())
    tag = m["release"]
    if m["schema"] != 1 or not re.fullmatch(r"au-[0-9]{14}", tag):
        raise ValueError("Unexpected release or manifest schema")
    folder = Path(tag)
    folder.mkdir(exist_ok=True)

    chunk = 8 * 1024 * 1024
    files = [("australia.pmtiles", m["bytes"])]
    digests = m["sha256"]
    if sum((size + chunk - 1) // chunk for _, size in files) != len(digests):
        raise ValueError("Unexpected part count")

    i = 0
    for name, size in files:
        target = folder / name
        partial = folder / (name + ".partial")
        complete = target.exists()
        path = target if complete else partial
        with path.open("rb" if complete else "a+b") as out:
            for offset in range(0, size, chunk):
                n = min(chunk, size - offset)
                out.seek(offset)
                data = out.read(n)
                if len(data) != n or hashlib.sha256(data).hexdigest() != digests[i]:
                    if complete:
                        raise ValueError(f"Existing file failed verification: {path}")
                    data = fetch(tag, f"au-{i:04d}.part", n, digests[i])
                    out.truncate(offset)
                    out.seek(offset)
                    out.write(data)
                i += 1
        if path.stat().st_size != size:
            raise ValueError(f"Final verification failed for {path}")
        if not complete:
            partial.rename(target)
        print("Verified", target)


if __name__ == "__main__":
    argparse.ArgumentParser(description=__doc__).parse_args()
    try:
        main()
    except KeyboardInterrupt:
        raise SystemExit("Stopped. Run again in this folder to resume.") from None
    except (OSError, ValueError, KeyError) as error:
        raise SystemExit(f"Download stopped: {error}") from None
```

</details>

### If you already have the parts

1. Read `australia.json` (schema 1). Its `release` field identifies the tag.
   Get every part from that tag, even if a new release appears during your download.
2. Check each part against the corresponding entry in `sha256`. Entry 0 is
   `au-0000.part`, entry 1 is `au-0001.part`, and so on. Each part is 8 MiB
   except for the final part, which may be shorter.
3. Join the raw bytes in numeric order as **`australia.pmtiles`**.
   Its length must match `bytes`. The [PMTiles CLI](https://docs.protomaps.com/pmtiles/cli)
   can inspect the result with `pmtiles show australia.pmtiles --metadata`.

## Draw roads with MapLibre GL JS

The archive supplies features. Your map style determines their appearance.
Use a style that understands Shortbread layer names. For example, `streets`
has `kind`, `surface` and `tracktype` where mapped. Other layers include
`place_labels`, `water_polygons`, `buildings` and `pois`.

Serve the assembled file over HTTPS from a host that supports HTTP byte
ranges. A request for `Range: bytes=0-511` should return **206 Partial Content**
and exactly 512 bytes. Disable whole-file compression for `.pmtiles`. If the
map and data have different origins, enable CORS for your map's origin.

This minimal example draws road lines and highlights tracks in brown. Place
the archive at `/data/australia.pmtiles` on your own site. Use a browser project
with [MapLibre GL JS](https://maplibre.org/maplibre-gl-js/docs/) and
[PMTiles](https://docs.protomaps.com/pmtiles/maplibre) installed
(`npm install maplibre-gl pmtiles`) and a page containing
`<div id="map" style="height: 500px"></div>`.

```js
import maplibregl from "maplibre-gl";
import "maplibre-gl/dist/maplibre-gl.css";
import { Protocol } from "pmtiles";

const protocol = new Protocol();
maplibregl.addProtocol("pmtiles", protocol.tile);
const archive = new URL("/data/australia.pmtiles", location.href);

const map = new maplibregl.Map({
  container: "map",
  center: [146.087, -37.052], // Mansfield, Victoria, longitude first
  zoom: 14,
  style: {
    version: 8,
    sources: {
      australia: {
        type: "vector",
        url: "pmtiles://" + archive.href,
        attribution: '© <a href="https://www.openstreetmap.org/copyright">OpenStreetMap contributors</a>'
      }
    },
    layers: [
      { id: "paper", type: "background", paint: { "background-color": "#f6f4ed" } },
      {
        id: "roads", type: "line", source: "australia", "source-layer": "streets",
        paint: {
          "line-color": ["match", ["get", "kind"], "track", "#a45020", "#435970"],
          "line-width": 2
        }
      }
    ]
  }
});
```

The published map uses zoom levels 0–14. Zoom in to see local tracks.
A missing surface tag means the surface is unknown. Check road closures,
private property boundaries and access rules before travelling.

## Source, updates and reuse

[Geofabrik](https://download.geofabrik.de/australia-oceania/australia.html)
produces the Australian Shortbread MBTiles extract. We convert it to PMTiles
for distribution. We aim to refresh it monthly. Check the release tag and
date before relying on a particular snapshot.

© [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
The derived database is distributed under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

Personal, community and commercial projects can use the data under the licence.
Show **© OpenStreetMap contributors** on public maps with a link to the
[copyright page](https://www.openstreetmap.org/copyright). Keep the source and
licence notices with redistributed data. If you publicly use a modified database,
check the ODbL share-alike and database access requirements.

Keep personal GPX files, member details and private locations out of this public repository.
