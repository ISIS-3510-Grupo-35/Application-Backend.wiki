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
Before starting with the analytics pipeline, we considered the UML diagram of the entire application thinking of the different elements we would be needing. The diagram looks like this:
![UniPark (1)](https://github.com/user-attachments/assets/db5e08d5-7909-47a2-9987-00428a12f3e8)
We thought of 5 classes, which are _User_, _ParkingLot_, _Reservation_, _Transaction_, and _Review_. For all of the classes, there is a respective id associated, but thinking on secure practices, we implemented a uuid, which means that the id will be a combination of letters and numbers. In our case, we are using Firebase for the backend, and this platform had different funtionalities such as assigning uuid's.
The complete list of attributes for the class _User_ goes as follows:
### User
|Attribute|Datatype|
|-|-|
|id|string|
|fullname|string|
|password|string|
|email|string|
|isDriver|Boolean|
|balance|BigInt|
|favoriteParkingLot|arrayList [ ]|

The attribute of "isDriver" is a boolean because if the value is _true_ then it means that the user is a driver, but if it is _false_ then it means that he is a parking lot owner. Each user can have 0 or multiple favorite parking lots, and a parking lot should have just one owner. Likewise, a parking lot is owned by just one user, and a user could have 0 or 1 parking lot associated. The full list of attributes for ParkingLot looks as follows:
### ParkingLot
|Attribute|Datatype|
|-|-|
|id|string|
|userId (FK)|string|
|schedule|Datetime|
|capacity|int|
|price/min|float|
|direction|string|
|latitud|float|
|longitud|float|
|flatRatePrice|float|
|averageRating|float|

Both _ParkingLot _and _User _have a connection with _Review_, as a user can make a review of a parking lot. The parking lot can have zero or more reviews, and a review can only belong to one review. Likewise, the review can only belong to one user, but a user can make 0 or multiple reviews. The full list of attributes for _Review _goes as follows:
### Review
|Attribute|Datatype|
|-|-|
|id|string|
|userId (FK)|string|
|parkingLotId (FK)|string|
|rating|int|
|description|string|

_User_, is also associated with a _Reservation_, as the goal of the app is present a solution to students, staff members and visitors a solution to the parking problems they may experience. One user can make 0 or multiple reservations, but a reservation can only belong to one user. The full list of attributes for _Reservation_ goes as follows:

### Reservation
|Attribute|Datatype|
|-|-|
|id|string|
|userId (FK)|string|
|parkingLotId (FK)|string|
|arrivalTime|DateTime|
|departureTime|DateTime|
|licensePlate|string|
|status|Status|

In _Reservation_, the "licensePlate" is an attribute in order for the owner of the parkinglot to know the car that will be parking, and the Status is an abstract object in which there are 4 posible choices: pending, paid, cancelled, and onGoing. This abstract also applies to the status in Transaction, an object that is also associated with User. A reservation needs a transaction, and a transaction can only be associated with 1 reservation. The transaction is also associated with _User_, as part of the solution is to transfer money from one user to another. Another abstract object used in _Transaction _is _PaymentMethod _which has 3 options of payment: debitCard, creditCard, and cash. The full list of attributes for _Transaction _goes as follows:

### Transaction
|Attribute|Datatype|
|-|-|
|id|string|
|senderUserId (FK)|string|
|receiverUserId (FK)|string|
|reservationId (FK)|string|
|totalCost|float|
|paymentMethod|PaymentMethod|
|transactionDate|DateTime|
|status|Status|

In Firebase, we created a "collection" for each of the tables

### The Pipeline:

![Blank diagram](https://github.com/user-attachments/assets/3fcc957a-7d03-4a7e-a346-3298dec13a9e)

- Explanation Analytics Pipeline:

The analytics pipeline begins by capturing data directly through the mobile app, using the user’s phone as the primary input device. Data is ingested through event-driven raw data transfers, capturing events such as crashes or other infrequent occurrences only when they happen, minimizing unnecessary data storage. The data is then stored in Firestore, the chosen backend-as-a-service solution, which offers real-time capabilities and robust functionality to support the application’s needs. For the analysis phase, Firebase Analytics will be utilized to process the information and generate key metrics. Finally, by linking Firebase Analytics with Google Analytics, we can obtain deeper insights and visualize critical metrics, enabling more informed decision-making based on the data flowing through this streamlined pipeline.

# Architectural design

![image](https://github.com/user-attachments/assets/1881e7dc-b3cd-493b-ba5e-8bf8133392fc)

## Rationale:

The Architecture displayed was chosen for the following reasons:

### Architectural Style: Client - Server

The architecture follows a Client-Server style to separate the client-side application (mobile app) from the server-side backend (Firebase). This approach allows the client to focus on the views and user interactions while data storage, processing, and real-time synchronization tasks to the server. The mobile app communicates with Firebase through a network interface specifically an API REST.

### Architectural Pattern: MVVM

The Model-View-ViewModel (MVVM) pattern is used to separate the user interface (View) from the business logic and data handling (ViewModel), which interacts with the data layer (Model). This separation makes the architecture more maintainable as it is decoupled. In the mobile application, the View layer is responsible for rendering the UI components, while the ViewModel (Observer, App Service) handles user interactions, notifies the View about data changes, and fetches data from the Model layer. This setup allows real-time data updates for example the location service creating dynamism in the UI without tightly coupling the UI components with the business logic.

### Design Patterns:
#### Observer:
The Observer pattern is implemented in the ViewModel layer to notify Views of any changes in the underlying data. This ensures that the UI is always in sync with the latest data in real time. For example, if data in the Firebase Firestore database changes, the Observer pattern will propagate these changes to the View, triggering an automatic UI update without requiring direct intervention in the View layer.

#### Repository:
The Repository pattern is employed to abstract data access logic from the ViewModel. It serves as a single source of truth by managing data from both the local database (Local DB) and Firebase (Firestore). This pattern allows the mobile app to handle real-time modifications seamlessly, as the Repository can decide whether to fetch data locally or from the cloud based on availability and network conditions. In other words, the Repository is an intermediary between the application's business logic and various data sources.

#### DAO (Data Access Object):
DAOs are used within the Model layer to handle interactions with the database. In this architecture, separate DAOs are used for accessing the local database (DAOs Local) and Firebase (DAOs Firebase) as based on the Repository pattern both options can happen, without connection or with connection. 

#### Singleton:
The Singleton pattern ensures only one instance of a component, in this case it is the Repository connection settings. This global instance provides consistent access to data and settings across the application especially the DAOS when sending the requests. 

# List of implemented features

## Implemented BQ
- A que hora se llena el parqueadero?
- Que porcentaje de usuarios totales reserva con la aplicacion?
- Que parqueaderos son mas reservados en hora pico?
- Calificacion mayor a 4.5

## Sensor of phone:
Realtime location of the user, and displays the information of the current location in a map.
Kotlin/Flutter:
- GPS (Location)

## Functionality that answers type 2 question

## Functionality that is considered smart feature

## Funtionality that allows users authentication
- Authentication using email and password. 

## Funtionality that uses external services
Show the location of the parking lots on the map as a marker.

Kotlin:
- Apple map

Flutter:
- Google Map using GCP