# Welcome to the Ryuretic wiki!

Ryuretic is a modular, programming framework for SDN application development. Ryuretic draws its inspiration from Pyretic, which already offers powerful, modular abstractions for network operators; however, Ryuretic also builds on Ryu's greater variety of packet match fields and its access to advanced OpenFlow protocols. This framework allows programmers to create new, extensible, and more powerful network applications at a much higher level of abstraction. As Pyretic does with POX, Ryuretic places an additional abstraction layer over the Ryu framework for network application development. Additionally, its abstractions allow researchers to target specific layers of the OSI model and install both proactive and reactive rule sets, without immersing themselves in the Ryu architecture.

Using this language, you can inspect targeted packet fields _**pkt[‘*’]**_, and then apply match and action rules using Ryuretic’s _**fields[‘*’]**_ and _**ops[‘*’]**_ dictionary objects. 

This page provides a brief tutorial for using the Ryuretic Platform. 

First, ensure that Ryu has been installed as your controller platform. 

Then, copy the following files from this [Github directory](https://github.gatech.edu/jcox70/RyureticLabs/) to the ryu/ryu/apps/Ryuretic directory or your virtual machine:

1. Ryuretic_Intf.py
2. Ryuretic.py
3. Switch_Mod13.py
4. Pkt_Parse13.py

### About the files: 

* Ryuretic_Intf.py: This is the user interface for the Ryuretic platform. It has five locations (indicated as #[1], #[2], #[3], #[4], #[5] where users can add changes.  

* Ryuretic.py: This is the file that handles events received from Ryu and pushes flow rules to the controller for upload to the OpenFlow switch

* switch_mod13.py: This is a simple, mac-learning application adapted from the original Ryu simple switch. It provided default mac-learning functionality for our controller. 

* Pkt_Parser_13.py: This file converts events into usable pkt objects for users.  

### How to run Ryuretic

1. In your controller terminal type: cd ryu
2. Enter PYTHONPATH=. ./bin/ryu-manager ryu/app/Ryuretic/Ryuretic_Intf.py

[Next Configuring Ryuretic_Intf.py](https://github.gatech.edu/jcox70/RyureticLabs/wiki/Configuring-Ryuretic_Intf.py)
