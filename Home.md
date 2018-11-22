Welcome to the fast-blockchain-on-SGX-facilitated-P2P-network wiki!

![](https://github.com/James-QiuHaoran/fast-blockchain-on-SGX-facilitated-P2P-network/blob/master/architecture.png)

Interface/API provided for the Adapter:
- broadcast(Message m)
- join(NodeProfile np)
- sendTo(String ip, Message m)

Interface/API provided for the Wire Protocol Layer
- send(Packet p, String sender_ip, String receiver_ip)
