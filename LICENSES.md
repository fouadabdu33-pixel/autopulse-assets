# Sources and licences

Packs generated on 2026-12-31.

## voice-ar.zip

`vosk-model-ar-mgb2-0.4`, unmodified, from <https://alphacephei.com/vosk/models>
(<https://alphacephei.com/vosk/models/vosk-model-ar-mgb2-0.4.zip>).
Licence: Apache License 2.0 (as listed on that page),
<https://www.apache.org/licenses/LICENSE-2.0>. The model's README is inside the zip.

## map-saudi.zip, map-uae.zip, map-qatar.zip, map-kuwait.zip, map-oman.zip, map-bahrain.zip

Map data © OpenStreetMap contributors, licensed under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
See <https://www.openstreetmap.org/copyright>.

- Extract: `gcc-states-latest.osm.pbf` from <https://download.geofabrik.de/asia/gcc-states.html>,
  data as of 2026-12-30.
- Cut to each country with its OpenStreetMap boundary (relations: Saudi Arabia 307584,
  UAE 307763, Qatar 305095, Kuwait 305099, Oman 305138, Bahrain 378734).
- Converted to Mapsforge `.map` with mapsforge-map-writer 0.25.0 and Osmosis 0.49.2,
  `type=hd`, preferred languages `ar,en`.

The `.map` files are databases derived from OpenStreetMap and are shared under the same ODbL.
