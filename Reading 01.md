# What does “OSI” stand for?
 # OSI stands for Open Systems Interconnection

# List the 7 layers of the OSI model and what each one is responsible for.
  # 1. Physical Layer (Layer 1) :
   # The lowest layer of the OSI reference model is the physical layer. It is responsible for the actual physical connection between the devices. The physical layer contains information in the form of bits.
# Bit synchronization: The physical layer provides the synchronization of the bits by providing a clock. This clock controls both sender and receiver thus providing synchronization at bit level.
# Bit rate control: The Physical layer also defines the transmission rate i.e. the number of bits sent per second.
  # Physical topologies: Physical layer specifies the way in which the different, devices/nodes are arranged in a network i.e. bus, star, or mesh topology.
 # Transmission mode: Physical layer also defines the way in which the data flows between the two connected devices. The various transmission modes possible are Simplex, half-duplex and full-duplex.
# Data Link Layer (DLL) (Layer 2) The data link layer is responsible for the node-to-node delivery of the message. The main function of this layer is to make sure data transfer is error-free from one node to another, over the physical layer. When a packet arrives in a network, it is the responsibility of DLL to transmit it to the Host using its MAC address. 
# Network Layer (Layer 3) : The network layer works for the transmission of data from one host to the other located in different networks. It also takes care of packet routing i.e. selection of the shortest path to transmit the packet, from the number of routes available. The sender & receiver’s IP addresses are placed in the header by the network laye
# Transport Layer (Layer 4) : The transport layer provides services to the application layer and takes services from the network layer. The data in the transport layer is referred to as Segments. It is responsible for the End to End Delivery of the complete message. The transport layer also provides the acknowledgement of the successful data transmission and re-transmits the data if an error is found.
# Session Layer (Layer 5) : This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security.
# Presentation Layer (Layer 6): The presentation layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. 
# Application Layer (Layer 7) :At the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. This layer also serves as a window for the application services to access the network and for displaying the received information to the user

# Which layers are the “hardware layers”? What does that mean?  Physical Layer (Layer 1) :It is responsible for the actual physical connection between the devices

# Which layers are the “software layers”? What does that mean? Session Layer (Layer 5) :This layer is responsible for the establishment of connection, maintenance of sessions, authentication, and also ensures security

# What Is Wireshark and How Is It Used? Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Wireshark will help you capture network packets and display them at a granular level

# What is a packet? Packet is the name given to a discrete unit of data in a typical Ethernet network
# What 3 high-level things does Wireshark accomplish? 
 # Packet Capture: Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.
 # Filtering: Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.
 # Visualization: Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.