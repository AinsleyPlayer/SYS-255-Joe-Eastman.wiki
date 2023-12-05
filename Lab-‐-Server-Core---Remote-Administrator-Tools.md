In this lab, we will be setting up a Windows 2019 Server Core machine to act as a file server, and we are using the command line to do our usual local tasks (such as changing the IP address, server name, and the works). We will also connect our new FS01 server from AD02 using RSAT and add File Services.

We will set up our hardware first.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/56fec56d-261a-47ee-a805-7b348e770925)

----------------

Our layout for this server core goes as follows:

hostname = FS01-firstname
Domain = yourdomain.local ([FQDN](https://en.wikipedia.org/wiki/Fully_qualified_domain_name) = fs01-firstname.yourdomain.local)
IP = 10.0.5.8
Gateway & DNS IP’s
Join the server to your AD domain, after new OS is configured as previous OS’s
Connect to new server from ad02 using RSAT and add the File Services Role
Create a security group

-----------------

After we set up our hardware, we need to power on the box, the first thing we will need to do is change the password

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/618479c5-f2ea-4e59-9c56-1b8c55628172)



After setting your password type in the command “sconfig” and enter in “2” and enter in the name “fs01-ainsley” for your computer name.

After entering in the name and confirming it, the computer will reload.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/17f5f46c-e32e-49f0-b68f-a2d78320fe9a)

We will next be pressing “8” to change the network settings and set all of our IPs etc.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/12e9276d-e152-4322-b628-cce47dd58f0d)


After setting up the network adapter, we will be joining our DNS server.
—---------------
When you join the DNS server, we next need to make our way over into AD and add our new box into DNS forward and reverse lookup

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/4650ab05-c727-41f3-bad7-3e10c7834b89)

—------------
We will next be back in FS01 and log into our AD Domain -adm account via the ‘other user‘ option

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/095bf3f9-d454-4f41-87e7-1dcbc269ee11)


—-------

After setting the network, computer name, and update settings, and joining the AD domain, it should look like this

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/10d8bfb2-2564-45aa-8e07-4f9172b76a8f)

Reboot the system after connecting to the domain


Type in “15” then type in “exit” and hit enter

Sign out
And hit escape when seeing to enter in info for the administrator 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9a2aa21b-bc7a-4aab-b146-8f82ca442f64)

We no want this

Then go to “other users”

Log into -adm account


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/87411e0c-8a92-4547-b6a6-a5ea7ebbc5d6)

Make sure that FS01 shows up in Computers

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c243f21a-bfd8-4d19-a018-bd242c2239f8)


---------------
Next, we are joining the servers


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/92204a65-71af-4d83-8d47-de2a96451d1c)



![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b7b5dcea-821c-41ac-880e-06f00a992f24)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7ed5552d-6a37-473c-ba55-bebe35b50203)

And click 'ok'

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d8fbad2e-bbe5-43cd-8181-0f34d38ba87c)

----------------

For the next bit (RSAT) we will do the following

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9bb891f3-c288-4b33-ae4d-bf49ab8023dd)

We are going to add features to our AD02 server

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/59b48731-9c99-46f3-a4b8-6e714fecc44b)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/94f5a862-0af7-4977-bf43-4c78ce724956)

We are going to confirm and download the installations, also allow for restart if needed.

—------------

Next, we are adding FS01 to all servers

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5673a56e-c414-4b82-8a17-820d47ba83ad)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/684017fe-fd3d-46fa-b432-dd10fc187911)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/66177933-d9c2-4d4f-8649-cc89f5577be2)

We now have access to AD02 and FS01 from AD02

—-------

Next up is creating this OU structure from AD02

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/2adc2501-98ac-484b-a1d9-ef89678dda61)

Inside of our AD users and computers, go inside of ‘Groups’ and make a new security group called ‘Sales-Users’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/412f4ceb-1e86-46e2-a35f-ccec7a6fe04e)

Now we will be making two users in the normal ‘Users” OU, Bob and Alice who will be standard domain users.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/42af4fb4-ae88-4018-9e66-a09f52bdecbf)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/110e06e0-0e22-4d89-9fd0-e48df5d158ef)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d56ac7bd-8e31-4f6e-b162-4daa3811e2cd)

