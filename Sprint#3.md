# Eventual conectivity scenarios
## Register:

_Scenario:_
The user is registering, fills out the form and clicks "Register", but loses connection just before the request is sent.

_Strategy (System stimuli and responses):_
* Save the form locally until a connection is available and user is able to complete registration succesfully.
* Visual feedback: "Saving registration... You can try again once connection is restored."
* User can exit the app and once he again enters the registration step, the form will be loaded.
* The form is deleted once the user registers succesfully.
* The form is updated if the user tries registration again and changes information if the registration fails do to lack of connection

_Possible Antipatterns :_
* Not showing anything when the user presses register on the form while not having connection, this will cause the system to ramain stall since it cannot continue to the next screen but the user wont know why so it is effectivily a loss of functionality
* Allowing the user to continue from the step that checks if the email used has already been registered on the system if they dont have connection, this will allow the user to beleive that the email used is valid and if he recovers connection on the last step and presses register he will get an error saying that the email has been used already forcing them to go back multiple steps to change the email, thus having a bad user experience.
* Not saving any information from the form if there isnt connection will force the user to input his information again when retying, thus having a bad user experience

_Caching and retrieving strategy:_
* The registration flow retrieves universities for both student and tutors,majors for students and areas of expertise for tutors. We decided not to cache this information, since if the user doesnt have network connection he wont be able to pass this screen anyway since the email cant be checked to see if its already used, instead we just use a message and a block on this selection list so the user isnt able to select them if there isnt internet connection and he is aware as the reason why.
* In the same screen both for student and tutor when they press continue after filling the form, before going into the next screen there is a query to the backend to check if the used email has already been registered in the system, if the user doesnt have connection when he presses continue it will show an error saying that the form has been saved but that they can continue until they recover connection. The form will be saved locally using a local relational db.

_Storage type:_
* We will use a local database (Room for android) to store the registration forms

_Stored data type:_
* Strings from each field in the registration form

_Justification:_
Prevents data loss and improves user experience by preserving input so he doesnt have to input the information again once he ragains connection. Visual feedback keeps the user informed.

