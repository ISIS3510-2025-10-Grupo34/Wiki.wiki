## TutorApp value proposal 
TutorApp delivers a streamlined, intelligent, and personalized academic support experience by connecting students with qualified tutors through an intuitive digital platform. By leveraging data-driven insights and robust user features, TutorApp enhances the efficiency and accessibility of private tutoring for both students and tutors. Our main feature is allow the students search for tutoring sessions filtering by tutor, university and/or aubjects in order to get specific and personalized results.

### For Students
TutorApp empowers students to take control of their learning by offering a personalized search engine that filters tutors based on university affiliation, subject expertise, and real-time availability. This ensures that learners are matched with the most relevant tutors for their academic needs. The platform provides a seamless session booking and secure payment system, enhancing convenience and usability. In-app ratings, reviews enable students to make informed choices, improving learning outcomes and overall satisfaction.

### For Tutors
TutorApp offers tutors a reliable and user-friendly interface to manage their workload, publish sessions, and engage with students. By retaining 90% of their session fees, tutors are fairly compensated, while the platform ensures visibility through advanced matching algorithms and notification systems. Access to real-time feedback and performance analytics helps tutors continuously improve and optimize their services, and also offers recommendations to improve their ratings based in others tutors comments.

### Business and Data-Driven Optimization
TutorApp integrates comprehensive analytics to monitor key user behaviors and platform performance. Through detailed business questions, the platform identifies:

* High-demand subjects and peak usage times
* Booking flow efficiency and potential friction points
* Ratings and review trends across subjects and universities
* Engagement patterns following tutor sessions

These insights inform feature development and user experience enhancements, ensuring that TutorApp remains a responsive and high-performing solution.

### Revenue Model
TutorApp generates revenue through a dual-stream approach:

1. A 10% commission on each tutoring session, maintaining affordability for students while supporting platform sustainability.

2. Targeted in-app advertising, utilizing Cost Per Click (CPC) and Cost Per Impression (CPM) models, ensuring non-intrusive monetization aligned with user interests.

By aligning personalized educational experiences with operational efficiency and data-driven insights, TutorApp provides measurable value to students, tutors, and stakeholders. The platform not only simplifies access to academic support but also fosters a trusted tool for peer-to-peer learning.

## Micro-optimization strategies in Kotlin

### LRUCache in student profile

**Implementation before MO**

