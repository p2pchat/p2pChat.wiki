# Chat Frameworks and Options
## Development Options
1. Build Chat Format and UI from scratch(Hardmode).
2. Use Flutter to set GUI with a theme with Formatting done from scratch (Hardmode).
3. Use preexisting open source xml file for GUI and write the formatting from scratch (Midmode).
4. Add Chat SDK Android to project which will handle the Frontend of the project(Hardmode).

## Option 1: Building Chat from scratch
1. This would be the most difficult task because it would require writing every portion of the UI and determining which portions need to be Asynchronous.
2. I would not recommend this option. 
3. Here is an example basic program from scratch: [simple-chat-application](https://trinitytuts.com/simple-chat-application-using-listview-in-android/)
4. This option uses a ListView which has the problem of increased loading time.

## Option 2: Using Flutter to Set GUI and do the formatting from scratch
1. This option has the benefit of being more platform agnostic.
2. For building a Chat application with Flutter you only require 4 dart files: [flutter build a chat app](https://medium.com/@peterekeneeze/flutter-build-a-chat-app-2630171f92f2)
3. Integrating Flutter into an existing Android project can be done by following the steps in this link: [Flutter Integration](https://medium.com/@tpolansk/integrating-flutter-into-an-existing-app-part-one-flutter-with-submodules-9b633ff3cf10)

## Option 3: Using Preexisting XML Page
1. This option has the advantage of not needing to build a xml file right away.
2. It would use a Recycler view to organize a list of messages.
3. A message is itself a view organized in horizontal linear.
4. this is an example of a chat activity built using recycler view: [Recycler View](https://www.dev2qa.com/android-chat-app-example-using-recyclerview/)
5. The Recycler View works well for visual elements

## Option 4: Using Chat SDK Android(CSA) for handling front end
1. This an entire open source frontend for a project.
2. In order to download CSA the steps are included in this link: [Adding CSA](https://github.com/chat-sdk/chat-sdk-android/#adding-the-chat-sdk-to-your-project)
3. One issue with this approach would be that there is probably significant parts of the code that will have to removed or replaced because CSA is designed to work with a server through a network adaptor. 


## Winner based on Option 3: Chat Example Prototype
This prototype is based on a Recycler View and has a basic model view and adapter setup. Using this prototype as basis is our best solution based on my research. All the other options require to much work and usually contain outdated code.
[ChatUI](https://github.com/Enderknight2016/ChatUI)
* The ChatUI handles data via a View Model Presenter setup. 
* ChatAppMsgDTO contains a basic model which has a message type and message content additional items can be easily added. The model is independent but necessary to make the chat work.
* ChatAppMsgAdapter contains the presenter and handles the recyclerView list and its objects.
* ChatAppMsgViewHolder contains and instantiates each individual message view. While the MainActivity handles the rest of the View. 