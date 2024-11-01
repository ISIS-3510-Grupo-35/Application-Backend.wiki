# Eventual Connectivity scenarios for UniPark
For the UniPark app, we designed connectivity solutions that address the challenges of intermittent and poor network conditions, as users may experience fluctuating connectivity on campus. Our goal was to ensure that the app remains usable even when connectivity is inconsistent, so users can rely on it to find parking spaces in real-time. It's important to note that the app also needs live feedback in order to work, which means that connectivity is a very big deal for us, however, we evaluated the following connectivity scenarios for the app:

### Connectivity Scenarios Managed

1. **Offline Mode**: When the app detects no network connection, it switches to offline mode. In this state, users can still view previously loaded parking data from the local cache, allowing them to make informed parking choices based on recent availability. However, they won't be able to reserve spots or receive real-time updates until the connection is restored.

2. **Intermittent Connectivity**: For situations where network connection is sporadic (e.g., as users move between buildings or underground areas), the app operates in a "sync-on-availability" mode. Data is queued locally, and the app periodically attempts to sync reservations or status updates with the backend when connectivity resumes. This allows users to initiate actions that the app will complete once a stable connection is detected.

3. **Low Bandwidth/Slow Network**: When users experience a slow network, the app prioritizes lightweight data requests, loading essential information (e.g., available spots, prices) while deferring non-critical updates like reviews. The interface will notify users with a loading indicator and delayed content messaging.

### Behavior and User Experience

- **Offline Mode Experience**: When users open the app with no internet, they see cached parking lot data. A notification alerts them that the data may be outdated, encouraging users to refresh the page when online. Essential actions, like making a reservation, are disabled with a tooltip explaining the need for internet access.

- **Intermittent Connectivity Experience**: Actions like making a reservation are displayed as "pending" with a small icon to indicate the action will complete once reconnected. If a user closes the app before syncing, the pending actions remain queued and complete when the app is reopened with connectivity.

- **Low Bandwidth Experience**: The app detects low network speed and adapts by loading essential data first, postponing larger content like images or reviews. Users are informed through a subtle "low connection" banner, indicating that only critical information is loading.

These solutions are designed to ensure a seamless experience, keeping users informed and the app functional even under less-than-ideal network conditions.

# List all the functionalities and design details that you implemented for this sprint, in
the WIKI. If you do not do this, you are not enabled to present the oral exam and
you are going to score 0 in the deliverable and Oral Exam. This includes:
a. List all the features that you will deliver in this sprint (including those that
you already had in Sprint 2).
b. Specify what are your BQs for this sprint.

c. Specify what is your eventual connectivity strategy(ies).
d. Specify what is your local storage strategy(ies).
e. Specify what is your multi-threading strategy(ies).
f. Specify what is your caching strategy(ies).

Design detials:
- Usage of protocls and managers for authentication. This helps the app flow better while handling authenticated user information, as it seeks to

# Implemented business questions
## BQ from Sprint 2:
1. _Type 1:_ How often do users experience slow load times when searching for available parking spots? This targets performance issues related to the speed of retrieving parking spot data, a crucial aspect of user experience that can indicate server or database lag.
2. _Type 2:_ Which parking spots have a rating higher than 4.5 around a given location?  
This is a Type 2 question as it is useful for users and is answered directly within the app. To answer it, a filtering process must be performed by the analytics engine. 
3. _Type 3:_ What percentage of users utilize the app's online reservation system to book parking spots in a day? This information is useful to analyze if the users are using the functionality or if it should be removed.
4. _Type 2:_ In which parking lots around the user's location is it necessary to leave keys?
This is a Type 2 question as it is of interest to users and should be answered by querying the analytics engine to identify parking spots that meet the given condition.

## BQ from Sprint 3:
1. Type 2: How many people are benefiting from last minute free slots at parking lots during normal business hours? As part of our solution, parking spots that were reversed but the person didn't show up within the first 15 minutes of the established time of the reserve will be free for anyone to grab. With this question, we would like to know how many people use the notification system informing theres a free parking spot in normal business hours from 8AM until 5PM. Is it a feature people are using to make a reservation? Or do they just keep looking around in case they don't find any available slots? Author: Tomas Angel
2. Type 3: What percentage of users utilize the app's online reservation system to book parking spots in a day? This information is useful to analyze if the users are using the functionality or if it should be removed.
3. BQ3
4. BQ4