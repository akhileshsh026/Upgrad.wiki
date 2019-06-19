# Peer-to-Peer Network
How do two computers usually communicate? For example, imagine that you have to send an email to a certain person called Alice. What do you do?  You follow the below steps:

You open an email application such as Gmail, type in your email
Provide an email address of Alice
Hit the send button
But how does the email reach Alice internally? It follows the below process:
When a message is sent, the email client sends the message to a server which is responsible for receiving, storing as well as sending such messages to their correct location.
When the message is received, the server checks and verifies the email address at which it needs to be sent. It first checks whether the domain name is valid or not. A domain name as you learnt previously is a website or domain associated with that particular email address. For example, if you are trying to send an email to Alice at "alice@gmail.com", then the domain of Alice's email address will be "gmail.com". So when the message is received at the server, the server then tries to find the domain, i.e. "gmail.com" in a lookup book. This lookup book is called the Domain Name Server or the DNS. You can imagine this DNS as a lookup book which stores which domain name corresponds to which IP address.
Now when our main server looks up the IP address of Alice's email address, it tries to connect with that particular remote server in which Alice's IP address is located. Once the connection is made, the main server sends the message to the remote server for further handling. The remote server then has the duty of sending the message to Alice.
**___A peer-to-peer (P2P) network is created when two or more computers are connected and share resources without going through a separate server computer. A peer-to-peer network is designed around the notion of equal peer nodes simultaneously functioning as both "clients" and "servers" to the other nodes on the network. This model of network arrangement differs from the client-server model where communication is usually to and from a central server. The computers or machines which are a part oh this P2P network are called the nodes of the network.___**