Now we will add Alice to the ‘Sales-Users’ group

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/840a15ad-5805-4ddf-a198-58ded05475ef)

-----------
We will now be using RSAT to add to FS01 and create Sales User share

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/70fddb16-fb67-4e6d-8cbc-5f3ccedfa617)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/95376254-0f1b-48de-84b1-c3ce36e4488e)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ae55062a-d5a8-4d27-8456-c106ea05eabc)

And install.

---------------
Now, reopen FS01 so we can run a command to open the firewall which manages the File Server 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0a83d0b8-b59d-494d-8d23-bca0b1885fd2)

—---
Next, on AD02 we are going to connect to FS01 using File Server Resource Manager to test the command just ran above.  Make sure to select Files and Storage Services -> Servers.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ed1d5c84-d3d2-4f9d-b218-acddf117a77b)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a1573923-698c-4e8d-ab6d-8cb583d20db2)

-----------

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/717e4522-6727-4540-98cc-551fe58537e9)


-----------
Next, we will create a New Share on FS01

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/f2342379-73ac-4400-9cc3-707ff00e7cd3)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3d11c159-ee5f-4bfe-92ae-c6b47aab0791)

We are going to create “SMB Share - Quick”

We are not touching the Select by Volume stuff


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/05f1edab-7e5d-4114-acef-f4dff73f40be)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a2ee140a-2af4-4a59-87c6-1d3968d319d0)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a2bb4504-e55f-4b1d-a748-49e5e84bcfa4)


Confirm everything.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/168d3f89-a895-4761-9762-5631bcb6c7de)

—-------
We are going to customize permissions and assign the Sales-Users Group created earlier with Full Control Custom Permissions to the share.  Remove "Everyone access to the Share".


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1c022550-8acf-426b-b84a-de97359bdeec)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/f7ae64ed-4612-4a3f-93a1-377841536c19)


We are going to remove this and add a new one to give Sales-Users full control


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/42d7be65-723b-4588-adba-0e2479b11a68)


—-----------

We will test the access of Alice and Bob

First, Alice

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/da8da504-71d3-47c2-9ee8-721ceac68464)

Alice, can in fact read, and write


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c990057d-d182-4870-a926-9750aad625ae)


Bob has no access


—----------

Lastly, we need to  Research and Create a Group Policy to Map the S:\ drive to the \\FS01\Sales share for all users in the Sales-Users group (https://activedirectorypro.com/map-network-drives-with-group-policy/)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c48b4177-e8bd-4e3e-af7c-bf95626e54ed)

We are going to create a GPO

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/51b99014-d72d-4b01-a9ed-aa34c8181ece)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3a86f527-0570-420a-8e61-4d99a1d2d846)


We will now edit it, by right-clicking and selecting ‘edit’, then make our way to Drive Maps


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3df45b4f-9cdd-4352-a73f-0c453b18b615)

We will make a new Mapped Drive

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ee1c8c9c-d40b-490d-b1fc-df71b56f8ad6)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/13e1fa5c-2533-4c26-ae9f-12b055cc0a07)



And click ‘apply’
Next, go over to the ‘Common’ tab


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/89e70ce5-8222-4120-a632-6684f0fe2cc4)

Click on ‘Run in logged-on user’s security context (user policy option)’ and ‘Item-level targeting’ click the button that says ‘Targeting’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/be406173-fac9-4359-82cb-fd1c226b15f0)

—-------

We will then add a new item

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/804f2623-9d02-44d5-bead-5afb12ce0116)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3162380c-25cd-48b4-9cac-dc28d31851f3)

Mapped Drive

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/035fd3a1-7faf-43a6-9110-91e32b1c1529)

--------------

Now, if we go and log in as Alice, we can see the drive

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/99c2ef0c-e2a1-4688-9d53-f1696752d10e)


But Bob can not see the drive


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/245e14f1-3756-49c8-99c9-364b475b2c05)


That's all!!









