# TCP Hub
There is one hub implementation right now, see [ASAPTCPHub](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/main/java/net/sharksystem/hub/hubside/ASAPTCPHub.java). It is single class with a main-method. Launch it. Use parameter -help to get information about possible parameters.

ASAP/Shark developers on Android do not have
to deal with this considerations at all. See section [hub management on Android](https://github.com/SharedKnowledge/ASAPAndroid/wiki/HubManagement). Still, we strongly suggest to implement your application logic in a separate Java project. Your Android project provides 
only a GUI for your users.

Read our section about unit tests with a hub.

If you are more interested in using a hub, go ahead.

# Hub Connector
A hub is a process that runs on – most probably – its own host engine and can be contacted e.g. with TCP (other protocols under construction, e.g. TOR, Bluetooth etc.). Peers create a _hub connection_. There is a hub protocol that runs between hub and peer. Developers do not have to care about it at all.

There are several ways to create such connections. We start with the most convenient one.

## ASAPHubManager
A peer can use more than one hub. 

(Reminder: a hub is not a server. It is a relay. It has no memory whatsoever. It is very useful to have a number of hubs in place for real applications. You should also consider to change hubs frequently.) 

There is a HubManager that helps to deal with one or more hubs. 

You should be familiar with [SharkComponents](https://github.com/SharedKnowledge/ASAPJava/wiki/SharkComponent). You might also read section
[ASAPEncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager).

Using the `connectASAPHubs` method is the easiest way to establish a connection to the hub. 
The method creates a HubConnector object for you and calls the `connectHub` and `addHub` methods of the ASAPHubManager.
```java
SharkPeer sharkPeer = ...;
ASAPEncounterManagerImpl encounterManager = ...;
ASAPHubManager hubManager = ASAPHubManagerImpl.createASAPHubManager(encounterManager);

// create one or more descriptions
Collection<HubConnectorDescription> hubDescriptions = new ArrayList<>();
HubConnectorDescription localHostHubDescription =
   new TCPHubConnectorDescriptionImpl("localhost", 6910, true);
hubDescriptions.add(localHostHubDescription);

// hub manager will do the rest
HubManager.connectASAPHubs(hubDescriptions, sharkPeer.getASAPPeer(), true);
```
### add and remove HubConnector

You can add and remove ```HubConnector ``` object to a [ASAPHubManager](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/main/java/net/sharksystem/hub/peerside/ASAPHubManager.java). This manager performs a simple algorithm:
This approach enables you to connect to the Hub using a custom HubConnector object.

1. Get a fresh list of peers from each connected hub
2. establish a connection to each peer - peers newer met first
3. wait a while
4. Go back to step 1


```java
// create an encounter manager
ASAPPeer peer = ...;
ASAPEncounterManager asapEncounterManager = new ASAPEncounterManagerImpl(peer);
// create hub manager with encounter manager
ASAPHubManagerImpl hubManagerImpl = new ASAPHubManagerImpl(asapEncounterManager);
// start it
hubManagerImpl.start();
// use interface - clean is cleaner
ASAPHubManager asapASAPHubManager = hubManagerImpl;
// see step 3. Overwrite default (default 600 s = 10 minutes) if you like
asapASAPHubManager.setTimeOutInMillis(maxTimeOutMillis);
// create a hub hubConnector
HubConnector hubConnector = SharedTCPChannelConnectorPeerSide.createTCPHubConnector(host, specificPort);
// add a listener - use same encounter manager object!
NewConnectionListener listener = new YourNewConnectionListener(asapEncounterManager);
// add to hub manager
asapASAPHubManager.addHub(hubConnector);

// connectors to other hubs can be added as well
...
// can be removed
asapASAPHubManager.removeHub(hubConnector);
```

### example usage of the ASAPHubManager

An example how to start an encounter between Alice and Bob using the `ASAPHubManager` can be found [here](https://github.com/SharedKnowledge/ASAPHub/blob/a9b5b3347da723b3824d8290ac1f57bfd1617599/src/test/java/net/sharksystem/hub/HubUsageTests.java#L181).

### connect to the hub without using the ASAPHubManager (not recommended)

It's also possible to connect to the Hub without using the ASAPHubManager. An example for this approach can be found [here](https://github.com/SharedKnowledge/ASAPHub/blob/a9b5b3347da723b3824d8290ac1f57bfd1617599/src/test/java/net/sharksystem/hub/HubUsageTests.java#L103).

## HubConnector


Peers only can connect via a TCP connection. There are . TCP only yet. There are several ways to 


Class names in that project had the tendency to become quite lengthy. 

```java
HubConnector hubConnector = SharedTCPChannelConnectorPeerSide.createTCPHubConnector(host, specificPort);
NewConnectionListener listener = ...; // you have to implement this listener
hubConnector.addListener(listener);

// tell hub who you are - other peers will find you
hubConnector.connectHub(PEER_ID);
// get list of peer connected to this hub
hubConnector.getPeerIDs();
// get fresh status information from hub, especially peer ids
hubConnector.syncHubInformation();
```
This code creates ```HubConnector ``` object and adds a listener. The listener is called when a point-to-point connection to another peer is
established. An ASAP encounter should be initiated. We strongly suggest using our [EncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager). A working implementation of a listener would be very simple:

```java
class YourNewConnectionListener implements NewConnectionListener {
    private final EncounterManager em;
    YourNewConnectionListener(EncounterManager em) { this.em = em; }
    public void notifyPeerConnected(CharSequence targetPeerID, StreamPair streamPair) {
        try {
            this.em.handleEncounter(streamPair, EncounterConnectionType.INTERNET);
        }
        catch(IOException e) { /* write a log */ }
    }
}
```
Peers connect and disconnect from hub. It would be useful to get a fresh peer list from time to time, create a new connection to peers etc.
Good news: You do not have to implement this algorithm but to use ASAPHubManager



Have a look in our [test package](https://github.com/SharedKnowledge/ASAPHub/tree/master/src/test/java/net/sharksystem/hub) for further examples.
