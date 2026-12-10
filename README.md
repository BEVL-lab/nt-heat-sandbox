<p>
  <a href="https://archplan.buffalo.edu/research/research-centers/bevl.html">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/bevl-logo-white.png">
      <img src="assets/bevl-logo-black.png" width="360" alt="University at Buffalo, Building and Environment Visualization Lab, School of Architecture and Planning">
    </picture>
  </a>
</p>

# North Tonawanda Corridor Heat Sandbox: meeting version

Live site: https://bevl-lab.github.io/nt-heat-sandbox/

An interactive 3D model of North Tonawanda, NY, for the NYS DEC street-corridor thermal comfort study by the [Building and Environment Visualization Lab (BEVL)](https://archplan.buffalo.edu/research/research-centers/bevl.html), School of Architecture and Planning, University at Buffalo. Contact: ap-bevl@buffalo.edu

This folder is the whole site. Put it on any static web host and open `index.html`.
Nothing needs to be installed or built.

## What is in it

- `index.html`: the sandbox.
- `assets/`: the BEVL logo, white for the site and black for this page on a light background.
- `data/`: the 3D model (terrain, 19,259 LiDAR trees, 5,862 buildings, streets, the five study corridors).
- `data/aerial.jpg`: the aerial photo ground (USDA NAIP, flown Sep 6 and Oct 5, 2019, 0.6 m per pixel, public domain), exported from the USGS National Map for the model extent. `data/ground.jpg` is the drawn map ground. Switch between them in Layers.
- `data/points.json`: the 16 field points shown as pins.
- `data/utci_schenck.json`: the Ladybug UTCI results for the 512 m square around Schenck St (July afternoons, 2019 and 2026 trees), shown by the Comfort button.
- `data/field/`: the field data the pins open.
  - `pano/`: 33 photos from the 360 camera (Oct 27, 2026), resized to 4096 x 2048.
  - `flir/`: 72 thermal images, each with its ordinary photo (Jul 24 and Oct 27, 2026).
  - `hobo/`: one CSV per temperature and humidity logger (7 loggers, 10-minute readings, clocks corrected), and the hourly series used to compare loggers.
  - `field.json`: the street audits and the list of loggers.

## Open it on this computer

Double-click `Open sandbox.bat`. It starts a small web server for this computer only and opens the sandbox in your browser (http://localhost:8765/index.html). Keep its black window open while you use the sandbox; close it to stop. Opening `index.html` directly does not work: the browser blocks a page opened from disk from reading its data files, and the page stops at "Failed to fetch". The launcher uses the Python that comes with Ladybug Tools, Rhino 8 or a Python install. The 3D library and fonts still come from the internet, so the computer needs to be online.

## Host it on GitHub Pages (about 15 minutes)

1. Create a repository on GitHub. A public repository makes the data public, so get the lab's approval first.
2. Upload everything in this folder to the repository, keeping the folders as they are.
3. In the repository, open Settings, then Pages. Under "Build and deployment", choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute or two the site is live at `https://<your-user>.github.io/<repository>/`.

## Run a meeting

1. Open the site on the presenter's laptop and choose Meeting, then "Start a meeting". A QR code appears.
2. People scan the code with their phone camera. No account or app is needed.
3. Switch on "Lead the meeting" so everyone follows your view, the time of day, and any point you open with "Show everyone".
4. Keep the presenter's browser tab open for the whole meeting. The session runs through it.

Do a test meeting on the venue Wi-Fi beforehand. Each 360 photo is about 1 to 2 MB, so they open slowly on a weak connection.

## Change or add points

Edit `data/points.json`. Each point has a position (`X`, `Y` in the site frame, or `lat` and `lon`), a name, and optional lists:

- `panos`: 360 photos, each `{ "url": "data/field/pano/<file>.jpg", "t": "2026-10-27 12:42" }`
- `thermals`: `{ "ir": "<thermal image>", "vis": "<ordinary photo>", "t": "2026-07-24 14:05" }`
- `sensor`: `{ "url": "data/field/hobo/<file>.csv" }` with a time column followed by readings
- `readings`: handheld values `{ "date", "airF", "rh", "windMph", "hiF" }`

Site frame: NAD83(2011) / UTM zone 18N (EPSG:6347), X = Easting - 183000, Y = Northing - 4770000.

## Notes on the field data

- Five of the seven logger files carried a clock 38 days 3 hours behind. The CSVs here are corrected.
- Logger positions were worked out from the photos and the order of launch and collection. Two of them (C2-A and C3-A) are inferred. Check them against the field notes.
- The monitors on corridor 5 (Division St) have no logger file.
- Team members and parked cars are visible in the photos. Decide whether to blur faces and license plates before making the site public.