![image](https://github.com/user-attachments/assets/cc8a569e-7568-4827-85e6-b8d047198d3e)

**Profiling before MO**

![image](https://github.com/user-attachments/assets/8cb59441-f7c0-450f-8ea3-843cf1ede359)

**Implementation with MO**

![image](https://github.com/user-attachments/assets/1e121b9f-3afe-445b-8cc1-f1892261fa24)

**Profiling with MO**

![image](https://github.com/user-attachments/assets/86f2d4b7-6bc1-4615-a36a-d9474ae0bb8b)

**Analysis**

In this context, the LRUCache is responsible for storing user profile information, including the user's profile picture. This means that every time a user profile is accessed, the cache is checked first to quickly retrieve the data if it is already available, avoiding unnecessary network or database calls. Since profile pictures can be relatively large objects compared to simple text data, the efficiency of the cache directly impacts both the speed of profile loading and the overall memory usage of the application.
With the original implementation, the cache may have suffered from inefficiencies, especially under concurrent access or when handling a large number of user profiles. This could lead to higher CPU usage, increased memory consumption, and potentially slower response times when accessing user profiles. The profiler data before the optimization reflected these issues, showing higher and more erratic CPU and memory usage, which could translate into slower profile loading and a less responsive user interface.
After applying the micro-optimization to the LRUCache, the performance improved noticeably. The optimized cache uses thread-safe data structures and atomic operations, which allow multiple threads to access and update the cache more efficiently. This is particularly important in scenarios where several parts of the app might request user profile data simultaneously, such as when displaying lists of users or when users rapidly switch between profiles. The improved cache management also ensures that memory is used more efficiently, preventing the cache from growing uncontrollably and reducing the risk of memory leaks, which is crucial when storing large objects like images.
The profiler results after the optimization show a clear reduction in both CPU and memory usage. This means that user profiles, including their pictures, are now loaded faster and with less impact on the device's resources. The app becomes more responsive, and the user experience is smoother, especially on devices with limited memory or when the app is under heavy use. Overall, optimizing the LRUCache in this context not only improves technical performance metrics but also has a direct positive effect on how quickly and smoothly users can interact with profile-related features in the app.

### Bitmap processing with IO dispatcher in student profile

**Implementation before MO**

![imagen](https://github.com/user-attachments/assets/c980dc20-3a7d-4318-93c7-9c8390d5b3f4)
![imagen](https://github.com/user-attachments/assets/44900093-eb19-4771-ac40-085c9efa6107)

**Profiling before MO**

![image](https://github.com/user-attachments/assets/55bd9b89-4093-4bfb-81c6-51965407c8e8)
![image](https://github.com/user-attachments/assets/7691eccc-e563-4c28-b392-a267e001d032)
![image](https://github.com/user-attachments/assets/f5f11fd5-f10b-4809-96e1-4923ec21d0c5)

**Implementation with MO**

![image](https://github.com/user-attachments/assets/e9cf7430-c100-44fa-8d60-8bc6b2d56aac)
![image](https://github.com/user-attachments/assets/06efd047-9f87-4c54-b702-0f268580fd98)


**Profiling with MO**
![image](https://github.com/user-attachments/assets/1b39ef79-cdc0-433b-b3e1-6643706a29dc)
![image](https://github.com/user-attachments/assets/2583d63b-866b-46f1-b8f3-3c9b0e917c79)
![image](https://github.com/user-attachments/assets/a6df51f9-4308-4c81-a4ca-0542f7b9a3a4)


**Analysis**

Before the optimization, the profiling data reveals that the application suffered from frequent and significant CPU spikes, especially during profile image loading and screen transitions. The Java heap memory usage was also quite high, peaking at 257 MB, and the total memory footprint was 165.9 MB. These metrics indicate that a substantial amount of work was being done on the main thread, most likely due to synchronous Base64 decoding and bitmap creation. This heavy main thread workload is further reflected in the GPU rendering data, where numerous tall orange and red bars indicate a high number of janky frames and slow UI rendering. The system trace confirms this, showing that the main thread and rendering threads were heavily loaded, with a large portion of the wall clock time consumed by the app’s main and render threads. As a result, users would experience visible UI lag and stutter, especially when switching profiles or loading images.

After implementing the optimization—moving image decoding to a background thread and leveraging Coil for image loading—the performance profile of the app improved dramatically. CPU usage became much smoother, with fewer and less pronounced spikes, and the baseline usage dropped, indicating that less work was being done on the main thread. Java heap memory usage dropped significantly to just 35 MB, and although the total memory footprint increased slightly to 183.1 MB, this is likely due to more efficient memory management and caching by Coil. The GPU rendering data now shows much shorter and less dense bars, with most frames rendered well below the 16ms threshold, resulting in a much smoother and more fluid UI experience. The system trace also improved, with the workload more evenly distributed across background threads and less time spent in the main and rendering threads. This confirms that image decoding and loading are now handled off the UI thread, freeing it up for smooth rendering and interaction.

In summary, the optimization led to a significant reduction in main thread workload, lower memory usage, and a dramatic improvement in UI smoothness. These changes are clearly visible in the profiler and translate directly into a faster, more responsive, and visually pleasant experience for users when viewing or switching profiles. This case demonstrates how targeted micro-optimizations in image handling can have a profound impact on overall app performance and user satisfaction.

### Reactive state optimization in show and filter tutoring sessions activities

Shift from using a mutableStateOf to a MutableStateFlow for handling the sessions list in ShowTutorsViewModel.

Code After:

![image](https://github.com/user-attachments/assets/7eb800ff-023e-4838-a047-06737f8e862b)

Code Before:

![image](https://github.com/user-attachments/assets/0d00f067-44b4-42d2-9559-610daa03db69)

In this case StateFlow was more efficient than mutableStateOf when dealing with the larger and frequently-updated collections of tutoring sessions. The principal change was the energy comsumption at the beginnning of the moment of loading the collection.

Energy consumption after:

![image](https://github.com/user-attachments/assets/a884e274-490d-4c5e-8b42-bc2b4195afda)

Energy consumption before:

![image](https://github.com/user-attachments/assets/dc19a644-12b2-428c-b6a8-0073d47d2842)

The switch to StateFlow led to a measurable reduction in battery usage (from 4,000,000 μAh to 500,000 μAh)

### Optimizations for tutor profile view

**Profiler result before applying the micro-optimizations**

For the flow starting from the tutor profile related to add tutoring session testing input validations, network gets and posts and eventual connectivity ssncearios these are the overview metrics:

Higher memory register: 191 MB

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/a6e2a87d-8648-4c78-a447-6aa02bb03a20" />

CPU: the highest regiter is around 10%

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/d432ad06-e5d6-4d8f-95d2-f26bfe1d1515" />

Battery: the highest usage is 1.150.000μa

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/188d1eb6-c9ba-4897-bea8-4e6816ebc4df" />

**Early return**

<img width="1029" alt="image" src="https://github.com/user-attachments/assets/a939193c-b12b-423f-acc5-cd50c05c5c8c" />

This changed allowed to decide faster in the UI if a dialog must be shown or not and definitely if was not displayed before this function should return true.

**Removed unused imports**

<img width="1329" alt="image" src="https://github.com/user-attachments/assets/566e2a33-fa21-412b-bb59-19bde0c22703" />

These imports were overloading the view with unnecessary resources.

**Prevent creating repetitive but equal objects**

<img width="1327" alt="image" src="https://github.com/user-attachments/assets/2285d4c5-c997-43ec-9baa-667bdc3f45ed" />

Now, all the colors are pointing to a single variable instead of being created everytime the same color is needed, this is important for memory optimization.

**Remember multiple used modfifiers**

<img width="1319" alt="image" src="https://github.com/user-attachments/assets/5ba21f33-ff63-48eb-b073-2f5fa6fbf75e" />

<img width="1335" alt="image" src="https://github.com/user-attachments/assets/3c2d8e2a-b4bf-408f-98d2-893807e8678d" />

In the context of TutorProfileHeader, which might contain a few IconButtons and could potentially recompose if, for example, currentUserInfo (which was passed to it) changes, remembering a shared iconButtonModifier is a sensible micro-optimization. It ensures that the styling part of those buttons doesn't contribute to unnecessary object churn during recompositions.

**Prevent duplicated calculations**

<img width="1312" alt="image" src="https://github.com/user-attachments/assets/9d256619-2864-4736-bc34-247292119233" />

<img width="1179" alt="image" src="https://github.com/user-attachments/assets/553481be-c33a-4a93-8a1a-345f22d28165" />

remember(key) { ... } acts as a memoization mechanism for calculations within your composables. It ensures that a calculation is only re-done if its direct dependencies (the keys) have changed.

**Profiler result after applying the micro-optimizations**

For the flow starting from the tutor profile related to add tutoring session testing input validations, network gets and posts and eventual connectivity ssncearios these are the overview metrics:

Higher memory register: 171.8 MB, a 10.58% reduction

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/4be94ee1-398c-4565-9cde-608f0d987b2b" />

CPU: the highest regiter is around 10%, no changes but still a good result

<img width="1792" alt="image" src="https://github.com/user-attachments/assets/008e8243-ccc1-4853-aa53-1d2910c4d111" />

Battery: the highest usage is 390.000μa, a 186.88% reduction

<img width="1798" alt="image" src="https://github.com/user-attachments/assets/a1274b8c-9df1-4840-b017-d9c145d26cea" />

### Optimizations for post tutoring session view

**Profiler result before applying the micro-optimizations**

For the flow starting from the tutor profile related to add tutoring session testing input validations, network gets and posts and eventual connectivity ssncearios these are the overview metrics:

Higher memory register: 191 MB

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/a6e2a87d-8648-4c78-a447-6aa02bb03a20" />

CPU: the highest regiter is around 10%

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/d432ad06-e5d6-4d8f-95d2-f26bfe1d1515" />

Battery: the highest usage is 1.150.000μa

<img width="1795" alt="image" src="https://github.com/user-attachments/assets/188d1eb6-c9ba-4897-bea8-4e6816ebc4df" />

**Removed unused imports**

<img width="1303" alt="image" src="https://github.com/user-attachments/assets/ac0e96cd-e04c-46bc-b80a-f76e2a187354" />

These imports were overloading the view with unnecessary resources.

**Use rememberSaveable instead of remember**

<img width="1317" alt="image" src="https://github.com/user-attachments/assets/afb67f6c-01ae-45d0-a5d6-eccba36c52a7" />

Its performance benefit comes from avoiding the cost of re-initializing and re-computing state that would otherwise be lost during these events. By restoring state efficiently, it makes the app feel faster and more responsive during these transitions, leading to a better user experience.

**Prevent creating repetitive but equal objects**

<img width="1317" alt="image" src="https://github.com/user-attachments/assets/3e873a0a-8a39-4178-a756-6fc2f200312e" />

Now, all the colors are pointing to a single variable instead of being created everytime the same color is needed, this is important for memory optimization.

**Remove unused resoruces**

<img width="1316" alt="image" src="https://github.com/user-attachments/assets/f1e4ec1f-b821-45a5-ba5c-467089f2e018" />

Delete not used resources is important to not occupy dead space in memory and leave it free for other important resources.

**Profiler result after applying the micro-optimizations**

For the flow starting from the tutor profile related to add tutoring session testing input validations, network gets and posts and eventual connectivity ssncearios these are the overview metrics:

Higher memory register: 171.8 MB, a 10.58% reduction

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/4be94ee1-398c-4565-9cde-608f0d987b2b" />

CPU: the highest regiter is around 10%, no changes but still a good result

<img width="1792" alt="image" src="https://github.com/user-attachments/assets/008e8243-ccc1-4853-aa53-1d2910c4d111" />

Battery: the highest usage is 390.000μa, a 186.88% reduction

<img width="1798" alt="image" src="https://github.com/user-attachments/assets/a1274b8c-9df1-4840-b017-d9c145d26cea" />

### Optimizations for write review view

**Profiler result before applying the micro-optimizations**

Testing input validations, network gets and posts and eventual connectivity scencearios these are the overview metrics:

Higher memory register: 179.1 MB

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/1ffe1ec1-570b-4256-a385-9fa7df0af08e" />

CPU: the highest regiter is around 10%

<img width="1797" alt="image" src="https://github.com/user-attachments/assets/5e0e4348-5caa-4ae6-b764-6f22e99c1f43" />

Battery: the highest usage is 1.052.000μa

<img width="1799" alt="image" src="https://github.com/user-attachments/assets/d1a7e53e-931e-43ac-93b5-231a7c8dea70" />

**Removed unused imports**

<img width="1317" alt="image" src="https://github.com/user-attachments/assets/be097493-57f7-499a-b756-de30ac30f169" />

These imports were overloading the view with unnecessary resources and may affect the load time and memory space negatively.

**Use mutableIntStateOf instead of mutableStateOf**

<img width="1316" alt="image" src="https://github.com/user-attachments/assets/20d9b9c7-2402-48d0-b446-9e9b62bc6621" />

the rating changes whenever the user taps a star. While this isn't extremely high frequency, it's an interaction that directly updates state. Using mutableIntStateOf ensures this update is as lightweight as possible by avoiding the unnecessary creation of Integer wrapper objects.

**Profiler result after applying the micro-optimizations**

Testing input validations, network gets and posts and eventual connectivity scencearios these are the overview metrics:

Higher memory register: 179 MB, a 0.05% reduction

<img width="1799" alt="image" src="https://github.com/user-attachments/assets/74f8b60e-94a1-47f3-99fd-059da6b607d8" />

CPU: the highest regiter is around 10%, no changes but still a good result

<img width="1800" alt="image" src="https://github.com/user-attachments/assets/72dc6be6-3cac-4638-a28a-6b3a1086b6e2" />

Battery: the highest usage is 765.000μa, a 31.59% reduction

<img width="1793" alt="image" src="https://github.com/user-attachments/assets/7aad4bf7-7158-45ef-bbc8-fd4675b61015" />

### Optimizations for all the app

<img width="1327" alt="image" src="https://github.com/user-attachments/assets/584899b0-343e-4e1e-8980-6bfbca82e9de" />

Remove unsued resources in the res folder contributes to reduce the APK size and faster build times.

<img width="941" alt="image" src="https://github.com/user-attachments/assets/3dd36cff-f0e4-49e4-a159-6a817affe779" />

## Micro-optimizations in Flutter
### Optimizations for calendar screen
In this scenario we open the calendar screen from the student home screen. After looking at the profiling tool we can see it is taking the CPU 3 seconds from the time we click the button to the time it is finished rendering. A major culprit of this is the I/O and CPU intensive task of retrieving the appointment data and doing the json decoding. In the first snippets before the optimization these are being done in the main Flutter thread.
![image](https://github.com/user-attachments/assets/e9485ee4-e90e-450e-b31a-3fea584011d0)

![image](https://github.com/user-attachments/assets/37ad7387-d743-4b4c-bd15-d3f6501a2832)
![image](https://github.com/user-attachments/assets/25084719-5842-4af9-82c4-f4d6527669dc)

To improve this performance the compute method was used to create an isolate that is in charge of the network and decoding operations, after doing this we found an improvement of approximately 10 times less CPU time.
![image](https://github.com/user-attachments/assets/fe20dbdd-924a-4d3f-b799-00bebbaef851)
![image](https://github.com/user-attachments/assets/9fc46908-205d-470d-85ef-0a74f802e9b8)
![image](https://github.com/user-attachments/assets/f2249069-6af8-48f3-a3b5-27166a186491)

### Optimizations for student home profile
From the Student Home Page, a pagination system was implemented for loading tutoring sessions. Instead of fetching all sessions at once, they are now loaded page by page, and only the two most recently viewed pages are cached using the LRUCache library. This optimization aims to reduce the application's memory usage, as the previous approach downloaded all sessions at once, leading to unnecessary memory consumption.

Below, a comparison of memory usage before the change is shown, along with the corresponding code implementation.
![imagen](https://github.com/user-attachments/assets/d9d4869c-8358-4506-8d82-b7aa846af685)
![imagen](htt
![ss1](https://github.com/user-attachments/assets/0d2991c3-a012-45c5-8ba6-721a11e5076c)
ps://github.com/user-attachments/assets/5711a393-8f60-4b1c-b523-44903727586b)

![ss2](https://github.c
![ss3](https://github.com/user-attachments/assets/a3eb2819-9cde-43c7-b686-a1525a25b478)
om/user-attachments/assets/6a29565d-4993-4e4d-a219-afdbcccdaf4e)

Next, we present how the new pagination system works and how the last two consulted pages are cached, including their respective memory usage statistics.

![imagen](https://github.com/user-attachments/assets/889bd426-e736-432c-8b0c-d8aaebca9ea3)
![imagen](https://github
![ss4](https://github.com/user-attachments/assets/7285cb76-f62d-41d3-843a-cd2639c62dbc)
.com/user-attachments/assets/2aad38bf-b6f9-4e91-8fe9-73b5beb8c0c4)

As shown, the system went from managing 536 tutoring session instances with a total memory usage of 25.1 KB, to just 10 instances for the current page, using only 0.5 KB of memory.

Regarding the LRUCache, it increased from storing 4 instances totaling 0.1 KB to 5 instances with a total size of 0.2 KB.

This change significantly reduced memory usage, especially since the previous memory consumption was directly proportional to the total number of tutoring sessions in the database. Therefore, if more sessions were present, the implemented optimization would have resulted in an even greater reduction in the application's memory consumption.

## Features
### Past features 

**Sprint 2**

* Authentication (Login, Register, Logout)
* Publish a tutoring session
* Price recommendation for tutoring session 
* Show tutoring sessions
* Review a tutoring session
* Send notifications

**Sprint 3**

* Student profile
* Tutor profile
* See notifications
* See reviews and rating
* Get recommendations to get a better rating based on similar tutoring sessions comments
* See tutoring sessions pending to review

### New features
#### For a tutor, sessions students have booked with him

* Local storage and Eventual Connectivity strategy: 

For robust offline access and a faster initial display, the Booked Sessions feature integrates a local storage strategy using the Room persistence library. We would define a BookedSessionEntity to represent the structured data of a booked session, including details like student information, course, date, time, and status. A corresponding DAO (Data Access Object) would provide suspend functions to insert, update, and query these entities (e.g., getUpcomingBookedSessionsByTutorId(tutorId): Flow<List<BookedSessionEntity>>). When session data is fetched from the network, it's simultaneously persisted into the Room database. The UI then observes a Flow from Room, making the local database the primary source of truth for displaying sessions. This allows tutors to view their previously synced booked sessions even when offline and ensures data persistence across app restarts.

* Caching strategy 

Our caching strategy for the Booked Sessions screen primarily focuses on an in-memory cache within the BookedSessionsViewModel and leverages HTTP caching via Retrofit/OkHttp. The ViewModel holds the list of fetched booked sessions (e.g., in a StateFlow<List<BookedSession>>). When the screen is first loaded or refreshed, the ViewModel requests data from a repository. This repository, in turn, makes a network call. If the server provides appropriate cache-control headers (like ETag or Last-Modified), OkHttp can cache responses and avoid re-downloading unchanged data on subsequent requests, serving it directly from its disk cache. The ViewModel's StateFlow then serves as an in-memory cache for the UI for the duration the screen is active, preventing redundant processing if the UI recomposes for other reasons and ensuring quick access to already loaded data.

* Multithreading

The multithreading and concurrency approach for the Booked Sessions feature is managed using Kotlin Coroutines to ensure the UI remains responsive. All network operations (fetching booked sessions via Retrofit) and database interactions (reading from or writing to Room) are performed on background threads. This is achieved by launching coroutines within viewModelScope in the BookedSessionsViewModel and utilizing Dispatchers.IO for these blocking I/O-bound tasks. Retrofit's suspend functions and Room's suspend functions or Flow-based queries inherently handle execution on appropriate background threads. The results (e.g., a List<BookedSession>) are then posted to a StateFlow in the ViewModel, which is collected by the Jetpack Compose UI on Dispatchers.Main, ensuring that UI updates are thread-safe and the user experience is smooth without any jank caused by long-running tasks on the main thread.

* EV Diagram

<img width="517" alt="image" src="https://github.com/user-attachments/assets/3113ce3b-48a6-420e-8ce6-9bc210e9ce17" />

#### Book a tutoring session

Eventual Connectivity Strategy:

The primary booking action (marking the session as booked in the backend) is an online-only operation as per your description. When the student taps the "Book" button: The app first checks for active internet connectivity.
If Offline: The button click will not proceed with the booking API call. Ideally, it would provide feedback to the user (e.g., a Toast message "No internet connection. Please connect to book.") rather than "doing nothing" silently, as that can be confusing. The button might appear disabled if connectivity is known to be absent when the list view is rendered. If Online: The app proceeds to make the API call.

* Caching strategy 

The list of available tutoring sessions is the primary candidate for caching. This would involve the ViewModel hold the currently displayed list in a StateFlow or LiveData, sourced from Room. This provides quick access for UI recomposition.

* Multithreading

Performing the network API call to the backend to book the session (e.g., using Retrofit with suspend functions). This is launched within a viewModelScope or a custom coroutine scope.

* EV Diagram

<img width="509" alt="image" src="https://github.com/user-attachments/assets/94da0aac-5231-4856-b493-33c2abbd34c2" />

#### Calendar for booked sessions (Student)
* Eventual Connectivity strategy: 

The calendar feature implements a robust eventual connectivity system that handles intermittent network connections. The system uses Android's ConnectivityManager to monitor network availability and automatically updates the UI state accordingly. When offline, the calendar displays cached session data with a visual indicator showing that the data might be stale. The feature includes automatic retry mechanisms and connection pool management to handle network transitions smoothly. The flow for eventual connectivity is this: The user tries to access the calendar, if there is internet connection, a request is sent to the backend and it brings the booked sessions for the user, it proceeds to store them it on LRUCache object, this way if the user loses connection while on the app he can still see his booked sessions, it also saves them on local storage db room, this way the user can exit the app have offline access to his calendar of booked sessions. If the user tries to access the calendar and there isnt internet connection the app checks the cache, if there is it uses it but if there isnt anything on cache it will request the data from the local db (cache updates local db and viceversa), if there isnt data in the local db either then the user will se a verbose message explaining he needs to regain connection to see his booked sessions.

* Caching strategy 

The calendar feature implements an in-memory LRU cache system specifically for session data. The cache stores session information by date, allowing for quick access to sessions for specific days. The cache is automatically updated when new data is fetched from the server, and it's used to display session counts and availability in the calendar grid. The system includes visual indicators showing the intensity of sessions per day based on the cached data.
* Local Storage 

The calendar feature implements local persistence using Room Database with a dedicated BookedSessionCalendarEntity and its corresponding DAO. The system maintains a mapping layer between Room entities and domain models (BookedSession). Data is automatically persisted when fetched from the server, and the calendar uses this local storage as the primary data source when offline. The database is optimized for quick date-based queries and session filtering.

* Multithreading (Kotlin)

The calendar feature implements a sophisticated multithreading strategy using Kotlin Coroutines. Database operations are executed on Dispatchers.IO to prevent blocking the main thread, while UI updates are performed on the main thread using StateFlow. The feature implements a layered loading pattern where data is first loaded from the local database, then updated from the server if network is available. This approach ensures smooth calendar navigation and session display regardless of network conditions.

* EV Diagram
![DataBase TutorApp - Página 4(4)](https://github.com/user-attachments/assets/8e2d9219-eebd-4eac-946c-0d479cc70c41)

#### Gamification for progress in the app (Student)
* Eventual Connectivity strategy: 

The system embraces an eventual consistency model to accommodate users in offline conditions. When actions that would typically generate gamification updates—such as booking tutoring sessions or completing reviews—occur without internet access, they are not discarded. Instead, these updates are stored locally using Room and added to a retry queue. The application continually monitors network status, and once connectivity is restored, it automatically attempts to synchronize the queued updates with the backend. Users can also define a deadline (e.g., a specific time) after which the system will stop retrying. This strategy ensures data consistency while offering a seamless offline experience.

* Caching strategy 

To improve responsiveness and reduce unnecessary API calls, the gamification module includes an in-memory LRU (Least Recently Used) cache. This cache stores frequently accessed data such as the user’s gamification profile or leaderboard information. By doing so, the app avoids repeatedly querying the backend for the same data, thereby improving load times and conserving bandwidth. The LRU mechanism intelligently retains the most relevant data while discarding less-used items, ensuring optimal memory usage.


* Multithreading (Kotlin)

The system makes extensive use of Kotlin coroutines and coroutine dispatchers to manage concurrency safely and efficiently. Time-consuming operations such as database access and network communication are dispatched using Dispatchers.IO, preventing them from blocking the UI thread. UI-related updates and feedback messages, like snackbar alerts, are handled on Dispatchers.Main to ensure smooth rendering and user interaction. The architecture also leaves room for Dispatchers.Default to be employed for potential future tasks such as complex achievement rule evaluations. This multithreaded design guarantees responsiveness and stability throughout the app’s lifecycle.

* EV Diagram
<img src="https://github.com/user-attachments/assets/3a7bdff6-de19-4615-b4ff-0d0ea45a3df4" width="600"/>

#### A student can subscribe to a course

* Eventual Connectivity strategy: 
For this feature we employed a user-initiated retry mechanism for handling connectivity issues during the course subscription process. That works doing the following steps:

 1.   Initial Check: Before attempting to subscribe, the subscribe_course_screen.dart checks for an active internet connection using NetworkUtils.hasInternetConnection(). If no connection is detected, it displays an error message and allows the user to retry.
 2.   Service Level Attempt: If a connection is present, the SubscriptionService attempts the subscribeToCourse API call once. If this call fails due to a network-related issue (e.g., SocketException), an error is thrown.
 3.   Controller & UI Response: This error propagates to the SubscribeCourseController, which updates its state to an error condition. The UI (subscribe_course_screen.dart) observes this state and, if the error is identified as network-related, can again offer the user an option to retry the subscription.

* Local storage strategy:

Hive is the local storage solution used in this process, primarily to persist the user's progress while selecting a course and university for subscription. This is managed through the SubscribeProgressProvider, this provider is in charge of:

1.    Saving Progress: When a student selects a university or a course on the subscribe_course_screen.dart, the SubscribeCourseController calls methods like selectUniversity or selectCourse. These methods, in turn, use the SubscribeProgressProvider to save the selected university and course into a Hive box (_subscribeBox). This ensures that if the user navigates away or the app restarts, their selections are not lost.
2.    Restoring Progress: When the SubscribeCourseController initializes (_initController), it attempts to load any saved university and course selections from the SubscribeProgressProvider.
3.    Clearing Progress: Upon a successful subscription, the SubscribeCourseController calls _subscribeProgressProvider.clearSubscriptionProgress() to remove the saved selections from Hive.


* Multithreading (Dart)
This feature primarily leverages Dart's asynchronous programming model (async/await) to handle network operations without blocking the main UI thread.
Using network calls within SubscriptionService (e.g., subscribeToCourse, WorkspaceCourseAverageRating) and the methods in SubscribeCourseController that trigger these calls (e.g., submitSubscription, loadUniversities, _loadCourses) are marked async. This allows the application to remain responsive while waiting for network responses.

***

## Business Questions
### Past business questions

**Sprint 2**

* What universities and subjects have the highest demand for tutoring services? (Type 4)
* Which screens in the app do students spend the most time on? (Type 4)
* How much time does it take for a user to create a profile? (Type 1-Type 3)
* How many users upload a profile picture? (Type 3)

**Sprint 3**

* Which are the best rated tutors similar (course) to a tutor ? (Type 2)
* What is the average time required to load the tutor profiles? (Type 1)
* In what percentage of tutoring sessions booked does a student leave a review or a rating? (Type 2)
* How long does a user take to schedule a tutoring session? (Type 5)
* Which are the best-rated tutors? (Type 2)

### New business questions
* What's the average rating score by subject? (Type 2)
* What percentage of students book a session with a tutor 1 hour after a posted notification from the same tutor? (Type 3)
* What is the average response time of the app when applying tutoring filters (e.g., university, major)? (Type 1)
* How often does the app crash during the session booking flow? (Type 1)
* What is the average rating of tutors categorized by the university they belong to? (Type 4)
* Which times of day generate the highest volume of tutoring sessions posts across all universities? (Type 2)
* What is the average number of points earned per student per week, and how does it correlate with the number of sessions booked? (Type 4)
* What percentage of students book a sesión with a tutor after an hour of a posted notification from the same tutor? (Type 3)

## Ethics Video
* https://youtu.be/JeqoK1x43qM
***
