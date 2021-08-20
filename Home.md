[ASAP encounter](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPPeer#asap-encounter) is the very basis of our ASAP P2P network. Peers are understood as independent entities how exchange information whenever possible. ASAP app can work without any infrastructure at all solely based on ad hoc networks. 

This feature can be seen as a back up position. If nothing works - we have at least Bluetooth and our gossip protocol.

This feature can be seen as high security setting. Your application gets [full control over the used network](https://github.com/SharedKnowledge/ASAPJava/wiki/ASAPHops).

Ad hoc networks are not topic of this ASAP project. Using Internet and overlay networks (like TOR) as basis for your ASAP are.

# Encounter over IP networks
Most ASAP apps are assumed to run on mobile phones. How can we establish an Internet connection between two phones? In theory, we could open a server socket (at least) on one side to which the other side could connect. 

That is out of the question in real world scenarios. 1) How would the other side get IP address of this phone?. 2) We do not want to have a mobile phone with an open server port. Phones are vulnerable devices. We do not want to worsen the situation.

A hub is a process. It runs on a machine with an open port. An ASAP peer can connect and register itself with an (its) ID. Hub provides a list of other registered peers. A peer can ask hub to create a connection to another peer.



# Javadoc
[Javadoc](http://www.sharksystem.net/asap/javadocASAPHub/)
