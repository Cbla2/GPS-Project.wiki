# Changelog
Jaeden - Removed the "Add/Report Cameras" button in menu.html and relocated adding and reporting to camera.html. It felt more intuitive to put it in the menu that already detects a specific camera.

Bitiya - Added search and filter functionality to the nearby cameras list. Users can search by operator or manufacturer and filter by distance radius or known/unknown operators.

Caroline - Replaced the dummy camera list with real ALPR camera data from OpenStreetMap and changed the map to leaflet. Also added download.js and importCameras.js so anyone can rebuild the database.


# Technology used
* Node.js and Express 5: web server and REST API

* SQLite through better-sqlite3: cameras, trips, routes, destinations, and camera_reports tables, with a location index on cameras.
* Leaflet and OpenStreetMap map tiles: interactive map in the browser.
* OpenStreetMap Overpass API: source of the real ALPR camera data.
* OSRM public routing API: real driving route alternatives.
* Browser geolocation: the user's current location.
* HTML, CSS, and javacript(fetch API), JSO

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

# Software Reuse

- Express, better-sqlite3, Leaflet: open source libraries for the server, database access, and the map.
- OpenStreetMap data (Overpass API): we reused community mapped ALPR camera locations instead of entering cameras by hand.
- OSRM public demo server: we reused a existing routing engine to get real driving routes instead of writing our own route search.
- Haversine formula: this is a standard formula that was used in geo.js and CameraService to measure distances on Earth. The list view's degToRad/calculateDistance functions are reused from Ayushman Chaturvedi on dev.to which is credited in the code.
- Our own code reuse: RouteService reuses CameraRepository.findInArea to get cameras near each route. Cameras Near Me reuses the same method with a box around its user. Report a camera copied the Recent Trips repository/service/controller structure and reuses CameraRepository.findById to check the camera exists. New services and controllers followed the structure of the existing camera files to keep code consistent.

# Agreement minutes with the GTA

- Nov 20: Primary feature for the final sprint. Show the distances to nearby cameras so we have a feature that is directly useful to the user.
- Nov 30 : Deliverable 04 lost points because dummy data showed the same camera count on every path. The professor requires an additional secondary feature.
- Dec 1: Confirmed with professor that an AI feature is not required. The team chose fewest camera route as the secondary feature.

# Takeaways from UX design, software design and implementation
1. Map and list view:

2. Cameras Near Me:

3. Fewest Camera Route:

4. Report a camera: