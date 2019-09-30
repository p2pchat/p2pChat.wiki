# Configuring the device to be WiFi Direct Enabled
This will vary by device and by Android version, but to start, enter the settings application. First, click on "connections" and then on WiFi. This will bring you to the screen where you can select WiFi networks. Somewhere in that screen should be a button that reads "Wi-Fi Direct" tapping on that will allow you to see if your WiFi direct is enabled, and what devices you can connect to. This is necessary for the application to work.

# Making the application use WiFi direct
These next steps come from [this guide from the Android developers site](https://developer.android.com/guide/topics/connectivity/wifip2p), so if you would prefer to follow that guide, you can do so. This guide is going to simplify things a bit and be a fair amount more explicit in how we will implement WiFi direct in this application only in Java. Also, there were some things that the android guide is out of date about, that this guide (prototype developed in September of 2019) will be more up-to-date.

## Configuring your project
The first step is declaring necessary permissions in the android manifest. In addition to these permissions, the android device will also require location settings to be on, and allowed for this application. (something that has to be done separately at run-time)
```
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.CHANGE_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.CHANGE_NETWORK_STATE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

## Add some helper classes to make your life easier
### WiFi-Direct Activity abstract class
There are some requirements for our activity if it wants to use WiFi direct that aren't available in the standard Activity class. Therefore we need to create our own. To make this functionality available across multiple activities, our activities will inherit from this class. However, some of this functionality will be tied to the GUI, so it will be abstract, so GUI methods are handled case-by-case.
- First, make it implement the WiFiP2pManager.ChannelListener interface, which will make the activity respond when the channel disconnects.
- Second, add some essential class member variables:
  - The WiFiDirectBroadcastReciever is a custom class we create below. They are dependent on each other.
```
    // Protected variables
    protected IntentFilter intentFilter = new IntentFilter();
    protected WifiP2pManager.Channel channel;
    protected WifiP2pManager manager;
    protected WiFiDirectBroadcastReceiver receiver;

    // Private Variables
    private static final int PERMISSIONS_REQUEST_CODE_ACCESS_COARSE_LOCATION = 1001; // Needed for onRequestPermissionsResult
    private boolean p2pEnabled = false;

    // Getters and Setters
    public void setP2pEnabled(boolean enabled) { this.p2pEnabled = enabled; }
    public boolean isP2pEnabled() { return p2pEnabled; }
```
- Third, setup some basic Lifecycle functions which will handle your recievers, as long as child classes call super() anytime they override these methods, they will be save. 
```
    /** register the BroadcastReceiver with the intent values to be matched */
    @Override
    public void onResume() {
        super.onResume();
        receiver = new WiFiDirectBroadcastReceiver(manager, channel, this);
        registerReceiver(receiver, intentFilter);
    }

    /** unregister the BroadcastReceiver so that wi-fi events are not taking up computer time */
    @Override
    public void onPause() {
        super.onPause();
        unregisterReceiver(receiver);
    }
```
- Fourth, make an onCreate method to do some setup. This should be overridden in the base class, but calls to super() are required. So we can abstract some of the work for intent filtering for the child classes. 
  - onRequestResult() is called by onCreate, so we should put that in there too.
```
    /**
     * Lifecycle function which instantiates the GUI for
     * first time setup
     * @param savedInstanceState
     */
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Normally, I'd declare the content view here,
        // but that shall be left to the children classes.

        this.manager = (WifiP2pManager) getSystemService(Context.WIFI_P2P_SERVICE);
        this.channel = manager.initialize(this, getMainLooper(), null);
        this.receiver = new WiFiDirectBroadcastReceiver(this.manager, this.channel, this);

        // Get intents for changes related to using WiFiDirect
        this.intentFilter = new IntentFilter();
        this.intentFilter.addAction(WifiP2pManager.WIFI_P2P_STATE_CHANGED_ACTION);
        this.intentFilter.addAction(WifiP2pManager.WIFI_P2P_PEERS_CHANGED_ACTION);
        this.intentFilter.addAction(WifiP2pManager.WIFI_P2P_CONNECTION_CHANGED_ACTION);
        this.intentFilter.addAction(WifiP2pManager.WIFI_P2P_THIS_DEVICE_CHANGED_ACTION);

        // Check if the app has permissions to use location data, and ask for it if we don't.
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M
                && checkSelfPermission(Manifest.permission.ACCESS_COARSE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{Manifest.permission.ACCESS_COARSE_LOCATION},
                    WiFiDirectActivity.PERMISSIONS_REQUEST_CODE_ACCESS_COARSE_LOCATION);
            // We don't handle the response here, we
        }

        // Because there is the potential for the response to have errors handled in the GUI,
        // discover peers ought to be created within the child class. (it's declared abstract)
        this.discoverPeers();
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, @NonNull String[] permissions, @NonNull int[] grantResults)
    {
        // Use of switch case to allow us to expand this method later if needed.
        switch (requestCode) {
            case PERMISSIONS_REQUEST_CODE_ACCESS_COARSE_LOCATION:
                if (grantResults[0] != PackageManager.PERMISSION_GRANTED) {
                    Log.e("WiFiDirectActivity",
                            "Coarse Location permission not granted. Unable to use WiFi Direct features");
                    finish(); // closes the activity
                }
                break;
            default:
                Log.e("WiFiDirectActivity", "Unhandled permissions result: " + requestCode);
        }
    }
