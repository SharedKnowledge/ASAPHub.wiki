[ASAP encounter](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer#asap-encounter) is the very basis of our ASAP P2P network. Peers are understood as independent entities how exchange information whenever possible. ASAP app can work without any infrastructure at all solely based on ad hoc networks. 

This feature can be seen as a back up position. If nothing works - we have at least Bluetooth and our gossip protocol.

This feature can be seen as high security setting. Your application gets [full control over the used network](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPHops).

Ad hoc networks are not topic of this ASAP project. Using Internet and overlay networks (like TOR) as basis for your ASAP are.

* [Encounter over IP networks](#encounter-over-ip-networks)
* [Security considerations](#security-considerations)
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



# Hub API




# Javadoc
[Javadoc](http://www.sharksystem.net/asap/javadocASAPHub/)
