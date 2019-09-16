# Chat Frameworks and Options - Issue #17
## Development Options
1. Build Chat Format and UI from scratch (Hardmode).
2. Use Flutter to set GUI with a theme with Formatting done from scratch (Midmode).
3. Add Chat SDK Android to project which will handle the Frontend of the project(Easymode).

## Building Chat from scratch
1. This would be the most difficult task because it would require writing every portion of the UI and determining which portions need to be Asynchronous.
2. I would not recommend this option. 
3. Here is an example basic program from scratch: [simple-chat-application](https://trinitytuts.com/simple-chat-application-using-listview-in-android/)

## Using Flutter to Set GUI and do the formatting from scratch
1. This option has the benefit of being more platform agnostic.
2. For building a Chat application with Flutter you only require 4 dart files: [flutter build a chat app](https://medium.com/@peterekeneeze/flutter-build-a-chat-app-2630171f92f2)
3. Integrating Flutter into an existing Android project can be done by following the steps in this link: [Flutter Integration](https://medium.com/@tpolansk/integrating-flutter-into-an-existing-app-part-one-flutter-with-submodules-9b633ff3cf10)

## Using Chat SDK Android for handling front end
1. This an entire open source frontend for a project.
2. In order to download CSA the steps are included in this link: [Adding CSA](https://github.com/chat-sdk/chat-sdk-android/#adding-the-chat-sdk-to-your-project)