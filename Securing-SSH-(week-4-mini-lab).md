
In this mini lab we will be securing SSH from root user access, letting an unknown root user to have access to everything you do is not a good idea. It is a no good very bad idea, and we will not stand for it. Viva La Resistance!!!

We will be opening PuTTY again and getting to our SSH configuration by using the following command ‘vi /etc/ssh/sshd_config’ this will get us access to edit our information.

Scroll down to the ‘Authentication’ section, and press the button ‘i’ to be able to insert/edit information. Change the #PermitRootLogin from ‘yes’ to ‘no’. To save this, hit the ‘esc’ button on your keyboard, and type in the following command to save and quit ‘:wq’ and hit enter.

<img width="173" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/52c8854e-791d-4aa7-a009-e357a0b6bbf8">


Now we want to restart our SSH to make these changes by using the following command ‘systemctl restart sshd’.

Now we can open powershell on the workstation, and type in the following command to check to make sure everything is as it should be ‘ssh root@dhcp01-yourname’, then put in your password, this should show up as the following:

<img width="409" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1b037be6-e1ad-4762-a038-c572ab7bf3aa">


Now go back into your PuTTY machine and type in the following command ‘cat /var/log/secure | grep “not met”’. This command should tell you that what you tried to just do on PowerShell was not able to be done, aka, you’ve done this correctly.

<img width="465" alt="image" src="https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/b9361f01-3121-45c6-a445-8aa62e9d2b93">