_Diagram:_
![DataBase TutorApp - Página 4(3)](https://github.com/user-attachments/assets/2d49b86a-e7cb-41d7-bd97-eaae94ddbbf2)


## Login

_Scenario:_
The user tries to log in without a connection.

_Strategy(System stimuli and responses):_
* Store encrypted credentials locally (last login session).
* If the user enters the app and hasnt log out he wont have to login, session is stored.
* Allow limited offline mode with access only to previously loaded features (such as viewing the home screen).
* If the user isnt logged in, show a clear message: “No connection. Please log in when the network is restored.”
* When the user logs out, session data is deleted
_Possible Antipatterns :_
* User tries to login without connection and it returns an connection error that the user cannot understand
* User tries to login without connection and app stays frozen since it cannot go to the next step, it doesnt show anything to the user (lost of functionality)

_Caching and retrieving strategy:_
* There isnt a caching strategy per se, the session is stored in local storage
* If there is a session stored locally the user will go directly into the main screen, retrieving session data from local storage (Show tutors)
* If there isnt a session stored locally and the user doesnt have connection, it will show a message stating that they need to wait till they regain connection

_Storage type:_
* We will use a local database (Room for android) to store the session data

_Stored data type:_
* Encrypted jwt with user data

_Justification:_
Enables limited offline functionality while maintaining security. Ensures a smoother experience for returning users and clearly communicates limitations caused by the lack of connectivity.

_Diagram:_
![DataBase TutorApp - Página 4(1)](https://github.com/user-attachments/assets/6762a3c1-1cf1-4c24-bf5a-0640beea549b)

## Student profile-03

_Scenario:_
The user tries to access student profile without connection

_Strategy(System stimuli and responses):_
* When user logs in profile information is retrieved and stored locally
* When the user access their profile their information is first retrieved from backend and if there isnt connection is retrieved locally
* Some information from the student profile is only shown with connection with the backed, specifically the pending reviews for booked sessions
* When there isnt connection a message will be shown on the pending reviews for booked sessions explaining that there isnt connection so they cant be shown
* Student profile info is updated locally when retrieved from backend

_Possible Antipatterns :_
* Student profile keeps loading if there isnt connection, making the user beleive there is an error with the app
* No message is shown for the pending reviews making the user beleive he has none

_Caching and retrieving strategy:_
* There isnt a caching strategy per se, the user profile info is stored in local storage
* When user logs in profile information is retrieved and stored locally
* When the user access their profile their information is first retrieved from backend and if there isnt connection is retrieved locally

_Storage type:_
* We will use a local database (Room for android) to store the user profile data

_Stored data type:_
* Strings for the information, profile picture is not stored

_Justification:_
Allows the user to check ther information even when there isnt connection, nevertheless we dont store pending reviews since there isnt anything that the user can do with this information and it will confuse them when they are unable to do a review

_Diagram:_
![DataBase TutorApp - Página 4(2)](https://github.com/user-attachments/assets/e606c31e-2cda-42f0-bf2e-37e70cfcc380)


## Home Page

_Scenario:_
The app tries to load user information (upcoming sessions, messages, suggestions), but there is no connection.

_Strategy:_
* Show cached data (last loaded information).
* Use a pull-to-refresh component to retry when the network is back.
* Visual indicators like "syncing" or "connection lost".


_Possible Antipatterns:_
* Showing a loading spinner indefinitely or preventing the user from interacting with the cached tutoring sessions while waiting for a connection that might not be restored soon.
* Repeatedly trying to connect in the background without user intervention when the connection is known to be down. This drains the battery and can incur unnecessary data costs. 

_Caching and retrieving strategy:_

When the application successfully fetches fresh data from the server (tutoring sessions), this data is saved locally on the device (in the cache).
The cache should always store the latest valid version of the received data.
When loading the home page, the application first attempts to fetch fresh data from the server. If the connection attempt fails (due to no network, timeout, etc.), the application immediately looks for and retrieves the last valid data saved in the local cache.

_Storage type:_
* We will use cache to store the recent tutoring sessions.

_Stored data type:_

* The tutoring sessions are stored as objects that mirror the information received from the API.

_Justification:_
Preserves a sense of continuity and avoids showing empty screens. Gives users the option to retry when desired and keeps them informed about the network state.

_Diagram:_

![image](https://github.com/user-attachments/assets/d993e0f2-7afe-42db-84b3-e9f0aa0b9786)


## Send notification

_Scenario:_
The user wants to send a notification to a tutor or student but loses connection before the request is sent.

_Strategy:_
* The system will attempt to send the notification in the background once the connection is restored.
* Visual feedback: "There was an error sending the notification. It was saved locally for later sending".
* As is not possible to retrieve the location of the university, the notification will be sent as "General".
* If the user exits the app and reopens it, the notification request will be automatically retried once connection is available.
* Once the notification is successfully sent, it will be removed from the retry queue.
* In case the user sends multiple notifications while offline, they will all be queued and sent once the connection is back.

_Possible Antipatterns:_
* Not showing any visual feedback when the user attempts to send a notification while offline, which can confuse the user and make them think that the system is not responding or that the notification was lost.
* Allowing the user to proceed with notification sending without informing them about the lack of connection, leaving them unsure if the action succeeded or failed when they regain connection.
* Storing multiple notifications locally but not providing any indication that the notification is waiting to be sent, causing the user to not know the action was queued.

_Caching and retrieving strategy:_
* Notifications are stored locally in a queue and will be sent once the connection is restored.
* Local storage is used to persist notifications in case the app is closed or the user exits the notification flow. Once the user has an internet connection, the notifications will be sent, ensuring the process continues smoothly.

_Storage type:_
* We will use the local cache to store the notifications while offline.

_Stored data type:_
* Notification details: title, message, place, deadline.

_Justification:_
Prevents loss of critical communications, enables tutors to continue working uninterrupted, and builds trust by confirming that the action will complete when possible.

_Diagram:_
![image](https://github.com/user-attachments/assets/bc97b9f4-28a8-463f-ad1d-4391998843d7)


## Booking a session

_Scenario:_
A student tries to book a tutoring session but loses connection just before confirming.

_Strategy:_
* Disable the confirm button if there is no stable connection.
* Cache the booking attempt and retry automatically later (if the slot is still available).
* Show message: "Attempting to confirm your session..."

_Justification:_
Avoids failed or duplicate bookings, improves user satisfaction by preserving the action, and handles retries smoothly in the background while keeping users informed.

_Possible Antipatterns:_

* Not disabling the confirm button when there is no connection, leading to multiple failed attempts and confusion.
* Showing an indefinite loading spinner without feedback, making the user think the app is stuck or malfunctioning.
* Allowing the user to think the booking was successful when it wasn't due to connection loss, causing frustration later when no session appears booked.
* Not informing the user that the booking was lost if another student booked the session first while offline.

_Caching and retrieving strategy:_

* When the student attempts to book the session, if there is no connection, the booking request (session ID, student ID, selected options) is stored locally in a queue.
* The app listens for network recovery events and, once the connection is restored, attempts to process pending bookings by submitting them to the backend.
* If the slot is no longer available when the retry happens, the booking attempt is marked as failed and the user is notified.

_Storage type:_

* We will use the local cache to store pending booking attempts.

_Stored data type:_

* Booking attempt details: session ID, student ID, booking timestamp, status (pending/sent/failed).

_Justification:_
Avoids failed or duplicate bookings, improves user satisfaction by preserving the action, and handles retries smoothly in the background while keeping users informed about the final status of their booking.

_Diagram:_
![imagen](https://github.com/user-attachments/assets/ce1ab3f8-fb13-4b3c-8a3e-26e005386f9b)


## Add tutoring session

_Scenario:_
A tutor adds availability but there are network issues.

_Strategy:_
* Save the change locally and sync later.
* Visually mark the slots as “pending synchronization”.
* Show a gentle warning: “Your changes will be saved once you’re online.”
* Send the data when the user is back online and notify the event.

_Possible Antipatterns:_

* Blocked app due to out of memory erros due to accumulation of pending data.
* Unclear behavior dut to not expected erros.
* Non-informative messages due to unexpected user behavior.

_Caching and retrieving strategy:_

* The tutoring session is posted always as is possible when the user has internet.
* If the user does not have connection, the data is stored locally since is not something that could happen frecuently and to prevent the lost of informaction.
* We are always monitoring the internet connections, if the user has internet again, the pendiend tuoring sessions will be posted.

_Storage type:_

Local storage.

_Stored data type:_

We are storing all the information needed to post de turing session:
- Datetime: String
- Tutor id: Int
- University: Int
- Subject: Int
- Price: Int

_Justification:_
Ensures no effort is lost due to network problems, and gives clear visual cues about the sync status. The soft warning keeps communication clear without interrupting the workflow.

_Diagram:_
![Copia de User submits a review (3)](https://github.com/user-attachments/assets/4833b046-ac6d-4555-8986-769f767d7285)

## Leave a review

_Scenario:_
The student leaves a review right after finishing a session, but there’s no connection.

_Strategy:_

* The review will be saved locally in case the user is offline and will be submitted once the connection is restored.
* Visual feedback: "There´s no connection. Your review was saved and will be sent automatically when you are back online."
* If the user exits the app and reopens it, the system will check for any unsent reviews and attempt to submit them once the connection is restored.
* Once the review is successfully sent, it will be removed from the local queue and the user will see a notification: "# Review sent"

_Possible Antipatterns:_

* Not showing any feedback when the user tries to submit a review offline, which can lead to confusion and the user thinking that the system has failed.
* Allowing the user to proceed with leaving a review without informing them about the lack of connection, resulting in no feedback when the action fails.
* Saving the review locally but not notifying the user about the pending submission, leaving them unaware that their review hasn't been submitted yet.

_Caching and retrieving strategy:_

* The review is saved locally in a queue when the user is offline. When the user regains connection, the system will attempt to send the review to the server.
* Local storage ensures that no review is lost, even if the user exits the app or the app crashes before the review is submitted.

_Storage type:_

* We will use local cache to store unsent reviews.

_Stored data type:_

* Review details: session ID, tutor ID, student ID, rating, comments, timestamp, status (pending/sent).

_Justification:_
This strategy prevents data loss and improves user experience by ensuring reviews are sent even when the user is offline. Visual feedback keeps the user informed of the system's status.

_Diagram:_
![image](https://github.com/user-attachments/assets/1175a6c9-77c7-437e-8efd-24eed3f4261f)


## See notifications

_Scenario:_
The user tries to view notifications but there is no connection.

_Strategy:_
* The system will attempt to load notifications from the cache if the connection is lost.
* Visual feedback: “No connection. Showing saved notifications”
* Automatically sync in the background once the network is recovered.

_Possible Antipatterns:_

* Not providing any feedback to the user when attempting to fetch notifications while offline, leading them to believe that no notifications exist or that the app is unresponsive.
* Allowing the user to continue navigating without informing them about the lack of internet connection, causing confusion when no notifications are loaded.
* Not caching the notifications, which would result in the user losing important updates while offline.

_Caching and retrieving strategy:_
* Notifications are cached the first time they are fetched with a connection.
* When the user loses connection, the cached notifications will be displayed, and once the connection is restored, new notifications will be fetched from the server.

_Storage type:_
* Shared preferences to store notifications while offline.

_Stored data type:_
* Notification details: message content, sender, timestamp, status (read/unread).

_Justification:_
Ensures users still have access to previous updates, reduces frustration by communicating clearly, and provides a seamless sync experience once online.

_Diagram:_
![image](https://github.com/user-attachments/assets/d90af63f-c6d0-4604-8dec-d8aa6a1db492)



## Review sessions
_Scenario:_
The student wants to see the tutoring sessions pending for review but loses connection before they can fetch them.

_Strategy (System stimuli and responses):_
* The system will attempt to load the sessions from the cache if the connection is lost.
* Once the connection is restored, the system will refresh the sessions list and show any sessions that were pending review.
* If no sessions are found in the cache, the user will be informed that no sessions are pending review due to the lack of connection.

_Possible Antipatterns:_

* Not providing any feedback when the user tries to fetch tutoring sessions while offline, which could lead the user to think there are no sessions to review or that the app is unresponsive.
* Not caching sessions, causing the user to lose track of sessions pending review if they are offline.
* Not informing the user about the pending review status, which may leave them confused about the system's state.

_Caching and retrieving strategy:_

* Sessions pending review are cached once they are fetched with a connection.
* If the user is offline, the cached sessions will be shown. Once the connection is restored, the system will attempt to refresh the list and fetch any new pending sessions.

_Storage type:_

Local database to store sessions pending review.

_Stored data type:_

* Session details: tutor name, course name, session date, review status (pending), student ID.

_Justification:_
This strategy ensures that the student can always access their pending reviews even while offline, improving the user experience. Feedback will keep the user informed on the status of the system.

_Diagram:_
![image](https://github.com/user-attachments/assets/d1ad6d06-7d0b-4a02-97c5-94d6cd7ac20e)


# Business Questions
* What universities and subjects have the highest demand for tutoring services? (Type 4)
* Which screens in the app do students spend the most time on? (Type 4)
* What's the subject with more subscriptions? (Type 2) 
* How much time does it take for a user to create a profile? (Type 1-Type 3) 
* How many users upload a profile picture? (Type 3)
* Which are the best rated tutors similar (course) to a tutor ? (Type 2) 

## Features
* Authentication (Login, Register, Logout)
* Publish a tutoring session
* Price recommendation for tutoring session (Smart feature)
* Show tutoring sessions
* Book a tutoring session
* Review a tutoring session
* Live tutoring session (Context aware)
* Student profile
* Tutor profile



## Storage

| what is saved?                           | why is it saved?                                                                                                                                         | where is it saved?                                   |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| User Credentials                        | Sensitive data required for start-up                                                                                                                    | hybrid. <br>**local**: SQL DB (Room) <br>**remote**: Backend (Postgres SQL) |
| Register form                           | In case user loses connection when it was already filled and couldn’t complete register process, this improves UX                                       | **local**: SQL DB (Room)                             |
| Universities/Majors/AOE's (Register)    | So the user can complete register form without connection                                                                                               | **local**: Cache                                     |
| Student profile info                    | So student can see their info and be able to log out being sure that he is in the correct account                                                       | hybrid. <br>**local**: SQL DB (Room) <br>**remote**: Backend (Postgres SQL) |
| Notifications to send                   | In case the user is offline, notifications are saved and sent when connection is restored                                                              | **local**: Cache                             |
| Session reviews                         | If the user loses connection while submitting a review, it will be retried later                                                                       | **local**: Cache                             |
| Notifications received                  | Allows the user to see past notifications even without connection                                                                                       | **local**: Cache                        |
| Tutoring sessions pending for review    | So the user can still access sessions that need a review when offline                                                                                   | **local**: Cache                             |
| Tutor profile info                    | So tutor can see their info and be able to log out being sure that he is in the correct account                                                       | hybrid. <br>**local**: SQL DB (Room) <br>**remote**: Backend (Postgres SQL) |
| Tutoring sessions pending to publish | We do not want to be sensitive if tries to publish a tutoring session, but has a bad connecition. That is why is stored locally to not lost any tutoring session and post it we the user has internet again                                                       | hybrid. <br>**local**: SQL DB (Room) <br>**remote**: Backend (Postgres SQL) |

# Multi-threading strategies
## Flutter
Flutter is a single-threaded framework, because of this we can't do any multi-threading strategies but regardless we can do some things to improve the performance of the application and avoid UI lag and freezes. Flutter provides us with 2 tools, **future**s with async await and the **isolate** method. The isolate method lets us spawn a different process with its own memory so it doesn't block the main execution loop, but it needs explicit communication with the main process to share its data since it has its own memory stack and heap. The future strategy is useful for processes that depend on the result of an external element, like a network request. When the future appears it tells the main loop to continue executing other code until it gets the result, when that happens the rest of the code after the async executes within the function containing the future.

The best use case for the isolate strategy is when our application needs to do a cpu intensive operation that might take a while and potentially block the main loop. But since our application doesn't have any cpu intensive operations we will use it in a network request. When we request the tutoring sessions information for our homescreen is very important to display this data as soon as possible so it can be a good idea to prioritize showing this.For the other network request we will use the future async await strategies.
![carbon](https://github.com/user-attachments/assets/669c735e-1170-47ef-bdbd-0fa571c64954)
In this snippet we can see how in the file tutoring_session_service.dart we use a function called _isolateEntryPoint that makes the network request and json decoding. This function is wrapped in the isolate so it is its own process and when its done it sends its output to the port that has the receiver.


## Kotlin

![WriteReviewViewModel kt (1)](https://github.com/user-attachments/assets/4757f933-bbdb-481a-9f2e-5f2fc0a0a606)

In this snippet we are coroutines so that the whole process of reading and sending review drafts is done without blocking the main UI thread, which is critical in Android to keep the interface fluid. 

Why coroutines and multithreading?

- Do not block the UI
- Database (dao.getAllDrafts(), dao.deleteDraft) are disk operations that can take a few seconds. If we were to do this on the main thread, the app would “freeze” while reading or writing.
- viewModelScope.launch { ... } starts a coroutine on the main thread (by default), but asynchronously. This way the UI can still respond.
- withContext(Dispatchers.IO) { ... } with a specialized I/O dispatcher (read/write files and DB, networking), we delegate those parts to an optimized thread pool.
- On return from the withContext block, the coroutine returns to the original dispatcher (UI), so that states can be safely updated.
- Although we process draft by draft sequentially, each step that could block (I/O disk, network) is either wrapped in withContext(IO) or is a suspend that does not stop the main thread.
- Once everything is done, you emit a single event with _sentCount.emit(sent). That emit won't block your UI thread either, because it's a SharedFlow inside a coroutine.

In short, without coroutines and Dispatchers.IO, we would do I/O and network on the main thread and the app would freeze the UI and might even crash.


# Caching strategies

## Kotlin

The current caching strategy for tutoring sessions relies on an in-memory LRUCache. When data is needed, the app checks this cache first. If the required sessions aren't present (or considered stale), and network connectivity allows, it fetches them from the API. This new data is then added to the LRUCache, possibly removing the least recently used items if the cache capacity is exceeded. The actual capacity is of 10 Tutoring Sessions. When offline, the app can only display sessions that happen to be currently stored in the LRUCache. 

## Flutter
We use the Cache on Network Response strategy for data such as universities, majors, and areas of expertise during the registration process. When the user has an internet connection, these catalogs are updated and stored locally. If there is no connection, the data is retrieved from the existing cache, allowing the user to complete the form without issues.
We also implement Deferred Upload (Background Sync) for critical operations like sending notifications or submitting reviews. When there is no internet connection, these actions are stored locally and automatically resent once the connection is restored.
Finally, to improve speed and ensure continuous access, we apply an Offline-First Access strategy in areas such as the student's profile, notifications, and tutoring sessions pending review. The app always loads local data first and updates it in the background when an internet connection becomes available.
# Local storage strategies
* Local SQL Database (Room):
We use a local relational database to persist critical user data like registration forms, user credentials, student profiles, and pending actions (like notifications and reviews). This ensures data survival across app restarts and when offline.
* Shared Preferences (Key-Value Storage):
For lightweight data like tokens or flags (e.g., whether the user has seen the onboarding screen), we use Shared Preferences, which is quick and efficient for small, simple data.
* Cache Files (Temporary Storage):
We cache non-critical data such as universities, majors, and areas of expertise for registration. This allows fast access and offline usability but can be refreshed automatically when the network is available.
* Background Task Queue (Local Queue):
Actions like sending notifications or submitting reviews are stored locally in a queue when offline. Once the device detects a connection, these actions are processed and synced with the server in the background
# Ethical video
https://www.youtube.com/watch?v=YGRavQRhq0E
