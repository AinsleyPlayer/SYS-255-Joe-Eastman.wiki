For this lab we will be configuring ad01/Server 2019 and DNS+ ADD Role(s)


**Server 2019**

We will start with configuring ad01

On the ad01 VM - configure the following in the VM Hardware

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a83d216f-49d0-43da-8643-dcf85e6cc7b5)

And turn on the VM

Use default settings except for the Product Key(select do this later) and the Administrator Password.


Turn on the Server Manager(Desktop app) - and disregard the prompt for installation of the server admin center.

------

**Host and Network Configuration**

Click on the “Local Server” Tab 

You can change the  IP/Netmask/Gateway/DNS from here for “Network and Internet Settings” to change them.
IP - 10.0.5.5
Netmask - 255.255.255.0
Gateway - 10.0.5.2
DNS - 10.0.5.2
Click on the  ‘Computer Name’ and change it to ad01-(yourfirstname) and let the computer restart.

Setup should look like this after configured and restarted 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6b45a4c8-698b-4168-b9ed-b029b94c8c2b)

-----

**Check Networking**

Use PowerShell commands ‘whoami’ and ‘ping google.com’ to make sure everything is running properly.
![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/dc61c59f-a792-4e9b-b994-b420b71d22a8)

-----

**Installing the ADDS Role**

Now go back into the Server Manager

For adding the ADDS role, the only not default action you want to take is the “Active Directory Domain Services” on the Features tab. Clock on the restart option in the Confirmation tab.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e430afb3-d9e5-4178-8f42-91e7e067dcc1)

-----

**Promotion**

After installing - click on the little flag so we can go and promote this server to a domain controller. 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/4fb3b663-62be-4995-92c3-c0f3f6214d42)

Click to add a new forest - make the name (yourfirstname).local

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e1879b7c-5579-4d68-bccd-76ebd04997df)

We are going to add in a DSRM password( it is used in case of an error to recover the directory).
-----

**DNS Error**

Because we are using a .local account and not a top level domain, we will get an error, disregard it because we are using it as an internal domain.

-----

**DNS**

With the installation, our DNS has now changed as well to 127.0.0.1 aka the loopback adapter for ad01 (it points to itself)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/caf1cde1-c7d9-4be4-9647-89dda0fd995e)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9f200c3c-bb5f-43da-bf92-620b16bbb36f)

-----

**Adding a DNS Record**

The following shows what happens when you try to access fw01 by name, not IP address. We will however later create a DNS record on our server so that anyone can resolve the domain name fw10.ainsley to 10.0.5.2

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9dece7cf-091e-4aff-8746-eafbe9c64d00)

-----

**DNS Manager**

Click on the DNS tab on the left hand side, right click on the only thing that should be there, and click on DNS Manager.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c21db1ac-af57-4f1c-8067-59aa7f1b7a16)

-----

**Forward Lookup Zone**

Expand the tabs until you get to the yourname.local tab, there should already be a default tab for ad01, so we are going to add one for fw01.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8c7558a3-23eb-44c6-b330-529a4db52037)

From the DNS Manager select New Host(A or AAAA)...


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/985869b0-de0f-4724-89c3-580d894d9b90)

Add the following

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/368b058b-cb00-4042-8b59-d2e9462edcb6)

Just kidding, Joe's labs could never be this easy.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d200f06e-40ca-4d39-ae2a-8877616e6933)

-----

**Reverse DNS**

We actually need to create a New Zone through Reverse Lookup Zones.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/4b74b44b-8821-477a-9a3d-85e545e70756)

The only thing we are adding in is the Network ID - 10.0.5

Then to set back up the TPR, I’ll make it easy for you.
Legitimately just unclick the box, press apply, then reclick the box, and hit apply(do for both)

-----

**Create Named Domain Users on ad01**

On AD01, click on the Active Directory Users and Computers

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/aa25d7ca-b6b5-455f-89cc-96a5c324420f)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/eda172d8-328d-4732-84c1-c60a4f5f2f8e)

And add a new user.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0d48101c-6ac0-42fd-9371-d21a20f4ddb1)

To make sure we remember it is a Domain Administrator account, add a little -adm.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/42e8ee39-7269-4345-abd8-b25363f279d2)

Uncheck the box saying that the user must change password at next login.


Now we are going to give the user some power, click on name and then click “add to a group”, and enter the group name “Domain Admins”

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/df388366-198b-4404-a3a8-978d3f5a0395)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5b3d7c5d-a5f3-4062-a058-2dc21cf55945)

-----

**Preparing wks01 to join yourname.local**

On wks01 change your DNS to 10.0.5.5 because it’s our new server

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/f9a1ab35-9b04-4338-b40e-a9081e448d5d)

With this all put into place, the following commands should work as such.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/06757c93-5222-478d-9b07-735bf04c8aa1)

-----

**Joining wks01 to the new domain**

On wks01 go into Control Panel -> Systems and Security -> System, and click to change, we are going to click from workgroup to Domain, and input the domain name.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/87bd9548-450a-448a-908d-aac7817ae594)

In this instance my domain name is actually ainsley.local -  after joining, your computer will once again restart and you’re pretty much all set!

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1c802b0e-7a92-4928-b679-a683317f20d3)




