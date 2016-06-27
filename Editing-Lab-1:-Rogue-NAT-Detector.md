In this lab, you will you will implement your solution using Ryuretic, a Domain Specific Language (DSL), which is a modular programming language for Ryu. Using this language, you can inspect targeted packet fields _**pkt[‘*’]**_, and then apply match and action rules using Ryuretic’s _**fields[‘*’]**_ and _**ops[‘*’]**_ dictionary objects. 

First download the VM from SDNHub (http://sdnhub.org/tutorials/sdn-tutorial-vm/) and follow the provided instructions. You can directly download the OVA file from their file server at the following links: [64-bit | 32-bit]. Assuming you downloaded the file to your Download folder, you will find SDN_tutorial_VM.ova there and may wish to move it to another location where you store your virtual machines (e.g., .../Documents/vms). 

Next, Open up VirtualBox (assuming it is installed) and setup your VM. 
File → Import Appliance → ...Documents/vms/SDN_tutorial_VM_64bit.ova
Tweak Defaults: RAM: 4GB; Name: RyureticTutorial
Click Import and start the VM (Username and password are both “ubuntu”)
<br><br>
Open a terminal (Cntl+Alt+T)

$ sudo apt-get update <br>
$ sudo apt-get install gedit idle -y (useful editors) <br>
$ pip install ryu (ensures all ryu files are paths are current) <br>

<br>

Now visit https://github.gatech.edu/jcox70/RyureticLabs  and download the following files into their respective directeries: <br>
* mininet/examples/Ryuretic/RogueNat.py <br>
* ryu/ryu/app/Ryuretic/Ryuretic_Intf.py Ryuretic.py Pkt_Parse13.py switch_mod13.py

For the complete Lab, visit the following link:
[Complete Lab Document](https://docs.google.com/document/d/1nKlS9QQVZhL6T8aTKsl4yKZxuz6dX1RYA1nmYCqpB2c/edit?usp=sharing)
