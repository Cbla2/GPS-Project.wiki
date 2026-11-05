# **Deliverable 01**

## **System Overview**
Our GPS app is a navigation system that uses Flock camera data and US map data to locate the user or a location entered by the customer, whether they are traveling or just checking an area for cameras. Our app will also have features that make it easier for customers to find cameras and choose routes with fewer cameras.

We will also work closely with our customers to keep the camera data up to date by allowing them to add or report cameras. This way, customers can contribute to the app while also benefiting from the information provided by other users.


<a href="https://ibb.co/tpthk2K7"><img src="https://i.ibb.co/1G5nhXQD/sketch.png" alt="sketch" border="0"></a>
---

## **Rationale for building the system**

*Before* 

**Motivation:** The number of flock cameras is increasing with little public notice. Our goal is to give users transparency on who's collecting their data and offer a method to protect their privacy. 

**Solution:** To do this, we will augment a basic navigation system, applying ALPR cam data sourced from OpenStreetMap to the functionalities of real time alerts, community reporting, and map markers found in apps such as Waze.

**Similar Products:**

|  | Uses | Pros | Shortcomings |
| --- | --- | --- | --- |
| DeFlock | Web map of ALPR cams, crowdsourced and stored in OpenStreetMap | Community maintained camera dataset.  | No navigation functionality. No routing, no alerts, or way to track cameras while driving.  |
| Waze | Navigation with alerts for police, speed cameras, and red-light cameras.  | Real time alerts while driving.Has community reporting. | Does not track Flock cameras. |

*After* 

User stories guided our rationale by illustrating what the user's motivation might be for using our product aside from our motivation for building the product. We outlined potential user values such as transparency, privacy, efficiency, customization, and convenience. Users may want to be aware of cameras and information about them, avoid cameras, arrive at their destination in a reasonable time frame, choose travel routes with different tradeoffs, and have an intuitive interface in doing so. 


## **Methodology Used**

We came up with the requirements by brainstorming how the practices of other similar products could be applicable to our unique motivations. We then evaluated requirements based on the value they’d bring to the users by creating user stories. #21
# *Focusing on* *core* *agile values*


|  | Feature Driven | User Stories | Using Sprints |
| --- | --- | --- | --- |
| Individuals and interactions over processes and tools | >Smaller components to review and discuss | >Integrate stakeholders with the design process | >Sustainable pace >Paired programming>Scrum meetings |
| Working software over comprehensive documentation | >Design/build by feature as opposed to by system | >Helps define features and functionalities  | >Potentially Shippable Product Increment |
| Customer collaboration over contract negotiation | >Feature produce client-valued function | >Characterizing stakeholders | >Customer approval of small releases |
| Responding to change over following a plan | >Overall model has more shape than content>Model appended during feature design | >Indicating priority>User stories may evolve or increase | >Continuous integration>Small releases>Sprint backlog |

## **Requirements Engineering as Addressing User Needs**

### **1. Camera Location and Best Route:** Show where Flock cameras are located on the map, including along the user's route. Give users the option to choose the easiest route with fewer Flock cameras while considering distance and travel time.

**Target:** People who are curious about Flock cameras and drivers who are interested in avoiding them.

**Importance to the Customer:** It helps people who want to avoid Flock cameras by giving them the option to choose a route with fewer cameras.

>***Highest priority feature**

This is our best feature because we will be using data from a website that shows where Flock cameras are in an area, but it doesn't show users how to avoid them. Our app will make it easier for users to find a route with fewer cameras without spending minutes or even hours trying to figure it out themselves. This way, users can focus more on the road instead of worrying about avoiding cameras.

**User story:** Jaeden Farquhar 

>**Before:** My route has a path that is too time-consuming to not be worth avoiding every single Flock camera. The normal route that doesn’t take Flock cameras could take 5 minutes, while the route that avoids them could take 20 minutes.

>**After:** The user can have the option to sacrifice passing some cameras for faster arrival.

**User Story:** Caroline Barfield

>**Before:** A user wants to avoid Flock cameras on their drive to GMU. They keep DeFlock open on one tab and Google Maps on another to compare them street by street. This can take a long time and can still miss cameras.

>**After:** The user enters the campus address, and the app shows the cameras and routes around them in one area. Planning the drive this way will be quicker than manually checking every route using DeFlock and Google Maps.

> See Team 6

**User Story:** Keerthi Ragyari

