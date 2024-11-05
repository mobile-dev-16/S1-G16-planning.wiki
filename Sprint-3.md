# Implemented Business Questions

**Sprint 2**

- What is the average loading time of the app from launch to the main page? (Type 1) ( Raul )
- Is there a surplus of your favorite cuisine available today near your location? (Type 2) ( Abel )
- Is the user currently located far from their saved address? (Type 2) ( Raul )

**Sprint 3**

- How does the app's performance (loading times, crash rates) correlate with user retention rates? (Type 5) ( Raul )
- Are there any new partner businesses offering surplus deals near the user's saved address today? (Type 2) ( Mario )
- Are there new surplus food deals available that match the user’s dietary preferences today? (Type 2) ( Abel )

# List of implemented Functionalities

**Sprint 2**
- User Authentication (Google and Email Sign-In, Sign-Up).
- Address Management with GPS and Google Maps API.
- Calculate loading time of the app from launch to the main page and loading with splash.
- Add and delete cart items.
- Scrollable order items.

**Sprint 3**
- Profile information registration.
- Modifiable diet and food type for better user experience
- "For you" uses user favorite cuisineType
- Log out option
- User information in cache
- Flutter toast to manage Eventual Connectivity
- Complete cart items management. 
- calculate total order and delete it completely
- List of available restaurants

# Eventual Connectivity Solutions and Scenarios 

Our Connectivity Solutions prioritize keeping users informed about their connection status at all times. This approach prevents anti-patterns by ensuring users are consistently aware of their connectivity state. The app implements eventual connectivity solutions using the InternetConnectionBloc and NetworkInfo classes, and more.

### `InternetConnectionBloc`

The InternetConnectionBloc listens for connectivity changes and emits corresponding events

![image](https://github.com/user-attachments/assets/721384e8-8b3c-4d3e-8233-d941aa78f772)

### `NetworkInfo`

The NetworkInfo class checks the connectivity status and emits events to the InternetConnectionBloc.

![image](https://github.com/user-attachments/assets/7bbc93d4-b243-4741-b1e9-cdd923bb9305)


# Implemented Local Storage Strategies
# Implemented Multi-Threading Strategies
# Implemented Caching Strategies
# Ethics Component

Detail: 

[Max 15 points] Design solutions with eventual connectivity strategies and argue your  choices.  You must describe  which  eventual  connectivity  scenarios  are  you going  to  manage.  Moreover,  you  should  describe  your  eventual  connectivity scenarios and show how the app behaves on them (This is evaluated in the Wiki)

List all the functionalities and design details that you implemented for this sprint, in the WIKI
This includes:

- List all the features that you will deliverin this sprint (including those that you already had in Sprint 2).
- Specify whatare your BQs for this sprint.
- Specify what is your eventual connectivity strategy(ies).
- Specify what is your local storage strategy(ies).
- Specify what is your multi-threading strategy(ies).
- Specify what is your caching strategy(ies)