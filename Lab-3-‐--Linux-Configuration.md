For this lab we will be setting up our Linux dhcp01 Virtual Machine on vSphere and configuring the network so that it uses the internal LAN segment.

Before powering on the machine, start off by switching the Network Adapter in hardware from WAN to LAN

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/d938c01a-63a3-4655-a996-94c852859889)

And then delete the old snapshot, and set this as the new one. Now power on the machine.

—-------------

After booting into the machine, it will look vastly different than our other environments, and that is okay. Start off by using the default credentials to log in. 

Now we will check to see if we already have an IP address assigned by typing in the following command ‘ifconfig’ , then hit enter.

You should see that there is in fact no IP address already set, so we need to set it.

Put in the command ‘nmtui’, and hit enter, your screen should look blue with a gray box, we interact with this screen using Tab and/or the arrow keys to go from one thing to another, and Enter to interact. 

Click Enter at the “Edit the connection” first bar, then click enter again on the “ens192” bar in the Ethernet column. 

Now we will configure things. Click the tab button until you get to “IPv4 Configuration” tab, and configure it from Automatic to Manual, then move to and click on the “Show” tab, from there configure the following
-	Address - 10.0.5.3/24 (we need to add the /24 because if we don’t it auto configures to 32, and doesn’t work, we also do /24 because there is no Netmask, so this does it for us.
-	Gateway - 10.0.5.2 (upstream firewall)
-	DNS - 10.0.5.5 (configured in past lab)
-	Search Domain - ainsley.local

Make sure that “Automatically Connect” has an X in the box

Keep hitting Tab until you get to "<OK>"

—-------------------

After setting that up we will hit Tab until we get to the <Back> button, and hit Enter.

We will now see the same gray box from earlier, we want to hit the arrow keys until we get to the “Set system hostname” bar, and click Enter.

Set system hostname to ‘dhcp01-ainsley’

And hit Quit, then type and enter ‘clear’ into the black bar you’re now at on the bottom of the blue screen.

—--------------------

Now we’re back to root, type in the command ‘ifconfig’ to see if the IP is configured correctly. We can also type in the command ‘systemctl restart’ then ‘ifconfig’ again, then put in ‘exit’.

Now seeing it has been changed, log back in with the default credentials.

From there we can add a user by typing in ‘useradd ainsley’ then to add a password type in ‘passwd ainsley’, and enter in and confirm a password.

We will now give our new user admin privileges by putting in the command ‘usermod -aG wheel ainsley’, then ‘exit’ after doing that. Now log back in by typing in ‘sudo -i’ and putting in password.

—----------

To make sure we are doing good, ping the following while logged in as user and not root

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/4cee6e92-6832-45a5-91cc-a600e9e20260)

—--------

Following last week’s tech journal instructions, add dhcp01-ainsley to A and PTR records, then ping the following from wks01-ainsley ‘ping -n 1 dhcp01-ainsley’, if the ping is successful, then everything is sound!

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7ccb74a3-377c-4e49-b1d9-7eb73c7d266e)

—----------

We will now add our Linux user to a ssh session from wks01 by using the following command ‘ssh ainsley@dhcp01-ainsley’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/e59100d8-b5a9-4f5b-b583-be70180c4899)

When prompted to continue, type in ‘yes’.
—---------------
Getting around sudo


Using the ‘pwd’ command you see the present working directory:

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8eb28e7a-b38f-42f1-aaa3-3ac4383b591d)

Using the ‘cd /home’ command then the ‘ls’ command you can get to the home directory and list its contents

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/aa6a426b-63ee-4231-9df8-4b500a4307d6)

Going up to the parent directory using ‘cd ..’ then ‘ls’, it is relative to where you currently are in the directory structure.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b375fb8d-fc15-48af-be49-f3f23741befd)

The command ‘ls -l’ shows a long listing of files and directories.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/61bdeaf4-2de5-45d3-bdcb-c32dd91107f4)

The ‘man hier’ command is used to see the manual page that indicates what each directory in the file hierarchy is used for, and you can read the description of the first level directories.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6670f0b6-f2b6-40f0-b938-082fb2fb09b9)


You can use the shortcut “tilde” to go to the home directory ‘cd ~’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/558b54c1-6ac2-4c28-9279-32b2b1225623)

We will now create and navigate to a directory called sys255 in our home directories.
The command ‘mkdir’ means make directory, and ‘cd’ means call directory, so we are creating a directory then calling it.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/3e86638c-217e-4a09-885c-8d464d4cd47e)

We will now try to install the “tree” package as the named non root user, and it should fail because the named account doesn’t have permissions to install software.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a3a91d44-a282-4569-a229-225f3ae0c4dc)

Now, we’ll elevate privileges by using the sudo command(this will only be able to work if you have set your named user to be an admin), this command will execute one command and then drop you back down to having normal permissions. ‘Sudo yum install tree’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/36b5f23d-f599-4b15-94a7-e88c3ecdbbff)

Using the ‘groups’ command, we will see what groups the user has been assigned to(the wheel group is equivalent to the admin group in Windows)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6d02059e-c3ab-479f-af09-52b8de058756)

To become root for an extended period of time, use the ‘sudo -i’ command, this can be used if you have many things to do in a more privileged state, use the command ‘exit’ when you are done. Use the ‘whoami’ command to see who you’re logged into.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cd17ab30-99ee-4ef4-8c78-0e60d4481fde)

—-----------------

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/978e1c9b-e14a-4553-835a-497a19624faf)

To find hidden files, go to your home directory and use the command ‘ls ~’, then the ‘ls -la ~’ command(this finds the hidden files of those that start with a period).

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/97911d1a-c66a-411f-b7e0-6d9d2ed9aa28)


Using the command ‘ls .bash_history’ then ‘cat .bash_history’ command we can view the bash history.(if the command doesn’t work, log out of ssh and log back in by using the commands ‘logout’ then ‘ssh ainsley@dhcp01-ainsley’.

To clear bash history you can use the command ‘history -d <line number>’ or ‘history -c’ to clear it all.
—------------


Here’s 3 fun Linux commands I’ve never heard of!

‘abrt-action-trim-files’ - this command goes and deletes old problem directories and/or files in specific directories until they are smaller than a specified size.

‘ac’ - this command prints the statistics about the user’s connection time.

‘access’ - this command lets you know if a file can or cannot be accessed.


