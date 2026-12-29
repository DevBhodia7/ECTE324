# Network protocol labs

Two labs from ECTE364 at the University of Wollongong in Dubai (Autumn 2025): reading real packet captures in Wireshark, and getting packets across a simulated network of routers.

## 1. Reading packets in Wireshark

I worked through supplied captures to follow what a computer does when it joins a network and opens a web page.

![A DHCP exchange in Wireshark: discover, offer, request and acknowledge](images/dhcp.png)

| Protocol | What the capture shows |
|---|---|
| DHCP | A new device has no address, so it sends from 0.0.0.0 to 255.255.255.255. Four messages later (discover, offer, request, acknowledge) it has one, on loan for a fixed time |
| ARP | Before sending on the local network, a device asks which hardware address owns an IP address. Devices also announce their own address without being asked |
| DNS | One name can return several addresses. A lookup for `www.ietf.org` returned two |
| HTTP | A page request, its headers and the reply, including a 404 for a missing icon |

## 2. Routing between networks in Clack

[Clack](https://yuba.stanford.edu/vns/clack/) is a router simulator that draws every step a packet takes inside a router.

![The simulated network, with four routers and four computers](images/topology.png)

The task was to get a ping from `isprouter` to `router3`, through `borderrouter`.

1. **First try:** no reply. The link between `borderrouter` and `router3` had no addresses yet.
2. **Interfaces:** I brought up both ends of the link as 177.66.55.2 and 177.66.55.3, using a /31 mask because the link only needs two addresses.
3. **Second try:** replies in 26 ms.
4. **Routes:** I added static routes so that `router3` could send traffic back to `isprouter`, and its own pings got replies in 44 ms.

![The packet path inside isprouter, with ping replies in its shell](images/ping.png)

**What changes on the way through:** a router rewrites the hardware addresses in the Ethernet header at every hop, lowers the time-to-live and recalculates the checksum. A bridge passes the frame on unchanged.

By [Dev Bhodia](https://devbhodia.com)
