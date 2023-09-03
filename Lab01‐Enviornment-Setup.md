
For this lab we are setting up the virtual firewall and Windows 10 configuration(we are using vSphere). ( I will start out doing step by step, but refer to the lab instructions for more information)


We will start out by logging into vSphere with your cyber credentials (it will pop up a warning that the site is unsecured, ignore it).

We will be using PfSense for our firewalls for routing on both LAN and WAN in our vSphere (According to their website they are a “free and open source firewall and router that also features unified threat management, load balancing, multi WAN, and more”)



Clicking on the fw01 tab in our VMs, scroll on the window on the right side until you see the box labeled “VM Hardware” and click to edit it. From there click on the top right “Add New” bar, and add a new network adapter, make sure the setup looks like this

This will “cable” the fw VM’s for 2 network adapters

Exit out of that for now.
—---------------------

Now, we will click the power button in the “actions” tab on the top right, then click to open it, you should now see a black and white window welcoming you to PfSense, the default passwords will be used here for now. 

PfSense automatically is assuming that the first interface will go to our LAN, we don’t want that and will change it







—--------------------------

Next we are going to add a new local admin user 
To get here, click on the little window and type in ‘lusmgr’(if you don’t type in the whole thing it won’t pop up.

Add a new user and change their group type so they have admin accessChange the group to be an admin by entering this in = WKS01-AINSLEY\Administrators

Go into your new account
To change the ipv4 settings follow the screenshots to get there the IP address should be 10.0.5.100
The subnet mask should be 255.255.255.0
The default gateway should be 10.0.5.2
The preferred DNS server should also be 10.0.5.2

—----------------------

Next we setup the PfSense(login using defaults)



Check to make sure all your information is as follows

And you’ve recreated the hellscape!
