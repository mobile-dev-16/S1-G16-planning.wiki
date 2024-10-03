# Business Questions (BQ)
### Type 1: App's Telemetry
- What is the average loading time of the app from launch to the main page?
***
### Type 2: User experience 
- Is there a surplus of your favorite cuisine available today near your location?
- Are there new surplus food deals available that match the user’s dietary preferences today?
- Is the user currently located far from their saved address?
- Are there any new partner businesses offering surplus deals near the user's saved address today?

***
### Type 3: Feature Analysis
- How frequently do users use the "Order Again"?
- Which filter options (e.g., price, cuisine type, distance) are most frequently used by users when searching for deals?
- Which app features are used less than once per week by active users?
***
### Type 4: Benefit from Data
- At what times do users most frequently buy surplus food, and can we sell this non-personal aggregated data to logistics companies to optimize delivery services?
***
### Type 5: Multi-type
- How does the app's performance (loading times, crash rates) correlate with user retention rates?
***
**Implemented in the app**
- What is the average loading time of the app from launch to the main page? **(Type 1)**
- Is there a surplus of your favorite cuisine available today near your location? **(Type 2)** **( Abel )**
- Is the user currently located far from their saved address? **(Type 2))** **( Raul )**
- Which filter options are most frequently used by users when searching for deals? **(Type 3)**

# Analytics pipeline (AP)

