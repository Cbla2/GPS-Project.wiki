# Changelog
**Jaeden -** Removed the "Add/Report Cameras" button in menu.html and relocated adding and reporting to camera.html. It felt more intuitive to put it in the menu that already detects a specific camera.

**Bitiya -** Added search and filter functionality to the nearby cameras list. Users can search by operator or manufacturer and filter by distance radius or known/unknown operators.

**Caroline -** Replaced the dummy camera list with real ALPR camera data from OpenStreetMap and changed the map to leaflet. Also added download.js and importCameras.js so anyone can rebuild the database.

**Mia -** Added the alternate list view for cameras. Allows the user to see cameras in order of increasing distance and navigate to them without swiping through the map. Added functions for latitude/longitude distance calculations since it will be significant for this and future features. 

**Keerthi -** Added a recenter button that allows users to return to their current location on the map at a zoom level of 14. This makes it easier for users to find their location again without having to manually move around the map.

# Technology used
* Node.js and Express 5: web server and REST API

* SQLite through better-sqlite3: cameras, trips, routes, destinations, and camera_reports tables, with a location index on cameras.
* Leaflet and OpenStreetMap map tiles: interactive map in the browser.
* OpenStreetMap Overpass API: source of the real ALPR camera data.
* OSRM public routing API: real driving route alternatives.
* Browser geolocation: the user's current location.
* HTML, CSS, and javacript(fetch API), JSON

# Design patterns
* Layered architecture: UI(Flock/pages) -> application (controllers, services) -> persistence (repositories, SQLite). 
* Repository pattern: all SQL is in CameraRepository, RouteRepository, TripRepository, and ReportRepository.
* Dependency injection: app.js creates each repository and passes it into its service, and passes each service into its controller.
* Client server/REST: the browser calls /api/cameras, /api/cameras/nearby, /api/routes/destinations, /api/routes/fewest, /api/cameras/:id/reports, and /api/trips and gets JSON back.

# Contribution and Design Decisions

###  Caroline Barfield (team leader): 

- Real camera data (download.js 100%, importCamera.js 100%) 
- Leaflet map and cameras in view (index.html map code 60%, cameraController.js 70%, CameraRepository.js 70%)
- demo fixes, routes with real camera counts, fewest camera route feature (geo.js 100%, RouteService.getFewestCameraRoutes 100%, routeController.js 60%, RouteRepository destinations 100%, route-menu.html destination dropdown 70%)
- Fixes to cameras near me (CameraService.getNearbyCameras 30%)
- 8 design diagrams

### Mia:

- Implemented the list view, leaflet userIcon location tracking, and integrated geographical distance calculations (40% of index.html and 25% of style.css)
- 4 design diagrams

### Bitiya:

### Jaeden:
- Implemented the recent trips feature, which includes tripRepository, TripService, and TripController (all 100%, though lots of the code was from routeRepository, RouteService, and RouteController, with several function changes). Implemented the UI for it in index.html (~10-20% of all the HTML code)
- Implemented the reporting feature, which includes ReportRepository, ReportService, and ReportController (all 100%, same as above). Implemented the UI for the reporting system in camera.html (~75%)
- 8 design diagrams: 4 for recent trips, 4 for camera adding and reporting.

### Keerthi:

- Implemented a recenter button on the map that allows users to return to their current location at zoom level 14.(100%)
- Added the button and its functionalities using HTML, CSS, JavaScript, and Leaflet.

## Code approvals:
- Mia's list view: approved and merged by Bitiya (PR #50)
- Bitiya's cameras Near Me: approved and merged by Jaeden (PR #49)
- Jaeden's Report a Camera: approved and merged by Caroline (PR #)
- Caroline's Fewest-Camera Route: approved by ?
- Keerthi's recenter button: approved and merged by Caroline (PR #47)


# Software Reuse

- Express, better-sqlite3, Leaflet: open source libraries for the server, database access, and the map.
- OpenStreetMap data (Overpass API): we reused community mapped ALPR camera locations instead of entering cameras by hand.
- OSRM public demo server: we reused a existing routing engine to get real driving routes instead of writing our own route search.
- Haversine formula: this is a standard formula that was used in geo.js and CameraService to measure distances on Earth. The list view's degToRad/calculateDistance functions are reused from Ayushman Chaturvedi on dev.to which is credited in the code.
- Our own code reuse: RouteService reuses CameraRepository.findInArea to get cameras near each route. Cameras Near Me reuses the same method with a box around its user. Report a camera copied the Recent Trips repository/service/controller structure and reuses CameraRepository.findById to check the camera exists. New services and controllers followed the structure of the existing camera files to keep code consistent.

# Agreement minutes with the GTA

**- Nov 20:** Primary feature for the final sprint. Show the distances to nearby cameras so we have a feature that is directly useful to the user.
**- Nov 30 :** Deliverable 04 lost points because dummy data showed the same camera count on every path. The professor requires an additional secondary feature.
**- Dec 1:** Confirmed with professor that an AI feature is not required. The team chose fewest camera route as the secondary feature.

# Takeaways from UX design, software design and implementation

## 1. Map and list view

<img width="944" height="493" alt="Map and list view SS" src="https://github.com/user-attachments/assets/fc5531b6-f144-4d15-9d9b-b1910ea9c4f1" />

## 2. Cameras Near Me

<img width="721" height="483" alt="Cameras near me filter SS" src="https://github.com/user-attachments/assets/45cbee35-1c6d-4b60-9772-482f036d2a22" />

## 3. Fewest Camera Route

<img width="406" height="442" alt="Fewest camera route GMU SS" src="https://github.com/user-attachments/assets/ed966e6b-aeb9-41be-83de-53306311a088" />

<img width="356" height="443" alt="Fewest camer route DullesAirport SS" src="https://github.com/user-attachments/assets/960a4652-e414-4729-9dbf-68697277d1cd" />

## 4. Report a camera

<img width="619" height="441" alt="Reporting a camera SS" src="https://github.com/user-attachments/assets/8808c6d6-3cf8-446c-9ac8-f2c595b507b5" />

# Problems caught during design
1. The map could not show every camera. The data has about 145,0000 cameras. While designing the map we realized sending all of them could freeze the browser. We changed the design so the server only returns cameras inside the visible map area, with a limit on markers, and Cameras Near Me only searches a box around the user before calculating distances.
2. A box is not a road. Our first route design counted every camera inside each route's rectangle, so routes going through the same area got the same or wrong counts. Before coding the secondary feature, we changed the design to get the actual road path from OSRM and only count cameras within 50 m of that path. Now each route has its own camera count.

# What we learned
- Real data exposes problems fake data hides. Performance, missing values, and routes that look the same.
- Small, separate layers made it easy to add features. Fewest Camera Route only needed a new service method and could reuse the existing camera repository.
- Agreeing on scope with the GTA early could save us time when requirements change.
- It may not be sufficient to divide functionalities of the overarching feature design and only verify after the implementation phase, but to meet again after we each design our parts to avoid duplicating work that could've been reused in both functionalities.

# What's next 
- Let users type any address instead of picking from a fixed destination list. 
- Show the chosen route's line on the map, with the cameras along it highlighted.
- Hide or gray out cameras that many users reported as removed.
- Let look further in the list view go past 25 miles.
