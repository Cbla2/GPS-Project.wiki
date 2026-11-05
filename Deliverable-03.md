Current project link, since it's currently broken (it's not able to link to the repo for some reason): https://github.com/users/jfarquh/projects/8

## Challenges

- Showing our camera markers on the map. Google Maps doesn't let us add clickable markers or link them to our pages.

- Matching the storyboard. 

- Working on shared files.

- Readable styling.

- Node.js ended up being too much of a commitment, so we decided to use HTML and CSS since that was more familiar to everyone.

## Revised Use Case Diagram Sprint 1
<img width="1322" height="1602" alt="image" src="https://github.com/user-attachments/assets/b7144249-472b-4cd8-b089-4ba57b75878d" />

## Changes from the original diagram (https://github.com/Cbla2/GPS-Project/wiki/Documentation)
It is a lot more organized, easier, and more in-depth to describe the flow, and there are new nodes that have been added, such as "view home page" and "view recent trips." Some things that were originally grouped in the original have been separated, like "set destination" being separated into "search for a destination" and "select destination" (As selecting a destination may not involve search input; i.e. selecting from recent trips). Additionally has new extends and includes relationships to reduce clutter as well as clarify relationships for GPS Service and Camera Data Service. 

The revised use case diagram connects to our camera map feature and its five functionailities. Page layout [#21](https://github.com/Cbla2/GPS-Project/issues/21) relates to viewing the home page, route options, and navigation menu. Camera Markers and Details [#22](https://github.com/Cbla2/GPS-Project/issues/22) relates to viewing the flock camera locations and selecting cameras to see more information. Home screen and search menu [#23](https://github.com/Cbla2/GPS-Project/issues/23) relates to searching for destinations,selecting a destination, and viewing recent trips. The driving screen [#24](https://github.com/Cbla2/GPS-Project/issues/24) relates to the starting navigation, viewing the chosen route, and displaying a flock camera warning. Shared style fixes [#25](https://github.com/Cbla2/GPS-Project/issues/25) supports the different screens by keeping the layout and text readable. These functionalities connect the use cases in our revised diagram to the pages we developed in Sprint 1.

## Relationships

## Implementation Summary

index.html: Home screen with camera map, clickable camera markers, Route 28 camera count, destination search, and recent trips.

camera.html: Details card for a tapped camera. Shows its operator, location, and data source.

route-menu.html: Route options show each route's travel time and camera count. Tapping the route opens the driving screen.

navigate.html: Driving screen showing the chosen route and "camera ahead" banner, with an End button back to the map.

menu.html: Navigation menu for saved trips, add or report a camera, and settings.

style.css: Colors, layout, and styling for all pages.

map.css: Styles for the camera map and camera details page.

## Features for Next Sprint:
We are planning on adding more pages, and it will focus on Camera Avoidance Routing, which includes these user stories:
- https://github.com/Cbla2/GPS-Project/issues/4
- https://github.com/Cbla2/GPS-Project/issues/8
- https://github.com/Cbla2/GPS-Project/issues/17
- https://github.com/Cbla2/GPS-Project/issues/19

Also, the buttons on menu.html do not currently do anything, so there will be pages made for "Saved Trips," "Add or report a camera," and "Settings." It will just be the pages and not any kind of backend work until a later sprint.