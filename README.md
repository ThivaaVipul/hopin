<p align="center">
  <img src="docs/readme/banner.svg" alt="Hopin: it buzzes before your stop. A bus's LED board counts down to the stop, then turns amber and says Get off next" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ThivaaVipul/hopin/releases/latest"><b>Latest release</b></a>
  &nbsp;|&nbsp; Android 8+ &nbsp;|&nbsp; English and Tamil &nbsp;|&nbsp; Free services only
</p>

Hopin is a bus companion for Sri Lanka. It buzzes before your stop, even with the screen off, shows which bus to take and where to board, and notices when you are on a bus.

It is a personal app for two riders. The code is here to read and the APK is on the releases page, but signing in only opens Hopin for accounts that have been given access.

## See it work

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/guide-dark.gif">
        <img src="docs/readme/guide-light.gif" alt="A ride on the map: the distance counts down, then the board turns amber and says Get off next" width="250">
      </picture>
      <br><b>Get off in time</b><br>The board turns amber as the phone buzzes
    </td>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/bus-dark.gif">
        <img src="docs/readme/bus-light.gif" alt="Searching for a stop, seeing the buses that go there, and one of them on the map" width="250">
      </picture>
      <br><b>Which bus to take</b><br>Its board, where to board, the next times
    </td>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/notice-dark.gif">
        <img src="docs/readme/notice-light.gif" alt="Hopin asks On a bus?, then which bus it is" width="250">
      </picture>
      <br><b>It notices the ride</b><br>One tap to answer, another to say which bus
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/show-dark.png">
        <img src="docs/readme/show-light.png" alt="A place name filling the screen in Tamil, Sinhala and English" width="250">
      </picture>
      <br><b>No bus known?</b><br>Show the name to someone at the stop
    </td>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/watch-dark.png">
        <img src="docs/readme/watch-light.png" alt="A shared ride on the map with the time left" width="250">
      </picture>
      <br><b>Share a ride</b><br>Watch it live, in Hopin or from a link
    </td>
    <td align="center" valign="top" width="33%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/readme/ride-dark.png">
        <img src="docs/readme/ride-light.png" alt="A past ride: its road, halts, times and label" width="250">
      </picture>
      <br><b>Your rides</b><br>Each with its road, halts and times
    </td>
  </tr>
</table>

## What it does

- **Get-off guide:** pick a saved place, search, or drop a pin on the map. Hopin vibrates at 1.5 km and again at 400 m; you can set up to three alerts, each with its own distance and pattern. It warns you if you pass the stop and ends by itself when you arrive.
- **Which bus:** the buses that go there, with the name on the bus's board in Tamil, Sinhala and English, where to board and the next times when they are known. Parts of a road that are guessed are drawn dashed.
- **Ride detection:** if you turn it on, Hopin notices a ride and asks "On a bus?". There is a quick settings tile too.
- **Rides:** your past rides by day, each with its road, halts and times, and yours to delete. Where bus rides halt, and the road of a ride you tag with its bus, are shared between the two riders to learn stops and routes.
- **Sharing:** send a link that shows your ride live on a web page until it ends, or let the other rider watch in Hopin.
- **Stops and routes:** bus stops come from OpenStreetMap and from where your buses halt. You can fix a route's board, remove a route, or add one that is missing.
- **On a weak signal:** your places, rides and known routes stay on the phone and sync later. Searching for a new place needs the internet.
- **Updates:** Hopin tells you when a new release is out and installs it from here.

Still to come: live buses on the map, and learning your regular rides to say when to leave. The plan is in [docs/PLAN.md](docs/PLAN.md).

## Where the bus data comes from

A weekly job (`scripts/data/`) builds the route files from OpenStreetMap's bus routes, the National Transport Commission's long-distance timetables and a community feed of Lanka Metro Transit's buses. The phones download them from this repo's `data` release. Coverage is partial, so some places show "No bus known yet".

## Getting started

You need Flutter 3.44.2 and, to sign in, your own Firebase project.

```bash
cd app
flutter pub get
flutter test
flutter run --dart-define-from-file=firebase.local.json   # holds {"HOPIN_FIREBASE_API_KEY": "..."}; git-ignored
```

- Plan and decisions: [docs/PLAN.md](docs/PLAN.md)
- Design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Working on it: [CLAUDE.md](CLAUDE.md)

```text
app/                Flutter app (Android)
firebase/           Firestore rules and their tests (emulator), the shared ride's web page
scripts/data/       weekly job that builds the bus route files
scripts/map_style/  builds the map's light and dark styles
scripts/release/    next version and release notes (Python, standard library)
docs/               plan and architecture
```

## Releases

Merging a change that ships (a `feat` or `fix` in `app/`) publishes a release: `.github/workflows/release.yml` builds the signed APK and attaches it to a GitHub Release. The signing key and the Firebase API key live outside the repo; the workflow reads them from five repository secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD` and `FIREBASE_API_KEY`. Run the workflow by hand with "build only" to test the build and the signing without publishing.

## Licence and credits

- Code: [MIT](LICENSE). The map data, map styles and fonts keep their own licences.
- Map and places: [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, drawn with [MapLibre](https://maplibre.org) and [OpenFreeMap](https://openfreemap.org) tiles; search by Nominatim, roads by [OSRM](https://project-osrm.org).
- Map styles: adapted from OpenMapTiles' Positron and Dark Matter, under [BSD 3-Clause and CC BY 4.0](scripts/map_style/LICENSE.md).
- Fonts: Barlow, Barlow Semi Condensed, Anek Tamil and Noto Sans Sinhala, under the SIL Open Font License.
- The screens above are the app's own, rendered from its code with made-up rides and buses. The map in them is a drawing of a made-up town, not a real map.
