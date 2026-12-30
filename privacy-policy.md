# netcount Privacy Policy

Effective date: 30 December 2026
App: netcount (`org.atfutures.netcount`)
Developer: ATF Lab (`rob00x@gmail.com`)

## Summary

netcount is designed with privacy by construction. It counts passing road users (pedestrians, cyclists, micromobility riders, motorcycles, cars, vans, buses, and heavy goods vehicles) directly on your Android device for citizen-science and transport monitoring.

- Zero image or video storage: netcount never saves photos, video frames, or video clips to device storage or temporary cache files.
- Zero image or video upload: netcount never transmits camera frames, images, or video over the internet.
- Zero audio recording: netcount never requests microphone access (`RECORD_AUDIO`).
- Zero background location tracking: optional one-shot foreground GPS is requested only if you explicitly choose to georeference a counting site.
- No accounts, ads, or analytics: netcount does not require sign-in and contains no advertising, analytics, crash-reporting, or Google Play Services tracking SDKs.

## How Camera Data Is Handled

netcount requests Android's `CAMERA` permission solely to run on-device object detection, the fixed-window site-suitability check, and the Quick Setup Test (10 s, 30 s, 1 min, or 5 min) while a session is active.

1. Camera frames are delivered in volatile memory (RAM) via Android CameraX `ImageAnalysis`.
2. During Quick Setup Tests, site-suitability checks, countline placement, and active counting, each frame is processed purely in memory and the frame buffer is closed immediately without writing to storage or cache.
3. The application does not include photo capture (`ImageCapture`), video recording (`VideoCapture` or `MediaRecorder`), microphone access (`RECORD_AUDIO`), or media-gallery permissions (`READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `WRITE_EXTERNAL_STORAGE`).

Static checks run automatically in continuous integration to verify that image capture, image encoding, and storage or media permissions cannot be added accidentally.

## How Optional Location Data Is Handled

netcount works completely without location permissions. Location is strictly optional, strictly foreground, strictly one-shot, and user-initiated:

1. Never requested automatically: location is never requested at app launch, during device capability checks, during normal fixed-window or ad-hoc counting, or during in-memory site-suitability checks.
2. Just-in-time consent: location is requested only when you explicitly tap "Use Phone GPS" while georeferencing a site or drawn countline, after an in-app explanation offering three equal choices: No location (pseudonymous site ID only), Manual map pin / 4-point street landmarks (zero GPS permission), or One-shot foreground GPS.
3. Single fix and immediate teardown: when you choose GPS, netcount uses Android's built-in `LocationManager` (no Google Play Services location SDK) to acquire a single foreground fix with a 15-second timeout and immediately releases the GPS receiver. It never requests `ACCESS_BACKGROUND_LOCATION`, never runs a location foreground service, and never records movement history or raw NMEA logs.
4. Approximate and Precise support: on Android 12+, both Approximate and Precise location choices work cleanly without nagging. You can also georeference countlines using manual map placement or 4-point street landmarks with zero location permissions.
5. Home-address privacy tiers: exact coordinates stay strictly on your device by default. Before exporting or optionally uploading, you choose a privacy tier (`none`, `bearings_only`, `street_segment_rounded` snapping to a ~100 m grid by default, or `exact_local_only`). Optional network uploads enforce HTTPS/TLS encryption in transit and automatically downgrade `exact_local_only` coordinates to the ~100 m privacy grid unless you explicitly override this setting. You can clear stored site coordinates at any time.
6. Opt-in OpenStreetMap road context: if you explicitly enable OSM street-context lookup during setup, netcount sends only a 5-decimal coordinate and a 35 m search radius to the Overpass API to fetch road metadata (lane counts, cycleways, sidewalks, posted speed limit, and left/right-hand traffic rule). Zero `site_id`, device ID, or imagery is sent, and returned OSM street names (`roadName`) stay strictly on-device and are never exported or uploaded.
7. Opt-in RAM-only satellite and street map tiles: if you explicitly open the Satellite Corridor Map preview, netcount fetches public HTTPS map tiles from Esri World Imagery or OpenStreetMap strictly into volatile RAM (capped at 64 tiles with zero disk cache and no device or site identifiers).
8. Optional external map links: tapping external map buttons opens Google Maps Satellite, Google Street View, or Mapillary in your own browser or map app using only latitude, longitude, and camera heading, with no `site_id`, road label, or telemetry attached.

## Data Stored on Your Device

netcount stores only aggregated numeric traffic counts, optional aggregated speed summaries, and operational metadata in a local on-device Room database:

- Interval start and end timestamps (UTC) and interval length (1, 5, 10, 15, 20, 30, 45, or 60 minutes)
- Aggregated counts per transport mode and direction (A/B)
- Aggregated speed statistics per interval and mode when speed calibration is enabled (mean, median P50, 85th percentile V85, P95, and an 8-bin 10 km/h histogram). Individual vehicle speed samples exist only transiently in RAM, are discarded at interval rollover, are never stored or uploaded, and percentile fields are suppressed whenever fewer than 5 vehicles pass (`n < 5`)
- Technical quality metrics (uptime fraction, mean frames per second, dropped-frame ratio, model version, and device capability tier)
- Optional pseudonymous site ID (`nc_<12-hex>`), deployment mode (`fixed_window` or `ad_hoc`), drawn countline metadata, local non-PII lane-discovery geometry (`PersistedLaneGeometry`, containing normalised screen coordinates and lane-pass counts only, with zero imagery and zero WGS84 coordinates), and any optional site location you chose to save

No personal data, faces, number plates, individual speeds, or individual trajectories are stored. Low-light gamma enhancement during evening or night counting runs strictly in volatile RAM on each frame buffer before it is closed.

## Exports and Optional Network Uploads

netcount works completely offline by default.

- Local export: you may export aggregated counts and speed summaries as `countsget`-compatible CSV, `netcount-speeds.csv`, JSON, or GeoJSON files using Android's standard share or file-save sheet.
- Optional HTTP upload: you may optionally configure your own HTTPS endpoint and authentication token to upload aggregated count and speed JSON batches in the background via Android WorkManager. All optional uploads are encrypted in transit via HTTPS/TLS. netcount does not operate a mandatory cloud server and never uploads data unless you explicitly enter an endpoint URL.

## Data Deletion

Because netcount has no user accounts and stores counts locally on your device, you can clear site coordinates, delete individual sessions, or delete all stored counts at any time inside the app, or by clearing app storage or uninstalling netcount in Android Settings. If you have configured your own third-party upload endpoint, contact that endpoint's operator or email `rob00x@gmail.com` with your pseudonymous site ID (`nc_<12-hex>`).

## Children's Privacy

netcount is intended for adult volunteers, citizen scientists, transport planners, and researchers (18+). It does not knowingly collect personal information from anyone, including children.

## Contact

If you have questions about this privacy policy or netcount's privacy-by-construction guarantees, contact ATF Lab at `rob00x@gmail.com`.
