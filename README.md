# Atlas offline maps for Android

Atlas is an offline map app for Android phones and tablets. Once its map data is on the device, it works with
no internet or phone signal: streets, 3D terrain and elevation, contour lines, public vs private land,
places (hospitals, police, grocery stores, water sources and more), your own waypoints, and turn-by-turn
driving and walking directions worked out on the device.

There are two apps. Install one or both; they work side by side.

| App | Covers | Map data download |
|---|---|---|
| **Atlas Map** (`AtlasMap.apk`) | Pennsylvania, New Jersey, New York | about 7.5 GB |
| **Atlas PNW** (`AtlasPNW.apk`) | Washington, Oregon, Idaho | about 11.2 GB |

## Install

1. On your Android phone or tablet, open the [latest release](../../releases/latest) and tap
   `AtlasMap.apk` or `AtlasPNW.apk` to download it.
2. Open the downloaded file. If Android asks, allow installs from this source ("Install unknown apps"),
   go back and tap **Install**. The apps are not from the Play Store, so Android asks this once.
3. Open the app. Turn on **Allow access to manage all files** when asked: the app keeps its map data in a
   folder on the device (`Atlas` or `AtlasPNW`). It does not upload anything.
4. The app offers to download its map data. Tap **Download now**. Use Wi-Fi: it is a one-time download of
   7.5 or 11.2 GB, and the device needs about 13 or 17 GB free while it downloads. It keeps going in the
   background (you'll see a notification), continues where it left off if interrupted, checks every part,
   and opens the map when it's done.

After that, everything works offline. Put the phone in airplane mode and the map, places and directions
still work. Your location never leaves the device.

The optional Console tab (ask in words or by voice) is the only part that uses the internet, and it needs
your own Anthropic API key.

## Data sources and licenses

* Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the
  [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Places, roads and directions
  are built from it.
* Basemap tiles from [Protomaps](https://protomaps.com) (© OpenStreetMap contributors).
* Elevation: [USGS 3D Elevation Program (3DEP)](https://www.usgs.gov/3d-elevation-program), public domain.
* Public land: [USGS Protected Areas Database of the United States (PAD-US) 4.1](https://www.usgs.gov/programs/gap-analysis-project/science/pad-us-data-overview), public domain.
* State outlines: US Census Bureau cartographic boundaries, public domain.

See [LICENSE-DATA.md](LICENSE-DATA.md) for details.

## No warranty

Atlas is provided as is, with no warranty of any kind. Map data can be out of date or wrong, and directions
and drive times assume normal speeds and no traffic. Always use your own judgement, and don't rely on it
alone in an emergency.
