# App Integration
### Intent-Filters
* Implicit Intents are what one needs to use in order to send photos in between apps using an intent receiver.
* Intent filters determine what data you can send and receive from other applications within android. Apps such as facebook and Google Photos contain data such as text and images. Intents that are Implicit allow any app which can send data of the type listed in the manifest to send it. Here is an Example Manifest using intent filters implicitly:

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="<YourNamespace>.sharingintents">
    
    <uses-permission android:name="android.permission.INTERNET" ></uses-permission>

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity
            android:name=".PickAnImage"
            android:label="@string/displayPick" />
        <activity
            android:name=".MyLittleBrowser"
            android:label="@string/little_browser_name" 
       android:theme="@style/BrowserTheme">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:scheme="http" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

### How to receive data via intents:[Receiving](https://developer.android.com/training/sharing/receive)
* Receiving data is handled via a Chooser Target Service. Once the Chooser Target Service hands the data to your app. You as the apps programmer are responsible for providing storage and variables to hold the data. The Chooser Target Service launches an app and runs its Sending for the datatypes listed in the manifest.
### How to send data via intents:[Sending](https://developer.android.com/training/sharing/send)
* In order to send data one need to have an intent set to send data in the manifest and use Chooser Target and Share Action Provider to send the data to any app that can receive the data and Share Action Provider by default will produce a list of all compatible applications.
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
1. [Sharing Intents](http://eagle.phys.utk.edu/guidry/android/sharingIntents.html) provides example code
2. [Google Intent Documentation](https://developer.android.com/guide/components/intents-filters)