# App Integration
### Intent-Filters
* Implicit Intents are what one needs to use in order to send photos in between apps using an intent receiver.
* Intent filters determine what data you can send and receive from other applications within android. Apps such as facebook and Google Photos contain data such as text and images. Intents that are Implicit allow any app which can send data of the type listed in the manifest to send it. Here is an Example [Manifest](https://github.com/Enderknight2016/android-DirectShare/blob/master/Application/src/main/AndroidManifest.xml) using intent filters for sending text.
### How to receive data via intents:[Receiving](https://developer.android.com/training/sharing/receive)
* Receiving data is handled via a [Chooser Target Service](https://github.com/Enderknight2016/android-DirectShare/blob/master/Application/src/main/java/com/example/android/directshare/SampleChooserTargetService.java). Once the Chooser Target Service hands the data to your app. You as the apps programmer are responsible for providing storage and variables to hold the data. The Chooser Target Service launches an app and runs its Sending for the datatypes listed in the manifest.
### How to send data via intents:[Sending](https://developer.android.com/training/sharing/send)
* In order to send data one need to have an intent set to send data in the manifest and use Chooser Target to send the data to any app that can receive the data and ChooserTarget by default will produce a list of all compatible applications.
### Share Action Provider
* [Share Action Provider](https://developer.android.com/reference/android/widget/ShareActionProvider) is a GUI that Android provides for app interaction and integration.
### Applications that are compatible
* Google Drive
* Google Photos
* Files
* Facebook
* Twitter
* Gmail
* Messages
* Facebook Messenger
* Any application with the correct Receiving or Sending Intent.
### Resources for Intent implementation
1. [Sharing Intents](http://eagle.phys.utk.edu/guidry/android/sharingIntents.html)
2. [Google Intent Documentation](https://developer.android.com/guide/components/intents-filters)