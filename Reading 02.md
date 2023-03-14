# What is a Port Scanner and How Does it Work?
 # A port scanner is a computer program that checks network ports for one of three possible statuses – open, closed, or filtered. However, attackers use port scanners to detect possible access points for infiltration and to identify what kinds of devices you are running on the network, like firewalls, proxy servers or VPN servers.  Port scanner does is send a packet of network data to a port to check the current status.

# What is a port? A port is a virtual location where networking communication starts and ends (in a nutshell

# What does a port scanner send to a port to check the current status? A port scanner sends a network request to connect to a specific TCP or UDP port on a computer and records the response.

# When a port scanner sends a request to connect, what are the three possible responses? Describe them. 
 # Open, Accepted: The computer responds and asks if there is anything it can do for you.
 # Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
 # Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.

# What is the difference between TCP and UDP?
 # TCP and UDP are the two most common protocols in use for Internet Protocol (IP) networks. Transmission Control Protocol (TCP) is a nice orderly transaction protocol: TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.
 # UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.

# Common Ports

# List and describe the ports used for the following:
# Telnet
 # SSH- Port 22
 # DNS- Port 53
 # SMTP- Port 25
 # HTTP-Port 80
 # HTTPS- Port 443
 # RDP- Port 3389
 # Ping- Ping dont have no port on the ICMP

# References
 # <https://www.varonis.com/blog/port-scanning-techniques>
