In this lab we will be installing PuTTY on our wks-01 and by using Linux we will be adding a DHCP service on dhcp01

**PuTTY, Downloading, and Configuring**

To install PuTTY - Open your workstation and open chrome (or whatever browser you're using), google PuTTY, click to download it, and download the 64-bit x86 windows installer, and install it, etc.

Now, when it is downloaded, open PuTTY, you are going to click on the SSH for the ‘Connection type’, and type in your dhcp01 into the ‘Host Name’ section, and the same into the ‘Saved Sessions’ bar, then click safe to save that session name.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1a489c4c-0931-4f56-9384-207caa29e059)

Save the session, then click “load”

Then click “Open”

After opening the session, if you get a blank screen where you are unable to type within it, just close PuTTY and open it up again etc.
—--------------

**Logging In**

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/43c84a2f-52b9-46b0-8b85-afb009202046)


When you are able to type, put in your name, then password to log in.
—------------

**Install DHCP Services**

We are going to type in some Linux commands here, first we will type in ‘pwd’ which means “Print Working Directory” which shows the path of the current working directory that starts from the root. Next we will use ‘hostname’ which tells you the hostname of the computer that is attached to the network, and ‘whoami’ which tells you who the current user is.

Now on to the next command ‘sudo yum install dhcp’ we use ‘sudo’ to give temporary access to a user with higher permissions, allowing us to do stronger things, to use that for a longer time you can use the command ‘sudo -i’ and later type ‘exit’ when you want to leave that ability. ‘yum’ is the primary package management tool that is used to install, update, remove, and manage software packages.

‘sudo yum install dhcp’ will install dhcp

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b3001302-1d85-478b-97e6-056badd48102)


When prompted put in a ‘y’

—--------------

**Configuring DHCP Services**

To configure DHCP, we need to get to an editor, we will use the command ‘sudo -i’ and login with our password again, then use the command ‘vi /etc/dhcp/dhcpd.conf’

‘vi’ is one of Linux’s main text editors, along with ‘nano’

We will type in the following. To start typing press the ‘i’ button on your keyboard. Do this carefully, and make sure there are no spelling errors.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e5a95424-bf02-4091-ba91-c827fdedf8d4)

To save, click the esc button,  then type in :wq and hit enter
—----------------

**Starting DHCP Services**

To start our dhcp, we need to use the following commands as shown in the screenshots (the d at the end of dhcpd means Daemon, which means service in Linux lingo).

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/30ef7226-cb86-4713-a1a2-226eaa79b242)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/f20a616a-2d14-4889-81aa-b2eb6563214e)

—-------------------
**Enabling the service to start at boot**

We need to enable dhcp so it won’t fail when the service is rebooted. 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/bbe02e1b-a2bc-46ce-b8ed-8c011fca5e9d)

—-------------

**Configuring the Firewall to allow incoming DHCP requests**

The default configurations of CentOS enable the firewall and let both ICMP and SSH requests through. The DHCP server won’t work until we enable the firewall, we will use firewalld and firewall-cmd utility to do this. The command ‘firewall-cmd –list-all’ shows us the defaults on the firewall that allows dhcpv6-client and SSH, we will add the DHCP services.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3c6f0bf8-b3f4-4565-8d4b-439dd185a887)

These commands will add the ports we need for DHCP permanently, to make it permanent, we add the –permanent command, not adding this means when you reboot, you lose it.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3cbbd5ee-96fa-4529-b073-7bc44c06ad0d)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7625cbde-ed91-4c4a-99da-eb4b48af6140)

Logout of root now and then type in exit again to get out of PuTTY

—---------

**Windows 10 DHCP Client**

Because you’re a privileged user, you will re-configure our networking on our workstation to use dynamic routing instead of static addresses.

Go into your ethernet, and go to your IPv4  and we are going to edit it to be automatically by clicking the buttons as such. 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8cc667e7-51fb-406f-aec8-2c286a1ce3f2)



After doing this, go back to PowerShell to make sure that your IP and DNS looks good by using ipconfig /all.
—-----

**Commands to know **

We will go over a few commands that we will use soon:


On PowerShell:
ipconfig /release (this command releases the current DHCP release)
ipconfig /renew (this command will renew the DHCP)

Linux
cat (writes the file /var/log/messages to the screen)
| (also known as a “pipe” and it sends the output of the previous command to the next command
grep wks01-yourname (filters input for the string ‘wks0-yourname’)

—--------------------

**Changing Lease Time**

We are going to change the default lease time to being minimum 1 hours to maximum 4 hours, we will go back into vim and edit what we did earlier with the command ‘sudo -i’, then login, then the command ‘vi /etc/dhcp/dhcpd.conf’, pressing ‘i’, and editing the following at the end, then saving it with :wq. 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b5324b97-122b-4da1-bf27-da83b0375a87)

https://linux.die.net/man/5/dhcpd.conf

We will now restart dhcpd

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1de2edc2-6267-4829-a9f9-dfc9086d94c5)

Close out of PuTTY, and open Powershell, release the DHCP then renew DHCP. Make sure that everything looks good by making sure with ipconfig /all

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d8e4488e-4ca3-40c6-bdd8-bbc1752a9ff1)

And Then we’re done.

—----------

Here are three other things I have learned related to DHCP and their Wireshark related packets

BOOTP
DHCP’s transport protocol is BOOTP - BOOTP(made in the 1980’s) was a more equipt alternative to RARP - the then used address assignment protocol. BOOTP also allows bootstrap information that allows a client to be in contact with a server for a file download, this, along with the addition of other vendor options resulted, eventually, in DHCP.


https://wiki.wireshark.org/BOOTP


wireshark.org/docs/dfref/b/bootp.html


bootp.bad_bitfield is a label that shows a bogus bitfield

bootp.client_id_uuid is a globally unique identifier used to be a client identifier(UUID)

