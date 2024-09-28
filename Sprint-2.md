# Flutter App - Abel and Raul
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

## Analytics  pipelin
## Architectural design
### Bloc Pattern 

The BLoC pattern is at the core of the application's architecture for managing state and business logic. This pattern is crucial for separating UI from business logic in a way that makes the code reusable, scalable, and testable.

The BlocListener listens for different states (like LoginLoading, LoginSuccess, and LoginFailure), and based on the state, performs appropriate actions such as showing the splash screen, navigating to the main screen, or showing error messages.

The LoginBloc handles events and emits states. For example, when a LoginSubmitted event occurs, it triggers the authentication process (business logic) and then emits states such as LoginLoading, LoginSuccess, or LoginFailure. The UI layer listens to the BLoC for updates, while the BLoC handles the business logic and state management. This ensures that the UI remains stateless and focuses on presentation, while the BLoC focuses on logic.

Event-Driven Architecture: User actions (such as login) are represented as events (like LoginSubmitted), and based on these events, different states are emitted (LoginLoading, LoginSuccess, etc.).

Advantages:
* Testability: The logic is completely decoupled from the UI, making unit testing easier.
* Maintainability: Changes to the business logic do not directly affect the UI, leading to better modularization.

***
### Singleton
***
### Observer
***
### MVC 
***
## List of implemented features
