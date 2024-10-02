## Business Questions
Type 1: App's Telemetry
- What is the average loading time of the app from launch to the main page?
***
Type 2: User experience 
- Do users engage more with image-based listings or text-based listings?
- Which user interface elements receive the most interaction?
- How does user feel with app notifications during peak times of the day?
- How many days have passed since each user’s last buy, and should we send personalized notifications to encourage re-engagement?
***
Type 3: Feature Analysis
- How frequently do users use the "Order Again"?
- Which filter options (e.g., price, cuisine type, distance) are most frequently used by users when searching for deals?
- Which app features are used less than once per week by active users?
***
Type 4: Benefit from Data
- At what times do users most frequently buy surplus food, and can we sell this non-personal aggregated data to logistics companies to optimize delivery services?
***
Type 5: Multi-type
- How does the app's performance (loading times, crash rates) correlate with user retention rates?
***
**Implemented in the app**
- What is the average loading time of the app from launch to the main page? **(Type 1)**
- Which user interface elements receive the most interaction? **(Type 2)**
- Do users engage more with image-based listings or text-based listings? **(Type 2))**
- Which filter options are most frequently used by users when searching for deals? **(Type 3)**

## Analytics pipeline

## Architectural design
### Flutter App - Abel and Raul
#### Bloc Pattern (Event-Driven Architecture)

The BLoC pattern is at the core of the application's architecture for managing state and business logic. This pattern is crucial for separating UI from business logic in a way that makes the code reusable, scalable, and testable.

The BlocListener listens for different states (like LoginLoading, LoginSuccess, and LoginFailure), and based on the state, performs appropriate actions such as showing the splash screen, navigating to the main screen, or showing error messages.

The LoginBloc handles events and emits states. For example, when a LoginSubmitted event occurs, it triggers the authentication process (business logic) and then emits states such as LoginLoading, LoginSuccess, or LoginFailure. The UI layer listens to the BLoC for updates, while the BLoC handles the business logic and state management. This ensures that the UI remains stateless and focuses on presentation, while the BLoC focuses on logic.

Advantages:
* Testability: The logic is completely decoupled from the UI, making unit testing easier.
* Maintainability: Changes to the business logic do not directly affect the UI, leading to better modularization.

***
#### Repository (Abstraction)

The Repository pattern is used to abstract the data layer of the app. Instead of interacting directly with APIs or databases, the app uses repositories that handle data-fetching logic and provide a clean API to the rest of the app.

Repositories like AuthRepository encapsulate the logic to authenticate a user and provide an interface to the Bloc for interaction. The Bloc interacts with the repository, which is responsible for making API calls or database queries. The Repository pattern abstracts the data source, whether it’s a local database or a remote API, and hides the implementation details from the business logic.

**Advantages**
* Testability: Repositories can be easily mocked during testing.
* Separation of Concerns: The Bloc does not need to know how or where the data comes from; it simply interacts with the repository.
***
#### Observer
***
#### MVC 
***
## Kotlin App Mario and Luimarco
# MVVM Design Pattern Explanation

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
