So, DHCP is down and we need FS01 to be our new DHCP.
We will start by changing our IPv4 address on WKS01

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8ee4fdba-584c-4a61-83a4-a9b79250b208)


With the IP set up we can head over to AD

—-----

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/8c3f5d04-9523-4baf-a7d4-339f26c35d9e)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c2a6b9bc-5317-44a8-9fce-20a0b235f847)

Next, we need to make a new scope, the scope will be a range of valid IP addresses that DHCP can use on the network

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cea1ad0c-e3ff-475e-bcd1-dae86653e741)


We are going to name it and keep the description fairly simple, and straight to the point 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9cef9a52-8c15-4c75-9524-4a9c820664fa)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c4173967-3e8c-4527-b85c-6230db245a5f)

Next, we set up the lease duration,or how long a client can use the IP address from this scope

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/22f91093-ede2-41b0-bbaa-94ea407a6bee)

We will configure DHCP now


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b23d41e2-b59f-416f-9d83-8865fa062099)

We are setting our default gateway to our firewall

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/dfc2481a-cb19-4a84-9f35-17f9da296c88)

Then setting up our DNS 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/609c7db9-b5fc-45a2-8a6c-9822d413e367)

Just keep hitting next and apply the scope now.
—---------

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5978ad0b-5a86-4f36-bcc2-7ee823452f5d)

Your DHCP should now look something like this
—----------

We will now check back in on our workstation to see if it works

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/93b8b14e-721b-4ac3-bd6e-53f1a395ea40)

In PowerShell, we are going to run the commands ‘ipconfig /release’ 
Then the command ‘ipconfig /renew’
And finally, to make sure it is now how we want it, run ‘ipconfig /all’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/91e3b462-639d-4c89-8af6-7df1fd5dc64c)

And it works!

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/666e1c9e-8221-4f83-8625-7675e6865878)


https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/install-configure-dhcp-server-workgroup
https://www.techtarget.com/searchnetworking/tip/A-guide-to-Windows-DHCP-server-configuration








