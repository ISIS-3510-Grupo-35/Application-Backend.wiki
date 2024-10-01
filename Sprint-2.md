Deliverables for Sprint 2

# Business questions
1. _Type 1:_ What percentage of users experience failures when trying to reserve a parking spot during the day?  
This is a Type 1 question as it is directly related to crashes, bugs, performance, and stability issues of the application. Author: Ingrith Barbosa  
2. _Type 2:_ At what time does the parking lot fill all of its availble spots?
This question aims to gather information in order for the app to make recomendations of other parking lots for users parking later than this hour. There could also be a notification informing people at what time are most of the parking spaces being filled depending on the day of the week. Author: Tomas Angel 
3. _Type 2:_ How many people are benefiting from last minute free slots at parking lots during normal business hours?
As part of our solution, parking spots that were reversed but the person didn't show up within the first 15 minutes of the established time of the reserve will be free for anyone to grab. With this question, we would like to know how many people use the notification system informing theres a free parking spot in normal business hours from 8AM until 5PM. Is it a feature people are using to make a reservation? Or do they just keep looking around in case they don't find any available slots? Author: Tomas Angel
4. _Type 2:_ Which parking spots have a rating higher than 4.5 around a given location?  
This is a Type 2 question as it is useful for users and is answered directly within the app. To answer it, a filtering process must be performed by the analytics engine. Author: Ingrith Barbosa  
5. _Type 2:_ In which parking lots around the user's location is it necessary to leave keys?  
This is a Type 2 question as it is of interest to users and should be answered by querying the analytics engine to identify parking spots that meet the given condition. Author: Ingrith Barbosa  
6. _Type 3:_ At what distance from the nearest parking spot the user check the app's live tracker for available parking spaces?. This information is useful because it can add another functionality of notifications when users are on their way and need to park so they can decide the paths to take.
7. _Type 3:_ What percentage of users utilize the app's online reservation system to book parking spots in a day? This information is useful to analyze if the users are using the functionality or if it should be removed.
8. _Type 3:_ What percentage of daily reservations are paid using the QR code?  
This is a Type 3 question as it is of interest to the development team, helping them determine if this feature of the app is useful or needs modifications. To answer this, the analytics engine needs to find the requested percentage. Author: Ingrith Barbosa  
9. _Type 4_: What days are most of the people going to university with a car? 
The idea of this question is to gather as much information of the days in which most people (teachers, faculty members, students, others) go to campus. This could help distribute classes more evenly throughout the week and avoid a very high volume of people at university some days more than others. Author: Tomas Angel
10. _Type 5_: 
Which parking lots around campus are most frequently booked during peak hours (e.g., 6:30 am to 9:30 am), and how can we optimize pricing or introduce incentives to encourage students to use alternative parking lots during these times?
11. _Type 1_: How often do users experience slow load times when searching for available parking spots? This targets performance issues related to the speed of retrieving parking spot data, a crucial aspect of user experience that can indicate server or database lag.
12. _Type 3_:How frequently do users update or modify their reservations? This question is aimed at analyzing user engagement with the flexibility of the booking system, providing insights on whether additional features or adjustments are needed to improve usability.
13. _Type 4_: What is the pattern of parking lot occupancy throughout the day, and in what order do parking spaces tend to fill up? This question helps identify trends and behaviors related to how parking spots are occupied over time, which can inform strategies for managing parking availability and user experience.
14. _Type 5_:"How can user engagement data (frequency of app use, reservation patterns, parking lot preferences) be analyzed alongside app performance metrics (load times, errors) to determine the most profitable features to promote through premium services or advertising partnerships, while also improving overall app stability and user satisfaction?" It ties app telemetry (Type 1) — specifically performance metrics like load times and errors — to direct user experience improvements (Type 2) by identifying how these issues affect overall satisfaction and engagement. It further touches on feature analysis (Type 3) by analyzing user engagement and reservation patterns to determine which features should be prioritized or promoted. Lastly, it incorporates benefits from data (Type 4) by leveraging this engagement data to uncover opportunities for monetization through premium services or advertising, thus covering several critical business decision areas.

# Analytics pipeline
- Diagram
- Explanation

# Architectural design
1 for each member

# List of implemented features

## Implemented BQ
- A que hora se llena el parqueadero?
- Que porcentaje de usuarios totales reserva con la aplicacion?
- Que parqueaderos son mas reservados en hora pico?
- Calificacion mayor a 4.5

## Sensor of phone:
GPS

## Functionality that answers type 2 question

## Functionality that is considered smart feature

## Funtionality that allows users authentication

## Funtionality that uses external services
Apple map