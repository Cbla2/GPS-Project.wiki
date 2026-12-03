## Change log

* Requirements change: display map camera count before route is selected. Identified during implementation step. Accommodated in accordance with the first sequence diagram <a href="https://github.com/Cbla2/GPS-Project/wiki/Camera-Count-Subsystem-Diagrams"> here.

## Technology used

* Node.js
* Express
* SQLite
* npm
* JSON
* VSC

Design Patterns:
* Layered architecture (UI -> application -> persistence; reflected in Design Diagrams)
* Client-server architecture (HTTPS requests -> Node.js/Express server -> looks up data from the database -> returns as JSON object for display) 

## Contributions and Design Decisions
After setting up the server, Caroline assigned tasks:

* Mia: Camera count functionality (40% cameraController.js, 30% CameraRepository.js, 20% CameraServer.js, script in index.html)
* Caroline: Server setup, folder structure, and camera details diagram. 
* Keerthi: Camera ahead alert functionality: AlertService.js(100%), alertController.js(100%), updated app.js(15%), updated navigate.html(100%)
* Bitiya: I completed all my assigned tasks for the Routes feature, RouteService, RouteRepository, routeController, route-menu.html, and all 4 required diagrams.
* Jaeden: Recent trip functionality (100% tripController.js, 100%, TripRepository.js, 100% TripServer.js, script in index.html)

## Software Reuse

* Referenced Carolines coding structures to make my amendments in the Service files and referenced the camera.html script to figure out my index.html script. It was useful to narrow down how to familiarize myself with the new technology and it kept the code consistent. - Mia
* I reused Carolines CameraRepository.js and its findByRoute() to get cameras from existing SQLite database. I also used her CameraService.js and cameraController.js as a reference to help write my AlertService.js and alertController.js