![image](https://github.com/user-attachments/assets/67441f8b-f3d0-4f48-9f60-31e0b36c5861)

* **Data Source Layer**:
Logs: Collects raw logs from the app to capture every interaction, error, or event.
User Devices: Obtains data from mobile devices, such as GPS location, interaction events, or sensor data.
Google Maps API: Provides geographic data, allowing the app to map and geocode user addresses.
Firebase Services: Firebase Firestore and Realtime Database are used to gather structured data, including user preferences, addresses, and orders.
This layer is essential for gathering all relevant raw data from various sources, ensuring the pipeline has comprehensive input from which insights can be drawn.

* **Ingestion and Integration Layer**:
Firebase REST API: Serves as the connector that ingests raw data from the source layer into Firebase for further processing. This ensures that data from mobile devices, logs, and external APIs like Google Maps are seamlessly integrated into the Firebase ecosystem.
The ingestion layer enables data from different sources to be standardized and formatted so that the subsequent layers can interpret and act on it efficiently.

* **Storage Layer**:
Firestore: Stores user data such as addresses and order history in a structured format.
Firebase Realtime Database: Ensures real-time syncing of data, particularly useful for live updates like order tracking or address changes.
Firebase Analytics Storage: Houses all the behavioral and event-based data collected from Firebase Analytics, allowing for historical analysis.
The storage layer ensures that all processed and raw data is safely stored and easily retrievable, either for further processing or direct consumption by other services.

* **Processing/Computing Layer**:
Cloud Functions: These serverless functions process real-time events like address validation, push notifications, and real-time user actions, ensuring a scalable backend that can respond to user input instantly.
Firebase Crashlytics: Analyzes app crashes and performance issues to provide insights into app stability.
This layer performs calculations, aggregates data, and pre-processes information for visualization or real-time actions like push notifications. By leveraging Cloud Functions, you ensure a cost-efficient and scalable processing environment.

* **Presentation Layer**:
Firebase Notifications: Pushes messages and notifications based on user behavior or app events.
Power BI: Provides detailed dashboards and visualizations for app administrators to monitor business KPIs, such as user behavior and orders.
Realtime Dashboard: Displays live updates on user interactions, location data, and crash reports, offering immediate insights for monitoring app performance.
The presentation layer ensures insights are visualized and accessible to both end-users (through notifications) and app administrators (through dashboards and Power BI), improving decision-making and enhancing the user experience.

Using Firebase, we ensure that data flows smoothly from raw collection to real-time processing, making it ideal for user-interactive applications that need instant feedback (e.g., address updates, notifications). The integration of Google Maps ensures accurate geolocation data, while the use of Firebase services guarantees scalability, real-time processing, and secure data storage. Additionally, the real-time dashboard and Power BI visualizations allow business stakeholders to continuously monitor user engagement and system performance, so this pipeline ensures a seamless flow of data from collection to actionable insights, helping optimize the app’s performance and user experience.

# Architectural design (AD)
## Flutter App - Abel and Raul

### Bloc Pattern (Event-Driven Architecture)

The BLoC (Business Logic Component) pattern forms the foundation of the application's state management and business logic handling. In Flutter, this pattern is especially advantageous due to its clear separation between the UI and the business logic, ensuring that the codebase remains modular, reusable, and scalable, which is key for complex apps.

At its core, the BlocListener listens for specific state changes (e.g., LoginLoading, LoginSuccess, LoginFailure) and triggers corresponding UI responses such as showing a loading spinner, navigating to the main dashboard, or displaying an error message. This keeps the UI layer clean and focused purely on rendering, while the BLoC manages the underlying logic and state transitions.

The LoginBloc is responsible for processing events (like LoginSubmitted) and emitting the appropriate states. For instance, upon receiving a LoginSubmitted event, the BLoC initiates the authentication process and emits states such as LoginLoading while the request is ongoing, LoginSuccess when authentication succeeds, or LoginFailure if an error occurs. The UI listens passively to these state changes and updates accordingly, maintaining a stateless approach.

In Flutter, the reactive programming model aligns perfectly with the BLoC pattern. It leverages streams, enabling a reactive, event-driven architecture that fits seamlessly into Flutter's widget tree. This allows developers to build scalable applications where the UI remains stateless, focused only on rendering, while all business logic, side effects, and state transitions are managed within the BLoC.


![image](https://github.com/user-attachments/assets/2a1d3dc4-5555-43dc-a6ce-ace01aba0125)
![image](https://github.com/user-attachments/assets/5757e8eb-f6ee-45fc-8981-f5344c7b3654)
![image](https://github.com/user-attachments/assets/d4083952-4006-4552-8102-2b06abd054f1)


Advantages:

* Testability: Since the business logic is decoupled from the UI, unit testing becomes more straightforward. BLoC's event-driven architecture allows developers to easily mock events and test state transitions without needing to test the UI.
* Maintainability: BLoC encourages a modular approach. Changes to business logic or states can be made independently without affecting the UI. This separation of concerns simplifies code management, making the application more maintainable as it grows.
* Scalability: The BLoC pattern makes it easier to scale the application as additional features can be added without disrupting existing functionality. The well-structured separation of UI and logic allows for seamless feature expansion.

## Repository (Abstraction)

The Repository pattern is employed in the application's architecture to abstract and decouple the data layer from the rest of the app, ensuring that the Bloc or any other layer doesn't need to know the details of where data comes from. Instead of directly interacting with APIs or databases, repositories are responsible for handling all data-fetching logic, providing a clean and consistent API for the rest of the app to interact with.

For instance, repositories like `AuthRepository` encapsulate the user authentication logic. This repository is responsible for interacting with the authentication API or local storage mechanisms, and the `LoginBloc` uses it to handle events such as logging in. The Bloc sends requests to the repository, and the repository returns the necessary data or state, whether it’s fetched from a remote API or a local database.

In the structure shown in the image, you can see the following repositories:

* **AddressRepository**: Handles the data logic for addresses, possibly fetching or storing user address data from a remote source or local database.
* **AuthRepository**: Manages user authentication, including login, sign-up, and session management.
  
The repository abstracts the underlying data sources (whether APIs or databases), keeping the implementation details hidden from the business logic (Bloc).

![image](https://github.com/user-attachments/assets/83748004-28ed-4102-a3f7-d533c7b6b3a8)
![image](https://github.com/user-attachments/assets/9ee1c11f-5628-4fd3-b1cd-488f63331911)


Advantages:

* **Testability**: Repositories can be easily mocked during unit testing since they provide a clean interface for fetching data. This makes it easier to test business logic in isolation, without the need to worry about the actual data source.
* **Separation of Concerns**: The Bloc does not need to concern itself with how or where data comes from. It simply interacts with the repository, which in turn manages the underlying data retrieval. This ensures that the logic for fetching data is encapsulated in one place, enhancing code modularity and readability.
  
# List of implemented features (IF)

* User Authentication (Google and Email Sign-In)
* Address Management with GPS and Google Maps API
* 
* Add and delete cart items
* Scrollable order items

***
# Kotlin App Mario and Luimarco
## MVVM Design Pattern Explanation

 we're using the **MVVM (Model-View-ViewModel)** pattern. Here’s why I think this architecture is a good fit for our project:

### Reasons I Identified MVVM:
1. **UI Components are Well-Organized:**
   - The folders like `ui`, `screens`, and `components` are a clear indicator that the visual part (View) is properly divided. We have screens like `HomeScreen.kt`, `CartScreen.kt`, and `ProfileScreen.kt`, and in MVVM, these Views should ideally interact with a ViewModel to manage their state and behavior.

2. **Dedicated Navigation Handling:**
   - The presence of a `navigation` folder (`NavigationHost.kt`) tells me that there’s a focus on managing the app’s screen flow separately, which is a common practice in MVVM to keep the UI logic clean.

3. **Use of Reusable Components:**
   - Files like `NavBar.kt` suggest that we’re focusing on modularity. In MVVM, this modularity helps make the UI easier to maintain and evolve over time.

4. **Theming is Isolated:**
   - The `theme` folder (`Color.kt`, `Theme.kt`, `Type.kt`) shows that we’ve separated the styling logic from the core functionality, keeping everything nice and clean.
## List of implemented features
