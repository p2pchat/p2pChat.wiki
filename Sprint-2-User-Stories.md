# Evan Vander Hoeven
### [As a connector, I need a home page for the application that can discover peers and start a chat so that I can move to the rest of the application.](https://github.com/p2pchat/p2pChat/issues/39)
Hours: 21

Acceptance Criteria:
* the home page shall include implementing the main activity class
* the home page is a fragment
* there exists a navigation graph with the home page as the nav root
* the home page shall display a peer list with device summaries
* a glabally accessible function for creating a summary of P2P device is made available
* the home page shall be able to connect to another device, to the same functionality as our prototype.
* a drawer layout will be added to the root view (instead of the up button)
* espresso testing must be implemented
* unit testing must be implemented where applicable

# Nicholas La Belle
### [As a Chatter, I wish to have an Interface to send Messages to my Friends, So I can be social](https://github.com/p2pchat/p2pChat/issues/35)
Hours: 21

Acceptance criteria:
* The Chatter should be able to type a message and have it displayed.
* The Chatter should be able to view a recieved message and have it displayed
* The Chatter should be able to Use the Clipboard to copy and paste text
* Should be Espresso tested and UI tested
* Should contain attachment button
* Should follow the UI design prototype

# Nick Zolondek
### [As a person who knows a lot of people named nick, I need a way to give nicknames to all the people named nick so that I can tell one nick from another nick with my nicknaming system](https://github.com/p2pchat/p2pChat/issues/36)
Hours: 13

Acceptance Criteria:
* the process of changing a nickname should be done in a model that can be called from anywhere
* UI testing with espresso is implemented
* unit test shall be drafted, pending on the completion of the model in issue #14
* the GUI shall comply with the UI design prototype from issue #2

### [As a chat user, I wish to have access to a setting page, so that I can configure my application to my preferences](https://github.com/p2pchat/p2pChat/issues/8)
Hours: 8

Acceptance Criteria:
* buttons for changing the application theme are present, even if they don't change the theme.
* A way to view the user's full divice information is given.
* a way to accfess a separate fragement, the nickname list, is given
* the settings exist in a fragment, not an activity
* add a setting for message history length to resolve issue #10 with a default of never forgetting a message (implementation can wait until #14 is finished)

# Austin Scott
### [As a programmer, I wish to establish a data model, So that our application has one agreed upon set of data to communicate between fragments](https://github.com/p2pchat/p2pChat/issues/14)
Hours: 21

Acceptance Criteria
* documentaion describing data types and how to save / load data is put into the wiki
* the data model will take into consideration that it must be able to handle any kind of data, and provide a method of communicating that data.
* the data model will designed in such a fashion that if we discover later that we missed a detail, we can easily change the data model without refactoring a large portion of the code.
* Unit tests will need to be added testing storing and retrieving all basic mime types (to be decided later)