```
- Fifth, add some abstract methods that relate to the GUI, since every GUI will be different, these need to be implemented in the child activities of this class.
```
    /**
     * Required by the ChannelListener interface. Responds to the channel
     * disconnecting in the application.
     */
    @Override
    public void onChannelDisconnected() {
        // default implementation is merely letting the user know.
        // overriding would be recommended to try and connect again.
        Toast.makeText(this, "Channel lost", Toast.LENGTH_SHORT).show();
        Log.e("WiFiDirectActivity", "Channel lost, implementing try again protocol suggested.");
    }

    /**
     * starts a call to WiFiP2pManager.discoverPeers() and describes the behavior of the callback.
     * Each activity must handle their own errors, thus this method is abstract.
     */
    protected abstract void discoverPeers();

    /**
     * takes a list of WiFi P2P devices and displays them on the GUI
     */
    protected abstract void displayPeers(WifiP2pDeviceList wifiP2pDeviceList);

    /**
     * makes a connection to the selected device
     * @param device the information about the device we want to connect to.
     */
    protected abstract void connectToDevice(WifiP2pDevice device);
```
This isn't the complete class, more needs to be added, some relating to the GUI, some relating to the connection. More work will be added as we go along, but that needs to be customized.

### WiFi-Direct BroadcastReciever
Interacting with the network requires asynchronous processing. This asynchronous processing will send events that we need to listen for so that our application can respond to changes in the WiFi state. To do this, we create a subclass of the BroadcastReciever class. 
```
import android.content.BroadcastReceiver;
import android.content.Context;
import android.content.Intent;
import android.net.wifi.p2p.WifiP2pDeviceList;
import android.net.wifi.p2p.WifiP2pManager;
import android.util.Log;

/**
 * A BroadcastReceiver that notifies a WiFiDirectActivity of important Wi-Fi p2p events.
 */
public class WiFiDirectBroadcastReceiver extends BroadcastReceiver {

    private WifiP2pManager manager;
    private WifiP2pManager.Channel channel;
    private WiFiDirectActivity activity;

    public WiFiDirectBroadcastReceiver(WifiP2pManager manager, WifiP2pManager.Channel channel,
                                       WiFiDirectActivity activity) {
        super();
        this.manager = manager;
        this.channel = channel;
        this.activity = activity;
    }

    /**
     * Description pending
     * @param context a Context object that does something I don't know yet.
     * @param intent an Intent object that describes what kinds of events we are listening for.
     */
    @Override
    public void onReceive(Context context, Intent intent) {
        // Variable declaration
        String action = intent.getAction();
        WifiP2pManager.PeerListListener myPeerListListener = new WifiP2pManager.PeerListListener() {
            @Override
            public void onPeersAvailable(WifiP2pDeviceList wifiP2pDeviceList) {
                // take that device list and give it to the activity to display
                // so that the user can choose what device they want to connect to
                Log.i("WFDBroadcastReceiver","Peers available");
                activity.displayPeers(wifiP2pDeviceList);
            }
        };

        if (WifiP2pManager.WIFI_P2P_STATE_CHANGED_ACTION.equals(action)) {
            // Check to see if Wi-Fi is enabled and notify appropriate activity
            int state = intent.getIntExtra(WifiP2pManager.EXTRA_WIFI_STATE, -1);
            if (state == WifiP2pManager.WIFI_P2P_STATE_ENABLED) {
                // Log the event
                Log.i("WFDBroadcastReceiver","WIFI P2P State Changed to enabled");
                activity.setP2pEnabled(true);
            } else {
                // Log the event
                Log.i("WFDBroadcastReceiver","WIFI P2P State Changed to disabled");
                activity.setP2pEnabled(false);
            }
        } else if (WifiP2pManager.WIFI_P2P_PEERS_CHANGED_ACTION.equals(action)) {
            // Log the event
            Log.i("WFDBroadcastReceiver","WIFI P2P Peers Changed");

            // Call WifiP2pManager.requestPeers() to get a list of current peers
            // request available peers from the wifi p2p manager. This is an
            // asynchronous call and the calling activity is notified with a
            // callback on PeerListListener.onPeersAvailable()
            if (manager != null) {
                Log.i("WFDBroadcastReceiver","Requesting Peers");
                manager.requestPeers(channel, myPeerListListener);
            }
            else {
                Log.e("WFDBroadcastReceiver","manager null, cannot retrieve list of peers");
            }
        } else if (WifiP2pManager.WIFI_P2P_CONNECTION_CHANGED_ACTION.equals(action)) {
            // Log the event
            Log.i("WFDBroadcastReceiver","WIFI P2P Connection Changed");
            // Respond to new connection or disconnections
            // Applications can use requestConnectionInfo(), requestNetworkInfo(), or requestGroupInfo() to retrieve the current connection information.
        } else if (WifiP2pManager.WIFI_P2P_THIS_DEVICE_CHANGED_ACTION.equals(action)) {
            // Log the event
            Log.i("WFDBroadcastReceiver","WIFI P2P This Device Changed");
            // Respond to this device's wifi state changing
            // Applications can use requestDeviceInfo() to retrieve the current connection information.
        }
        else {
            Log.e("WFDBroadcastReceiver","Action not recognized. Action: " + action);
        }
    }
}
```
## Implementing the WiFiDirectActivity Helper class
### Note: Implementation not complete.
There are two stages not complete, this is a semi-live document. It will need to be documented as we learn more in this project, but this guide is also just not complete yet. We don't have a complete starting point.