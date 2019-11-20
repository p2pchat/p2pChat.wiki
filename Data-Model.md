# Interacting With the Model
All interactions with the model should performed through View Model. These interactions include Creation, Retrieval, Updates, and Destruction of rows in the database.
## Here is the structure of the database
![model](https://user-images.githubusercontent.com/12504656/67107232-a5757100-f191-11e9-93fe-055e7fc5a84e.jpg)
## Here are the Creation, Deletion, and Retrieval functions inside the ViewModel
![76959135_2524331557655425_8645041423294398464_n](https://user-images.githubusercontent.com/12504656/68040028-6cfa8a80-fc9b-11e9-9c64-93e32213331d.jpg)
![74675006_416310955699693_3068149397301755904_n](https://user-images.githubusercontent.com/12504656/68040048-74ba2f00-fc9b-11e9-94af-9c92f29ea85f.jpg)
![73248173_468454127118725_4636634594391621632_n](https://user-images.githubusercontent.com/12504656/68040074-7c79d380-fc9b-11e9-8292-038a890857da.jpg)

### ViewModel Insert operations
  * `insertPeer(String macAddress, String nickname)` Adds a new Peer into the peer table, *macAddress* must not be null, nickname may be null
  * `insertMessage(String macAddress, Date timestamp, Boolean sent, String mimeType, String content)` Adds a new Message into the message table. *macAddress* is the mac Address of the peer this message was sent to or received from (must not be null). *timestamp* is the date/time the message wass sent/received. *sent* is true if the message was sent false if reveived. mimeType is the the type of message, if it is equal to "text/message" this message is text only otherwise this is equal to the official mime type of the file. *content* is the content of the message if the message is text only, otherwise it will be the filepath to where the file is stored.
  * `insertTextMessage(String macAddress, Date timestamp, Boolean sent, String message)` Adds a text message to the message table. *macAddress* is the mac address of the peer this text message was sent to or received from. *timestamp* is the date/time of when this message was created/received. *sent* is true if the message was sent, false if the message was received. *message* is the text content of the message. 
  * `insertFileMessage(String macAddress, Date timestamp, Boolean sent, InMemoryFile file, Context context)` Adds a file into the database, **RETURNS TRUE IF WORKED, FALSE IF FAILED**. *macAddress* mac address of the peer this file is associated with, *timestamp* is the date/time of when this file was sent or received. *sent* true if file was sent false if received. *file* the InMemoryFile reference to what needs to be saved. *context* application context.
### ViewModel Delete operations
  * `deletePeer(String macAddress)` Deletes a Peer from the peer table. *macAddress* mac address of the peer you wish to delete. Note: deleting a peer that is referenced by messages will cascade out and delete all messages associated with this peer.
  * `deleteMessage(int messageId)` Deletes a message. *messageId* ID of the message you wish to delete
### ViewModel (Retrieve)
  - LiveData is a way of accessing data that won't load things right away and can be updated more dynamically. A observeforever function must be called to access data and the data will be retrieved over time.
  * `getPeers()` Returns LiveData<List<Peer>> of all peers in database
  * `getMessages(String macAddress)` Returns LiveData<List<Message>> list of all the messages associated with a peer. *macAddress* is the macAddress of the peer you with to get all messages for. 
