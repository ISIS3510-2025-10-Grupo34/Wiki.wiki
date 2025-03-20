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
* **Tutor Profile**: Name, photo, university, ratings, reviews, areas of expertise, subjects they tutor, and a WhatsApp contact link.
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