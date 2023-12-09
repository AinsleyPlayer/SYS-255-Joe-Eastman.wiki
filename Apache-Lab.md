**Objectives:**
Setup blog01 (or web01)
Install httpd
Configure httpd
Join web01 to AD domain

**blog01**
IP: 10.0.5.20 (or 10.0.5.4 if you're using web01)
Hostname: web01-yourname
Named sudo user
You know the rest
----------------------

**Setup**

First things first, we are going to set up our new box (for other people it would have been web01, but I’m doing this as makeup, so it’s on blog01.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/88b55622-48c7-4316-ab88-30dbf0a82e0d)


Make sure network adapter is set to LAN

--------------

**SSH Security**


We will be logging into our root browser with the username as ‘root’ and the password as the default password given at the beginning of the semester.

SSH Security

We are going to be configurint the following, as the following (click by click instructions in past Linux lab)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/85e5a24f-4e34-4637-967b-fb32b8370167)

We will be changing the name to blog01-ainsley

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cbb82dfd-3875-4f0a-b192-c48708010cd3)

—--------------------------------

Because my IP address wasn’t loading before we are using the commands 'ifdown ens129’ then the command ‘ifup ens129’ and making sure everything checks out with the command ‘ifconfig’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c3aa9d73-81d6-4d96-a46e-d03825f77172)


—-------------------------
Using the command ‘sudo nano /etc/ssh/sshd_config’ we are going to change things so you cannot permit root login, so under the line ‘#PermitRootLogin’ change it from ‘yes’ to ‘no’ then do Ctrl + O to write this, then Ctrl + X to quit


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5b04d4f7-b350-4770-9063-9c65d8ad9150)


We will now restart the service with the commands ‘systemctl restart sshd’ then ‘systemctl status sshd’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e4d99271-028a-4b36-963e-8f18f2f872fa)


—---------------

I’m also going to add a new user with the command ‘useradd ainsley’ and give the new user a password ‘passwd ainsley’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d0492f8b-d234-4b87-9b86-c59b99840e3a)


We will then use the command ‘reboot’
—--------------

Now, we need to connect blog01 to ad02’s DNS service through Forward Lookup Zones, and make sure it shows up in Reverse Lookup Zones


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/04da3408-c520-4ce5-9a99-b93639d3b793)


—-------------------

After adding blog01 to our DNS, we will ssh into blog01, but first we need to add our user to root


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ca443cf7-71c2-4c20-8ddb-ee9258b7eeaf)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/850674f8-94d0-40d0-84bd-a80265721b9b)


—------------------------------
**HTTP/Running Apache**

We will now go back into blog01 and by using ‘yum’ we will install the httpd package


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7526fd51-e253-4435-8f3e-6cb016ddc52c)


When prompted, type ‘yes’ to complete the installation


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/73df4794-795c-4cf4-80d4-b60ae004ed76)



—----------------------------
We want to use the following commands to add ports 80/tcp &443/tpc


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/fa6c2be7-fa29-4666-a68d-b5a306f47242)


And we are going to use the command ‘reboot’ to make everything stick and show up when we use the command ‘firewall-cmd –list-all’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5385a863-9be5-47fa-a7a9-ac18e42c66a0)


Success!

—----------------

Now we need to enable, start, and check the status of httpd to make sure everything is up and going as it should for our next part


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c6395ff2-f956-4232-bb7d-c8ec74218930)


—------------------

For a change of scenery, we will open wks01 and brows for blog01


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9260f784-31a2-49da-b7e6-3b9aa211213f)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/69409c57-503c-4187-ad02-643a6d6747f9)


https://www.redhat.com/sysadmin/install-apache-web-server

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/76317572-5715-4a9a-85f9-3509d6f9d82b)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/83bb692b-7449-4b53-bb1c-f443990fd9ef)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/000495e1-db60-4dfa-8ea1-40f63a0b61c9)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/476f9ac7-887e-4b7c-a702-0f1c17791d84)


To get into how we will make our page, use the command ‘vim /var/www/html/index.html’
And edit and type to get this


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/76cef036-4bf6-41ea-80d6-1a27fb5e62e7)


And setting this up you can save it with ‘:wq’, leading to your site to look like this


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e4fcf46f-efc1-4fd0-8aa8-4cd80a65dc65)


—-----------------
We will now be installing php via yum


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/2925f922-b747-44e1-b782-8521c8b8c02c)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6355ee42-6d11-4a9d-bf08-6737bd80d9d2)

Success! 

—---------------

**PHP**


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c867a084-948b-426d-950c-3a93f2fd759a)

On to making our php site, on our blog01 box, use the command ‘vim /var/[www.html/](http://www.html/)
index.php’ and put in the following

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/afdf4e49-03b1-4ebd-a9bd-f3750f44ab42)


And save with ‘:wq’

Restart  the service on powershell 


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a2213c92-bfa9-4b52-ba39-78fba00ae72f)

And make sure everything is running


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/854daccb-360f-44ca-b150-2d707ac77467)


—--------------------------------------
**Troubleshoot issue I had**

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e89159f8-86b9-409d-b397-414dfc531b3f)


So my screens on wks01 and ad01 kept freezing and not letting me do anything for stretches of time around 20-30 seconds, which was annoying, but no real research said anything seemingly helpful, so I asked Molly, and they said “I know this may sound stupid but have you tried turning it off and turning it back on again” to which I exclaimed that if that worked I would riot in the streets. Turns out I now have to riot in the streets because it worked. So if you get that issue and Powershell pops up with this when you look into it, just restart the whole thing.










