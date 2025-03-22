# Business questions implemented 
* Tutor Profile → What is the average time required to load the tutor profiles? (Type 1)
* Organize by Top-Rated Tutors → Which are the best-rated tutors? (Type 2)
* Fetch & Submit Reviews → In what percentage of tutoring sessions booked does a student leave a review or a rating? (Type 2)
* Tutoring Filters by University, Major, and Professor → Which is the less used filter? (Type 3)
* Tutor Recommendations Based on Semester & Major → What universities and subjects have the highest student demand for tutoring services? (Type 4)
* Beacon: Tutor Sends Location Notification to Users → At what times of the day are students most active in booking tutoring sessions? (Type 4)
* Tutor Profile & Tutoring Filters → How long does a user take to schedule a tutoring session? (Type 5)
* Tutor Profile & Tutoring Filters → Which points in the app do students spend the most time on? (Type 5)
# Functionalities 
### User Authentication & Profiles
* **User Authentication**: Registration and login.
* **Student Profile:** Name, photo, university, and preferred learning style (set during account creation).
* **Tutor Profile**: Name, photo, university, ratings, reviews, areas of expertise, subjects they tutor, and a WhatsApp contact.
### Tutor & Student Matching
* **Learning Style Selection**: Students can specify their preferred learning styles (included in account creation).
* **Tutor Recommendations:** Based on semester and major.
* **Top-Rated Tutors Sorting:** Organize tutors by highest ratings (Type 2 question).
* **Tutoring Filters:** Filter tutors by university, major, and professor.
### Tutoring Sessions & Pricing
* **Tutor Subject & Pricing Setup:** Tutors can create subjects they tutor, set an hourly rate, and receive suggested pricing.
* **Smart Pricing Recommendation:** The system suggests a competitive price for tutors.
### Reviews & Feedback
* **Fetch Reviews from Backend:** Retrieve tutor reviews from an external service.
* **Submit Tutor Reviews:** Allow students to submit reviews for tutors (external service).
### Advanced Features & Context Awareness
* **Location Feature:** Tutors can send notifications to students based on their nearest university location (context-aware).
* **ID Verification via Photo0**: Users must upload a university ID photo during registration (uses device sensors).

# Architecture: 
![image](https://github.com/user-attachments/assets/9bb5cfec-b420-40ad-b849-e8566f526b16)
# Analytics pipeline: 
![image](https://github.com/user-attachments/assets/c0d550b0-60ae-4e73-9b06-4a26d181f22f)

This analytics pipeline is designed to process and analyze data from a database containing information about Tutors, Students, Courses, and Reviews. The ETL (Extract, Transform, Load) process extracts data from different sources, cleans and structures it, and then loads it into a system suitable for analysis.

Although the Tutor ID is stored in the Course and Review tables, they are not directly linked to the Tutor in this pipeline. This is intentional because if we want to analyze Course performance or Review scores (such as calculating an average rating), we can do so independently of the Tutor. This allows for greater flexibility in the analysis, enabling insights at different levels.

Once the data is processed, the Analysis stage extracts meaningful insights. These insights are then used to generate Visualizations and Reports, helping stakeholders make informed decisions based on student performance, course quality, tutor effectiveness, and user feedback.
# Used patterns:

### MVC: 
Even though some classes are named under the viedModel paradigm, in practice they actually act like controllers, the views know the controllers they are connected to since they actually  call them directly when a component of the view triggers a business flow that needs information from the backend or other external services. The views fully dedicate to the display of the components of the UI and the navegation between screens. Controllers handle interactions between the components of the UI and the data models, when a component needs external data it passes the information needed from the view to do a request to the controller, the controller then does the necesary transformations to the data to create a data transfer object (model object) and calls the instance of the ApiService who handles the specific network and restful logic needed to make a request and to receive the response of the request. The repsonse of a request is handled by the API srvice who also contacts the model to create model objects who are then passed to the controller, the controller handles the object and transform it to give it to the view so the view can react to the action that trigerred the flow. This Architectural pattern is very useful for responsabilitie separation that improves modificability and reduces code complexity.

### DTO:
 The models work effectivily as DTOs, they are objects that are abstractions of both request and response objects thaat can be sent or received by the system, they are created to abstract the JSON objects that are sent and received by the system so modules who dont handle infrastructure implemantions are protected from this.

### Facade/API: 
The intricate business logic is completely wrapped in a facade, specifically in an API REST interface that prevents changes in implemation to affect the consumer (Android app). The way it works is that it exposes endpoints that follow a data contract so that the consumers only know the information needed to perform an operation and the information that is going to be produced as a result of the operation.

### Fabrics:
### Singleton: 
This pattern is used on the apiServie on the android apps, the way it works is that a single instance of the service exists on the whole program, this means every part of the system that uses the apiService uses the same object instead of creating a new one everytime is needed, this helps with memory and thread usage and that in our business case are sensitive resources, it also prevents inconsestencies that could be provoked by multiple objects handling network resources, and enforces consistent behavior
### Compose: 
Elements on the UI effectively work as the compose pattern, components are a set of elements of the UI that follow a heriarchy (multilevel parent-child relationships), the way it works is that child elements can only be accessed through their parent element to be modified, they also inherint their parents style charachteristics and behavior unless overiden on their declaration
