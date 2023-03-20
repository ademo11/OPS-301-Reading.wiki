# What is the main purpose for implementing NAT on a network? The idea of NAT is to allow multiple devices to access the Internet through a single public address. To achieve this, the translation of a private IP address to a public IP address is required.

# At what layer of the OSI model does NAT happen? Layer 3

# What happens to packets when NAT runs out of addresses in the pool of available IPs? If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

# What disadvantage does using NAT pose for routers? Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

# Refrence
<https://www.geeksforgeeks.org/network-address-translation-nat/>