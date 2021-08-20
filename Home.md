[ASAP encounter](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer#asap-encounter) is the very basis of our ASAP P2P network. Peers are understood as independent entities how exchange information whenever possible. ASAP app can work without any infrastructure at all solely based on ad hoc networks. 

This feature can be seen as a back up position. If nothing works - we have at least Bluetooth and our gossip protocol.

This feature can be seen as high security setting. Your application gets [full control over the used network](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPHops).

Ad hoc networks are not topic of this ASAP project. Using Internet and overlay networks (like TOR) as basis for your ASAP are.

* [Encounter over IP networks](#encounter-over-ip-networks)
* [Security considerations](#security-considerations)
* [insanely high security scenario](#insanely-high-security-scenario)
* [Hub API](#hub-api)

# Encounter over IP networks
Most ASAP apps are assumed to run on mobile phones. How can we establish an Internet connection between two phones? In theory, we could open a server socket (at least) on one side to which the other side could connect. 

That is out of the question in real world scenarios. 1) How would the other side get IP address of this phone?. 2) We do not want to have a mobile phone with an open server port. Phones are vulnerable devices. We do not want to worsen the situation.

A hub is a process. It runs on a machine with an open port. An ASAP peer can connect and register itself with an (its) ID. Now, there is a connection between peer to hub over an IP network, most probably Internet. We call it a hub connection. There runs a hub protocol between both side. Hub provides a list of other registered peers.  

Assumed, Alice and Bob have registered to a hub. Alice knows that Bob is also connected to this hub. Alice could ask hub to create a connection to Bob.

Hub would ask Bob to connect to Alice. We talk about a data connection to separate it from the previous hub connection. It is still an IP connection. One is used to run the hub protocol. The other (data connection) is used to run an ASAP encounter and to exchange data.

There are two different ways to establish a data connection:

* Hub creates a new temporary server socket. It asks Bob to connect to this socket. A new connection would be created. Bob would have two connections to hub: Hub and data connection.

* Hub and peer stop the hub connection for a while. The already existing IP connection will be used to run the data connection.

There will be a data connection from hub to Bob in one way or the other. 

Now, hub would do the same with Alice. Hub has got two data connection, one to Alice, one to Bob. More specific, it has got input and output
stream from both sides. Hub has no intention to send any data to either side. It links both connection. It links Alice’ output stream to Bobs’ input stream and vice versa, see [StreamLinks](https://github.com/SharedKnowledge/ASAPJava/wiki/Utils#streamlinks) for details.

Alice and Bob have got a point-to-point connection to each other and can run an ASAP encounter.

# Security considerations
You should **not trust any infrastructure element when it comes to security**. You can have a look in our hub implementation. You would see that no transmitted data a logged etc. But you cannot be sure what hub really runs on a system.

Consider hub and IP connection as militarized zone. Assume only the worst. Any communication is watched. There will be endless attempts to analyse and even modify your communication.

[Point-to-point encryption](https://github.com/SharedKnowledge/ASAPJava/wiki/settings#point-to-point-security) is not optional for most thinkable applications. Just switch it on. ASAP has anything that is required.

## your traces in Internet
Hub will see IP addresses of both side and peer IDs. Mobile phone do not have fixed IP addresses. Internet data are logged by different parties. There will always be a way to find out what IP was connected to hub.

Apps with high security needs can change peer ID frequently. Tracking would be less easy.

### insanely high security scenario
Apps with insanely high security could leverage our ASAP gossip feature. Just a single idea for illustration: Alice might want to send a message to Bob. Alice would use end-to-end encryption. Only Bob could decrypt the message.

Alice would not send this message directly but deliver it to other peer be means of e.g. Bluetooth. Clara, David and other peer could get that message. David might connect to a hub and meet Evelyn. They use point-to-point encryption. Potential eavesdroppers would log an encrypted communication between two entities. They could find out who was behind the temporary IP address with serious efforts. They have learned: David and Evelyn exchanged an encrypted message.

ASAP is a gossip protocol. Evelyn would transmit Alice’ message further until it reaches Bob. ASAP behaves very similar to an onion network like TOR in this scenario. 

Data encryption is well known. This feature makes it virtually impossible to figure out that there was a communication between Alice and Bob at all. **Alice and Bob could even hide their existence** if they are careful.

# TCP Hub
There is one hub implementation right now, see [TCPHub](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/net/sharksystem/hub/hubside/TCPHub.java). It is single class with a main-method. Launch it. Use parameter -help to get information about possible parameters.

# Hub Connector
Peers only can connect via a TCP connection. There are other protocols under construction. TCP only yet. Class names in that project had the 
tendency to become quite lengthy.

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

## ASAPHubManager
You can add and remove ```HubConnector ``` object to a [ASAPHubManager](https://github.com/SharedKnowledge/ASAPHub/blob/master/src/net/sharksystem/hub/peerside/ASAPHubManager.java). This manager performs a simple algorithm:

1. Get a fresh list of peers from each connected hub
2. establish a connection to each peer - peers newer met first
3. wait a while
4. Go back to step 1

```java
// create an encouter manager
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

Haave a look in our [test package](https://github.com/SharedKnowledge/ASAPHub/tree/master/tests/net/sharksystem/hub) for further examples.
# Javadoc
[Javadoc](http://www.sharksystem.net/asap/javadocASAPHub/)
