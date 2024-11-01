# Eventual Connectivity scenarios for UniPark
1. 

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