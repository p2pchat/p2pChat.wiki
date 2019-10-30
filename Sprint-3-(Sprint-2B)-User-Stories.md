## Nicholas LaBelle
### As any user, our fragments need to be connected so that we can view all of the fragments together without needing separate branches
acceptance criteria:
* any data passed between fragments shall be linked with safeargs
* the navigation between fragments shall be built within the navigation graph in the navigation.xml file
* the application shall be able to navigate to every one of our existing views from the home view.
* the application shall be able to navigate back to the home fragment from any view in the application.
* the home fragment appearance and behavior shall be modified if the user is already connected to another peer.
- 21 hours
## Austin Scott
### As a programmer, I need to link the chat recyclerViewAdapter to the model so that my GUI is updated automatically.
Acceptance Criteria:
* the recyclerViewAdapter for the chat GUI shall use liveData lists to get updates from the model
* testing shall be implemented with mock data to see if the view is updated
- 8 hours
### As a user who wants to change a peer's nickname after creation the model should support update operations on the peer table so nicknames can be changed without deleting the peer first.
acceptance criteria:
* a method shall be added to the database to update a peer (as opposed to deleting and re-adding)
* the nickname list GUI view shall dynamically pull data from the database
* the nickname list GUI shall update data in the database
* espresso testing shall be implemented
- 8 hours
### As a Designer, I want Icons in the Home drawer, So that accessibility is increased.
Acceptance Criteria:
* Icons are Royalty Free.
* They are displayed in the navigation Drawer.
* Background must be transparent.
- 3 hours

## Evan Vander Hoeven
### As a programmer, I need to be able to send and receive data between peers so that communication is possible 
acceptance criteria:
* the implementation for sending data shall occur in the WifiDirect Singleton
* The data sent and the data received shall be saved to the local Room database
* The sending and receiving functionality must be demonstrable, since instrumented testing is impossible due to the need for multiple devices
* the "sendable" interface from issue #55 (As a programmer, I need a way of packaging data to send it to my peers so that data isn't lost by poor encoding) shall be used for this task
- 13 hours
### As a programmer, I need a way of packaging data to send it to my peers so that data isn't lost by poor encoding
acceptance criteria:
* an interface named "Sendable" is created
* the "sendable" interface is implemented in all of the data classes that we wish to send
- 5 hours
## Nick Zolondek
### As a tester, I need a method to clear the data in the GUI, so I can have a fresh App Database for testing.
Acceptance Criteria:
* A Method that clears the database should be called in the settings page.
* A confirmation should be required via popup to ensure that users do not accidentally delete everything.
* Should be tested using Expresso.
- 5 hours
### As a Designer, I would like a well designed aesthetic on the Chat Interface and Settings Page, So it is pretty.
Acceptance Criteria:
* The Settings Fragment, Chat Fragment and message Fragments should mesh well and appear aesthetically pleasing.
* Color should not interfere with readability.
* Complies with UI Design
- 13 hours