# TCP Hub
There is one hub implementation right now, see 
[ASAPTCPHub](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/main/java/net/sharksystem/hub/hubside/ASAPTCPHub.java). 
It is single class with a main-method. Launch it. Use parameter -help to get information about possible parameters.

ASAP/Shark developers on Android do not have
to deal with this considerations at all. 
See section [hub management on Android](https://github.com/SharedKnowledge/ASAPAndroid/wiki/HubManagement).
Still, we strongly suggest to implement your application logic in a separate Java project. Your Android project provides 
only a GUI for your users.

Read our section about unit tests with a hub.

If you are more interested in using a hub, go ahead.

# Hub Connector
A hub is a process that runs on – most probably – its own host engine and can be contacted e.g. with TCP 
(other protocols under construction, e.g. TOR, Bluetooth, LoRa etc.). Peers create a hub connection. 
There is a hub protocol that runs between hub and peer. Developers do not have to care about it at all.

There are several ways to create such connections:

1. using the ASAPHubManager
2. using a HubConnector combined with an EncounterManager
3. using a HubConnector with a custom NewConnectionListener

## 1. ASAPHubManager
We start with the most convenient way to establish a connection to the hub. A peer can use more than one hub. 

(Reminder: a hub is not a server. It is a relay. It has no memory whatsoever. It is very useful to have a number of 
hubs in place for real applications. You should also consider to change hubs frequently.) 

There is a HubManager that helps to deal with one or more hubs. 

You should be familiar with [SharkComponents](https://github.com/SharedKnowledge/ASAPJava/wiki/SharkComponent). 
You might also read section [ASAPEncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager).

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

You can add and remove `HubConnector` objects to a [ASAPHubManager](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/main/java/net/sharksystem/hub/peerside/ASAPHubManager.java). This manager performs a simple algorithm:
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

## 2. HubConnector with EncounterManager

It's also possible to connect to the hub without using a ASAPHubManager. You can use this approach if you want
to connect to a single hub.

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
This code creates `HubConnector` object and adds a listener. The listener is called when a point-to-point 
connection to another peer is established. An ASAP encounter should be initiated. 
We strongly suggest using our [EncounterManager](https://github.com/SharedKnowledge/ASAPJava/wiki/EncounterManager). 
A working implementation of a listener would be very simple:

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
Peers connect and disconnect from hub. It would be useful to get a fresh peer list from time to time, create a new 
connection to peers etc. Good news: You do not have to implement this algorithm but to use ASAPHubManager

## 3. using a HubConnector with a custom NewConnectionListener
This approach for handling an encounter between peers connected to the hub should only be used if you are using the 
hub for non-ASAP applications or for testing/debugging purposes. If the `notifyPeerConnected` method of 
`NewConnectionListener` is called a StreamPair object and the peer-id of the target peer is passed to it. 
The `StreamPair` provides an `InputStream` and an `OutputStream` which can be used for data transfer with the target 
peer.

Thus, the ASAPHub could be used as a TCP relay server for a wide range of Java applications. The use of a TCP relay 
server enables peers to establish a connection to each other even if they are behind a NAT, do not have a public IP 
address or don't want to expose a public TCP-IP port. 

This example shows how to use the ASAPHub as a TCP relay server. We are implementing a custom `NewConnectionListener`
class named `CustomConnectionListener`. This listener is added to our `HubConnector`.

```java

public class MyApp{
    
    public static void main(String[] args) throws ASAPException, IOException, InterruptedException {
        // initialize HubConnector
        HubConnector hubConnector = SharedTCPChannelConnectorPeerSide.createTCPHubConnector("127.0.0.1", 6000);
        
        // add our custom NewConnectionListener to the HubConnector
        NewConnectionListener connectionListener = new CustomConnectionListener();
        hubConnector.addListener(connectionListener);
        
        // register on relay server with peer-id "alice"
        // if you want to use the hub as a relay server you should set the 'canCreateTCPConnections' parameter to false
         hubConnector.connectHub("alice", false);
        
        // get all peers which are already registered to the Hub
        Collection<CharSequence> peers = hubConnector.getPeerIDs();
        
        // exchange data with target peer bob
        hubConnector.connectPeer("bob");
        /*
        after the connection request was answered by bob the 'notifyPeerConnected' of our 'CustomConnectionListener'
        will be called   
         */
    }

    class CustomConnectionListener implements NewConnectionListener {

        private InputStream is;
        private OutputStream os;
        private String targetPeerId;

        public CustomConnectionListener(...) {
        ...
        }

        @Override
        public void notifyPeerConnected(CharSequence targetPeerID, StreamPair streamPair) {
            os = streamPair.getOutputStream();
            is = streamPair.getInputStream();
            targetPeerId = targetPeerID;
        
        ...
        }

        public InputStream getInputStream(){
            return is;
        }

        public OutputStream getInputStream(){
            return is;
        }

        public String getTargetPeerId(){
            return targetPeerId;
        }
    }
}



```


Have a look in our 
[test package](https://github.com/SharedKnowledge/ASAPHub/tree/master/src/test/java/net/sharksystem/hub) for further examples.
