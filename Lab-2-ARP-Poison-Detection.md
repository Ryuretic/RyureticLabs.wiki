In this lab, you will use the virtual machine and Ryuretic scripts used in the previous lab. Address Resolution Protocol (ARP) is a stateless protocol used by network devices to find the physical address (media access control) belonging to the IP address of other devices on the network. Hosts send out ARP-request (who has) messages asking who has the MAC address belonging to an IP address. Then, the host owning the IP address should respond with an ARP-reply (is-at) message telling the querying  host that the desired IP address is at their MAC address. However, this reply can be spoofed by an attacker in order to fool the querying host into believing that the IP address belongs to the attacker’s MAC address. This attack is called ARP Poisoning, and it allows the attacker to subject the victim to other attacks like packet dropping (blackholing), rogue server, and Man in the Middle (MitM) attacks.  

In this exercise, you will observe packet fields pkt[‘*’] and write a script to detect spoofed address resolution protocol (ARP) packets. When a spoofed ARP packet is detected, return appropriate values for Ryuretic’s fields[‘*’] and ops[‘*’] dictionary objects.  

## Setup 
This lab will use the virtual machine from Lab 1 (Ryuretic). If not downloaded previously, visit https://github.gatech.edu/jcox70/ RyureticLabs  and download the following files into their respective directories: 

1. Location: [mininet/examples/Ryuretic/](https://github.gatech.edu/jcox70/RyureticLabs/tree/master/mininet/examples/Ryuretic)
   * ARP_Poison_Topo.py
   * ARP_Poison.py
   * The other files were downloaded in the last lab and will be used again.

2. Location: [ryu/ryu/apps/Ryuretic/](https://github.gatech.edu/jcox70/RyureticLabs/tree/master/ryu/ryu/app/Ryuretic) 
   * Ryuretic_Intf.py (you can use your previous file or download a new copy)
   * Ryuretic.py  
   * Pkt_Parse13.py
   * switch_mod13.py

3. This lab will also requires additional software (scapy and netifaces) for your ARP Poison module
   * Install Scapy: $ sudo apt-get install python-scapy
   * Install: netifaces: $ sudo pip install netifaces

The ARP_Poison_Topo.py file is a python script that builds a mininet topolology consisting of a switch (s1), NAT (nat), and six hosts (h1, h2, h3, h4, h5, h6) connected to s1. In this topology, h2 is our attacker, and h1 is our victim. 

[Link to Lab](https://docs.google.com/document/d/12otQ3IPnI-Azi-74jLdj7ZJDei-PkhpKRIsneLySSKE/edit?usp=sharing)