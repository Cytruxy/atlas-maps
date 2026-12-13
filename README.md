# Atlas offline maps for Android

## Download

| App | Covers | Download the app | Map data (downloaded by the app) |
|---|---|---|---|
| **Atlas Map** | Pennsylvania, New Jersey, New York, Ohio | [AtlasMap.apk](https://github.com/Cytruxy/atlas-maps/releases/latest/download/AtlasMap.apk) | about 10.5 GB |
| **Atlas PNW** | Washington, Oregon, Idaho | [AtlasPNW.apk](https://github.com/Cytruxy/atlas-maps/releases/latest/download/AtlasPNW.apk) | about 11.2 GB |

All files and release notes: [latest release](https://github.com/Cytruxy/atlas-maps/releases/latest)

Atlas is an offline map app for Android phones and tablets. Once its map data is on the device, it works with
no internet or phone signal: streets, 3D terrain and elevation, contour lines, public vs private land,
places (hospitals, police, grocery stores, water sources and more), your own waypoints, and turn-by-turn
driving and walking directions worked out on the device.

Install one app or both: they work side by side.

## Features

* **Field layout**: large buttons that work with gloves, in one column on the left. A slim status bar shows
  your grid reference (MGRS, UTM, lat/lon or DMS), GPS accuracy, heading and battery. Day, dark and red night modes.
* **Offline directions**: driving and walking routes worked out on the device, distance from you, and measuring.
* **Places**: hospitals, police, grocery stores, water sources and more. The **Places** button hides or shows them;
  your waypoints stay visible.
* **Opt-in teams**: join a team with a QR code. Share your position, text messages, emergency alerts, waypoints
  and routes. Everything is end-to-end encrypted (AES-256-GCM), and nobody sees you unless they join your team.
* **Team waypoints**: see your teammates' waypoints live, with their callsign. Mark a waypoint **Private** to keep
  it to yourself. Your home point is never shared.
* **Encrypted voice**: push-to-talk to the team and one-to-one secure calls, over the same Wi-Fi or through a PC
  relay you run yourself.
* **Meshtastic radios**: pair a Meshtastic LoRa radio over Bluetooth to send positions, text and alerts with no
  phone network at all.
* **Satellite imagery (optional)**: statewide USDA NAIP aerial photos can be copied to the device from a PC running Atlas.

## Install

1. On your Android phone or tablet, tap **AtlasMap.apk** or **AtlasPNW.apk** above to download it.
2. Open the downloaded file. If Android asks, allow installs from this source ("Install unknown apps"),
   go back and tap **Install**. The apps are not from the Play Store, so Android asks this once.
3. Open the app. Turn on **Allow access to manage all files** when asked: the app keeps its map data in a
   folder on the device (`Atlas` or `AtlasPNW`). It does not upload anything.
4. The app offers to download its map data. Tap **Download now**. Use Wi-Fi: it is a one-time download of
   10.5 or 11.2 GB, and the device needs about 13 to 17 GB free while it downloads. It keeps going in the
   background (you'll see a notification), continues where it left off if interrupted, checks every part,
   and opens the map when it's done.

Already have Atlas? Install the new APK over it: your waypoints and settings stay. Atlas Map then offers the
new map data with Ohio.

After that, everything works offline. Put the phone in airplane mode and the map, places and directions
still work. Your location never leaves the device unless you join a team, and then it goes only to your team,
encrypted.

The optional Console tab (ask in words or by voice) is the only part that uses the internet, and it needs
your own Anthropic API key.

## Data sources and licenses

* Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the
  [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Places, roads and directions
  are built from it.
* Basemap tiles from [Protomaps](https://protomaps.com) (© OpenStreetMap contributors).
* Elevation: [USGS 3D Elevation Program (3DEP)](https://www.usgs.gov/3d-elevation-program), public domain.
* Public land: [USGS Protected Areas Database of the United States (PAD-US) 4.1](https://www.usgs.gov/programs/gap-analysis-project/science/pad-us-data-overview), public domain.
* Satellite imagery: [USDA National Agriculture Imagery Program (NAIP)](https://naip-usdaonline.hub.arcgis.com/), public domain.
* State outlines: US Census Bureau cartographic boundaries, public domain.

See [LICENSE-DATA.md](LICENSE-DATA.md) for details.

## No warranty

Atlas is provided as is, with no warranty of any kind. Map data can be out of date or wrong, and directions
and drive times assume normal speeds and no traffic. Always use your own judgement, and don't rely on it
alone in an emergency.
