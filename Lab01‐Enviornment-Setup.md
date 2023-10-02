
For this lab we are setting up the virtual firewall and Windows 10 configuration(we are using vSphere). ( I will start out doing step by step, but refer to the lab instructions for more information)


We will start out by logging into vSphere with your cyber credentials (it will pop up a warning that the site is unsecured, ignore it).

We will be using PfSense for our firewalls for routing on both LAN and WAN in our vSphere (According to their website they are a “free and open source firewall and router that also features unified threat management, load balancing, multi WAN, and more”)



Clicking on the fw01 tab in our VMs, scroll on the window on the right side until you see the box labeled “VM Hardware” and click to edit it. From there click on the top right “Add New” bar, and add a new network adapter, make sure the setup looks like this

<img width="453" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/dd2bc2d0-0336-4f21-994e-2d3ffa9a32d3">

This will “cable” the fw VM’s for 2 network adapters

Exit out of that for now.
—---------------------

Now, we will click the power button in the “actions” tab on the top right, then click to open it, you should now see a black and white window welcoming you to PfSense, the default passwords will be used here for now. 

PfSense automatically is assuming that the first interface will go to our LAN, we don’t want that and will change it




<img width="470" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c6ad3ec6-d53c-45f5-85bb-29c534e5f1b6">



—--------------------------

Next we are going to add a new local admin user 

<img width="469" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1016727c-444c-4425-96c8-1a0bab0e14cc">

To get here, click on the little window and type in ‘lusrmgr.msc’(if you don’t type in the whole thing it won’t pop up.

Add a new user and change their group type so they have admin access. Change the group to be an admin by entering this in = WKS01-AINSLEY\Administrators

<img width="328" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0bfcb95a-8648-436b-9eea-2bd6ff8d3245">
<img width="491" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8817ecc4-2343-4242-a79f-ff8553df6560">

Go into your new account
To change the ipv4 settings follow the screenshots to get there
<img width="470" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/2bc564e4-4420-4885-a092-99ab559ae5b8">
<img width="470" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9cf45389-9a7e-471d-b008-9818513979eb">
<img width="481" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cf8ef1d3-0550-46f2-abc7-0e62c4c65be6">
<img width="472" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9e9ed75c-d12e-49f8-baf7-c4f61d63376f">

 the IP address should be 10.0.5.100
The subnet mask should be 255.255.255.0
The default gateway should be 10.0.5.2
The preferred DNS server should also be 10.0.5.2

—----------------------

Next we setup the PfSense(login using defaults)

<img width="466" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/4a3552b7-675e-468d-a10c-de36b6d9f844">
<img width="468" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d4e89bc7-64b5-4bd9-9011-b2c0432620b8">


Ping champlain to make sure things work

<img width="472" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d80a4e36-2b5b-4718-a70b-bd97fb75734a">



Check to make sure all your information is as follows

<img width="386" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d86a22d7-031b-4f7a-8c1d-b21ea1a82ff2">
“whoami”(which gets a response telling the computer’s username and domain name information), “hostname”(which gives you the computer’s host name), “ping -n 1 google.com”(which sends one packet to google.com and returns one back), and “ipconfig /all”(which tells you all the configurations of the computer).

Check using ipconfig /all that information is correct
Three technical terms or steps I was unfamiliar with were
1 -”tracert -h 3” how to control the number of hops shown on the command prompt.
2 - ‘Pfsense” as a whole I hadn’t heard of before, so learning of it’s existence, and getting more familiar with it was interesting.
3 - Setting up an IP interface through another system

And you’ve recreated the hellscape!
