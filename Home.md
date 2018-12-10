Welcome to the fast-blockchain-on-SGX-facilitated-P2P-network wiki!

![](https://github.com/James-QiuHaoran/fast-blockchain-on-SGX-facilitated-P2P-network/blob/master/architecture.png)

Interface/API provided for the Adapter:
- broadcast(Message m)
- join(NodeProfile np)
- sendTo(String ip, Message m)

Interface/API provided for the Wire Protocol Layer
- send(Packet p, String sender_ip, String receiver_ip)

==================================================================

Wireshark
particular node & normal node -> packet no difference (time, packet, merge into normal, conceptually justify -> guarantee/proof)

no specific target found -> random failure makes sense 

compare eth with gfrr - breakdown

tc -> 100ms 200ms

analysis & detailed plan