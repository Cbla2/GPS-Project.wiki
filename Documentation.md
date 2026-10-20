**Deliverable 01**

To-do:

- In Document

  - System Overview – Sketch

  - Rationale for building the system – After

  - Minimum Viable Product (MVP) Management

  - For highest priority feature: Each team member must provide their own user story and later the team must relate them to the feature 

  - Finalize contributions

- In GitHub

  - Use case diagram in Wiki

  - 1 more issue/feature + sub-issue/user story (Total 4)

  - Combined sub-issue/user story for highest priority feature

  - Give user stories of highest priority feature functionalities to implement 

  - Allocate team members and functionalities to sprints

  - Indicate progress by completing stories on your issues (label the state)

---
## **System Overview**
Our GPS app is a navigation system that uses Flock camera data and US map data to locate the user or a location entered by the customer, whether they are traveling or just checking an area for cameras. Our app will also have features that make it easier for customers to find cameras and choose routes with fewer cameras.

We will also work closely with our customers to keep the camera data up to date by allowing them to add or report cameras. This way, customers can contribute to the app while also benefiting from the information provided by other users.

---

**Sketch**

<a href="https://ibb.co/tpthk2K7"><img src="https://i.ibb.co/1G5nhXQD/sketch.png" alt="sketch" border="0"></a>

---

**Rationale for building the system**

*Before* 

**Motivation:** The number of flock cameras is increasing with little public notice. Our goal is to give users transparency on who's collecting their data and offer a method to protect their privacy. 

**Solution:** To do this, we will augment a basic navigation system, applying ALPR cam data sourced from OpenStreetMap to the functionalities of real time alerts, community reporting, and map markers found in apps such as Waze.

**Similar Products:**

|  | Uses | Pros | Shortcomings |
| --- | :--- | --- | --- |
| DeFlock | Web map of ALPR cams, crowdsourced and stored in OpenStreetMap | Community maintained camera dataset.  | No navigation functionality. No routing, no alerts, or way to track cameras while driving.  |
| Waze | Navigation with alerts for police, speed cameras, and red-light cameras.  | Real time alerts while driving.Has community reporting. | Does not track Flock cameras. |
*After* **

(Be sure to have a before and after section to explain how user stories guided your rationale. As a result, your rationale will be the value of each feature)

---

---

**Methodology Used**

We came up with the requirements by brainstorming how the practices of other similar products could be applicable to our unique motivations. We then evaluated requirements based on the value they’d bring to the users by creating user stories. 
# *Focusing on* *core* *agile values*


|  | Feature Driven | User Stories | Using Sprints |
| --- | --- | --- | --- |
| Individuals and interactions over processes and tools | >Smaller components to review and discuss | >Integrate stakeholders with the design process | >Sustainable pace >Paired programming>Scrum meetings |
| Working software over comprehensive documentation | >Design/build by feature as opposed to by system | >Helps define features and functionalities  | >Potentially Shippable Product Increment |
| Customer collaboration over contract negotiation | >Feature produce client-valued function | >Characterizing stakeholders | >Customer approval of small releases |
| Responding to change over following a plan | >Overall model has more shape than content>Model appended during feature design | >Indicating priority>User stories may evolve or increase | >Continuous integration>Small releases>Sprint backlog |
---

---

**Requirements Engineering as Addressing User Needs**

Team 1

**1. Camera Location and Best Route:** Show where Flock cameras are located on the map, including along the user's route. Give users the option to choose the easiest route with fewer Flock cameras while considering distance and travel time.

**Target:** People who are curious about Flock cameras and drivers who are interested in avoiding them.

**Importance to the Customer:** It helps people who want to avoid Flock cameras by giving them the option to choose a route with fewer cameras.

**highest priority feature**

This is our best feature because we will be using data from a website that shows where Flock cameras are in an area, but it doesn't show users how to avoid them. Our app will make it easier for users to find a route with fewer cameras without spending minutes or even hours trying to figure it out themselves. This way, users can focus more on the road instead of worrying about avoiding cameras.

Bitiya Moges

User story: My route has a path that is too time-consuming to not be worth avoiding every single Flock camera. The normal route that doesn’t take Flock cameras could take 5 minutes, while the route that avoids them could take 20 minutes.

Caroline Barfield User story:

Before: A user wants to avoid flock camera on their drive to GMU. They keep DeFlock open on one tab and Google Maps in another to compare them street by street. This can take a long time and can still miss cameras. 

After: The user enters the campus address and the app shows the cameras and route around them in one area. Planning the drive this way will be quicker than manually checking every route using DeFlock and Google Maps.

See Team 6

Jaeden Farquhar

**2. Add or Report Camera:** Allow users to add or report a camera that is missing or in the wrong location.

**Target:** People who are interested in adding or reporting Flock cameras.

**Importance to the Customer:** It creates a platform where users can help keep Flock camera locations up to date, making our information more accurate for customers.

User story: 

I have an issue with newly installed Flock cameras that are not showing on the map, and they keep coming across them. I also take longer routes because a camera is incorrectly marked on the map when it is not actually there. 

This is why we are adding a feature that allows users to report new cameras or incorrect camera locations. The app will have a button where users can submit a report. It will also show a pop-up asking users to verify whether a camera is still there or not. This will help keep our camera information up to date and prevent users from taking longer routes because of incorrect information. 

Team 3

**3. Search Area:** Users can search for an area and see where the nearest Flock cameras are.

**Target:** Residents or people who are planning to move to that area.

**Importance to the Customer:** It provides transparency for the community and makes it easier for people to raise concerns or speak out against surveillance cameras.

Team 4

**4. Current Location:** Show where the user is currently located and how far the cameras are from them.

**Target:** Anyone who wants to know where the nearest Flock cameras are and how far they are from their current location.

**Importance to the Customer:** It helps people become more aware of cameras around them and how close they are, without having to search for their location manually.

Team 5

**5.** **Approach/alerts:**

**Target**: Drivers are notified when they approach a flock camera.

Importance to the customer: similar to when Apple Maps or Google Maps notifies users of speed checks, the application can alert a user of a flock camera. Drivers can't watch the map while driving.

---

Team 6

---

**6. Adjustable** **slider:**

---

**Target:** A slider that would sacrifice going through some Flock cameras and how fast the user wants to arrive at their destination.

---

**Importance to the Customer:** It is important since it could get annoying when the routing takes a “worst case scenario” to the extreme when you could have arrived at your destination 15 minutes earlier if the user had passed a single Flock Camera. Having an adjustable slider for the importance of saving time by sacrificing passing some Flock cameras could be beneficial for the user.


---

**Minimum Viable Product (MVP) Project Management**

---

---

**Contributions** 

**Bitiya**

**Requirements Engineering:** Features 1–4. User stories were done by each team member.

- Feature 1 User Story: Caroline

- Feature 2 User Story: Mia

- Feature 3 User Story: Bitiya

- Feature 4 User Story: Jaeden

- Feature 5 User Story:

**System Overview:** Written description only, not the sketch part.

**Mia**

- Feature 2 + User story (GitHub)

- Methodology Used

- Rationale for building the system, solution

**Caroline**

- Feature 1 + and user story (GitHub).

- Rationale for building the system and solution.

**Jaeden**

- Feature 4 + User story for Feature 1 (GitHub)

- Sketch