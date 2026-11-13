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

*Caroline: Server setup, folder structure, and camera details diagram. 

## Software Reuse

* Referenced Carolines coding structures to make my amendments in the Service files and referenced the camera.html script to figure out my index.html script. It was useful to narrow down how to familiarize myself with the new technology and it kept the code consistent. - Mia