>Before: A user driving to GMU everyday wants to find a route with the least flock cameras. Using google maps and another website to see where the flock cameras are takes time. 

>After: The user opens the app entering GMU, and the app shows how many flock cameras and the different routes. It also shows how long each route will take. 

**User Story:** Mia McGlone

>**Before:** User can look through DeFlock maps to check the location of cameras before going on a trip but may forget while driving.

>**After:** The user opens the app and sees the map with a cursor representing their current location and symbols indicating the location of all Flock cameras within 5km. The map view shifts to follow them as they drive, so they can always see which cameras are nearby.

**User** **story:** Bitiya

> **Before:** As a driver, I feel uncomfortable knowing that Flock cameras are monitoring my movements. I recently found a website that shows many Flock camera locations, but checking it while driving would be distracting and unsafe. It is also difficult and time consuming to find the best route that avoids these cameras.

>**After:** When the user opens the app, it automatically detects their current location and asks them to enter a destination. The app then finds the best route with the fewest Flock cameras or avoids them completely if possible.

### **2. Add or Report Camera:** Allow users to add or report a camera that is missing or in the wrong location.

**Target:** People who are interested in adding or reporting Flock cameras.

**Importance to the Customer:** It creates a platform where users can help keep Flock camera locations up to date, making our information more accurate for customers.

**User story:** Bitiya Moges 

> I have an issue with newly installed Flock cameras that are not showing on the map, and they keep coming across them. I also take longer routes because a camera is incorrectly marked on the map when it is not actually there. 

> The app has a button where users can submit a report. It will also show a pop-up asking users to verify whether a camera is still there or not. This will help keep our camera information up to date and prevent users from taking longer routes because of incorrect information. 

_Team 3_

### **3. Search Area:** Users can search for an area and see where the nearest Flock cameras are.

**Target:** Residents or people who are planning to move to that area.

**Importance to the Customer:** It provides transparency for the community and makes it easier for people to raise concerns or speak out against surveillance cameras.

_Team 4_

### **4. Current Location:** Show where the user is currently located and how far the cameras are from them.

**Target:** Anyone who wants to know where the nearest Flock cameras are and how far they are from their current location.

**Importance to the Customer:** It helps people become more aware of cameras around them and how close they are, without having to search for their location manually.

_Team 5_

### **5.** **Approach/alerts:**

**Target**: Audio/vibration warning when nearing a camera.

**Importance to the customer:** Similar to when Apple Maps or Google Maps notifies users of speed checks, the application can alert a user of a flock camera.  Drivers can’t look at the map while driving.

**User story:** Keerthi Ragyari

>**Before:** A student driving to GMU everyday wants to know when they are near a flock camera. It is hard for them to remember where all the cameras are while driving. 

>**After:** The student opens the app before driving and when they arrive at GMU and they approach a flock camera, the app gives a vibration or audio alert. This lets the students know there is a flock camera nearby without having to keep checking their phone while driving.

_Team 6_

### **6. Adjustable** **slider:**

**Target:** A slider that would sacrifice going through some Flock cameras and how fast the user wants to arrive at their destination.

**Importance to the Customer:** It is important since it could get annoying when the routing takes a “worst case scenario” to the extreme when you could have arrived at your destination 15 minutes earlier if the user had passed a single Flock Camera. Having an adjustable slider for the importance of saving time by sacrificing passing some Flock cameras could be beneficial for the user.


## **Minimum** **Viable Product (MVP) Project Management**

**Task 1:** Set up repo, project board, and app skeleton.

**Task 2:** Collect camera data from OpenStreetMap (DeFlock) and load it into a map.

**Task 3:** Display map centered on the user’s current location.

**Task 4:** Render camera icons from the dataset.

**Task 5:** Destination search box.

**Task 6:** Implement routing that avoids cameras while tracking travel time.

**Task 7:** Display the route with its camera count and travel time.

**Task 8:** Unit tests for data loading and routing. UI tests for maps, icons, and searches.

**Task 9:** Bug fixes and demo preparations.

### **How this plan provides the MVP**

Tasks 2-4 lets users see cameras around them which covers the user story for camera location by collecting camera data from OpenStreetMap. Tasks 5-6 let the users get a lower camera route. Task 7 shows camera count and travel time so users can balance the two. Together, these tasks satisfy the user's story.	

### **How we prioritized**

Camera location and best routing are the highest priority because every feature depends on its camera data and map, which delivers the app’s core value on its own.
