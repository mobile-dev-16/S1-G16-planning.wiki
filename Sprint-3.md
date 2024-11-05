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

Our connectivity solution is designed to keep users constantly aware of their internet status, minimizing confusion and enhancing user experience by avoiding common anti-patterns. The solution relies on two main components:` InternetConnectionBloc` and `NetworkInfo`.

The `InternetConnectionBloc` listens for changes in network connectivity using the `connectivity_plus` library. When there’s a change, it emits specific events: `ConnectedEvent` when internet is available and `DisconnectedEvent` when it’s lost. These events trigger state updates in the bloc (`ConnectedInternet` or `DisconnectedInternet`), which are then communicated to the user via toast notifications, keeping them informed in real-time.

Meanwhile, the `NetworkInfo` class constantly checks the device's connectivity status and collaborates with the `InternetConnectionBloc` to ensure a responsive connection update mechanism. This setup allows widgets within the app to react dynamically to connectivity changes, ensuring users are consistently informed and can make decisions accordingly. For example, in the UI, a `SnackBar` or toast message notifies users whenever there is a change in connection, as illustrated in the example screenshots. This proactive approach to connectivity management helps maintain user trust and smooth app operation.

### `InternetConnectionBloc`

The InternetConnectionBloc listens for connectivity changes and emits corresponding events

![image](https://github.com/user-attachments/assets/721384e8-8b3c-4d3e-8233-d941aa78f772)

### `NetworkInfo`

The NetworkInfo class checks the connectivity status and emits events to the InternetConnectionBloc.

![image](https://github.com/user-attachments/assets/7bbc93d4-b243-4741-b1e9-cdd923bb9305)

### How It Works

- **onnectivity Detection:** The InternetConnectionBloc uses the connectivity_plus library to detect changes in internet connectivity. When there is a change, it emits an event (ConnectedEvent or DisconnectedEvent).

- **Event Handling:** The InternetConnectionBloc handles these events and updates its state (ConnectedInternet or DisconnectedInternet). It also shows a toast message to notify the user about the change in state.

- **UI Reaction:** Widgets that listen to the InternetConnectionBloc can react to these state changes. In the example above, the InternetStatusWidget shows a SnackBar when the internet connection state changes.

### Visualization in the Application

When the application detects a change in internet connectivity, a SnackBar is displayed at the bottom of the screen:

- **Internet Connection**: A green SnackBar with the message "Connected to the internet" is shown.
- **No Internet Connection**: A red SnackBar with the message "No internet connection. Some information may not be up to date." is shown.
This provides immediate visual feedback to the user about the internet connection status.

The eventual connectivity solution is implemented and the widgets in the application can listen to these changes and react accordingly, providing a smooth and responsive user experience.

![image](https://github.com/user-attachments/assets/ccb88e15-09ed-4ff5-9665-4ec329f80977)
![image](https://github.com/user-attachments/assets/17beca7d-f5ff-4974-b1be-e40bad9d207c)


# Implemented Local Storage Strategies

The application uses local storage strategies to persistently save data on the user's device, allowing it to access this information even after being closed and reopened. `SharedPreferences` is a Flutter library that provides a simple way to store key-value pairs of primitive data types (such as strings, integers, and booleans) in persistent storage.

`SharedPreferences` works by saving the data in an XML file in the device's internal storage. When a value is saved, it is associated with a unique key, making it easy to retrieve later. For example, to save a user ID, the application uses `setString('userId', userId)`, and to retrieve it, it uses `getString('userId')`. This technique is useful for storing user settings, session data, and other information that needs to be persistent across application sessions.

<style>
  table {
    width: 100%;
    border-collapse: collapse;
  }
  
  th, td {
    border: 1px solid #333;
    padding: 10px;
    text-align: left;
    vertical-align: top;
  }

  th {
    background-color: #333;
    color: #fff;
  }

  .image-cell img {
    width: 800px; /* Larger image width */
  }

  .description-cell {
    max-width: 250px; /* Restrict the width of the description */
    font-size: 14px;
    line-height: 1.4;
  }
</style>

<table>
  <tr>
    <th>Image</th>
    <th>Description</th>
  </tr>
  <tr>
    <td class="image-cell">
      <img src="https://github.com/user-attachments/assets/c09003d1-cb5f-4ff6-9d05-9c59505a293b" alt="Code Image 1">
    </td>
    <td class="description-cell">
      The `_getUserId` function retrieves the unique ID of the currently authenticated user from Firebase Authentication. It first accesses the current user through `FirebaseAuth.instance.currentUser`. If a user is logged in, it returns their unique identifier (`uid`). If no user is logged in, it returns null.
    </td>
  </tr>
  <tr>
    <td class="image-cell">
      <img src="https://github.com/user-attachments/assets/ef8a2d50-186a-40a7-92e1-a4ea7085427b" alt="Code Image 2">
    </td>
    <td class="description-cell">
      Fetches the `userId` from `SharedPreferences` with error handling. Logs the `userId` or any errors encountered during retrieval.
    </td>
  </tr>
  <tr>
    <td class="image-cell">
      <img src="https://github.com/user-attachments/assets/500b9c86-dbd3-4690-8f36-83ac9e6f90d9" alt="Code Image 3">
    </td>
    <td class="description-cell">
      Implements a local data source that uses `SharedPreferences` to cache and retrieve user data in JSON format.
    </td>
  </tr>
  <tr>
    <td class="image-cell">
      <img src="https://github.com/user-attachments/assets/19f755d6-ffbb-44b7-b464-3fd4850712c6" alt="Code Image 4">
    </td>
    <td class="description-cell">
      Initializes `SplashBloc` to load the `userId` from `SharedPreferences` during app startup and emits states based on the authentication status.
    </td>
  </tr>
</table>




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