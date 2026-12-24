# Kroki Map

**A field sketch map on your phone.** Walk around a place, draw its outline, mark what is there, and share the result as a file. No account, no ads, and it keeps working without signal once the map area has been saved.

**Try it now, free, in your browser: [krokimap.com](https://krokimap.com)**

| | |
|---|---|
| Status | Web version open today. iPhone and Android versions are in store review. |
| Languages | English, French, German, Dutch |
| Publisher | Threshold Analytics, Belgium |
| Contact | support@threshold-analytics.com |

This repository is the public documentation of Kroki Map: what it does, what it does not do, its export formats and its changelog. The application source code is not published here.

## What it does

| Measure an area | Mark points | Draw and record |
|---|---|---|
| ![Outline with area and perimeter](screenshots/02-contour.webp) | ![A point with a name, a type and a note](screenshots/03-point.webp) | ![Paths and outlines](screenshots/04-tracer.webp) |

| Legend and symbols | Share as a file | Offline map |
|---|---|---|
| ![Legend](screenshots/05-legende.webp) | ![Share the map](screenshots/06-partager.webp) | ![Offline map](screenshots/08-hors-ligne.webp) |

- **Outlines with area and perimeter.** Draw an outline with a finger, or walk around it with GPS. The area is shown in hectares or acres.
- **Points.** Each point has a name, a type with its symbol, a note, and up to 12 photos.
- **Paths.** Draw a path with a finger or record the one you walk, with its length and walking time.
- **Symbol sets by use.** General, hiking, rescue, farming and environment, humanitarian. You can also create your own types.
- **Offline map.** Save the map of an area before you leave; it stays readable without signal.
- **Several maps.** Keep one map per site, per walk or per field.
- **Export.** GeoJSON, KML, GPX, and CSV for points. See [export formats](docs/export-formats.md).
- **Backup.** The whole map, photos included, in one file that can be restored on the same phone or another one.

## Who it is for

- [Farmers and land owners](https://krokimap.com/farm-field-mapping.html) who want the size of a plot.
- [Hikers](https://krokimap.com/hiking-map-maker.html) who prepare a route or record the one they walked.
- [Field teams of aid organisations](https://krokimap.com/humanitarian-mapping.html) who need a quick, measured sketch of a site in the first days, before a full GIS is set up. Kroki Map does not replace QField, KoboToolbox or a GIS: its files open in them.

## What it does not do

We would rather say it here than let you find out in the field.

- **Measurements are indicative.** Their accuracy is that of your phone's GPS. Kroki Map is not a land survey tool and its figures have no legal value.
- **GPS recording needs the screen on.** A path is recorded only while the app stays on screen with the phone unlocked.
- **The map must be saved before you leave.** Saving a map area and searching for places nearby both need a connection.
- **No turn-by-turn navigation.**
- **No import of GPX or KML files.** Only Kroki Map's own backups can be opened.
- **No team sync, no cloud.** Sharing is done by sending a file.

## Privacy

- No account, no advertising, no analytics.
- Your maps, positions and photos are stored on your device only.
- The optional "search nearby" feature queries OpenStreetMap with a rounded area of about 10 km, never your exact position.

Full text: [krokimap.com/privacy.html](https://krokimap.com/privacy.html)

## Documentation

- [User guide](https://krokimap.com/user-guide.html)
- [Export formats](docs/export-formats.md)
- [Changelog](CHANGELOG.md)
- [Help and frequent questions](https://krokimap.com/support.html)

## Feedback

Found a problem or missing something in the field? [Open an issue](../../issues) or write to support@threshold-analytics.com.

## Credits

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, under the Open Database License.

Kroki Map, its texts and its screenshots © Threshold Analytics. All rights reserved.
