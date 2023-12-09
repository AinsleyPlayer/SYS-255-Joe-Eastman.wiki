**Linux Domain Join**

“We are currently administering systems using multiple credential stores.  Each Linux system has their own Local credentials (/etc/passwd and /etc/shadow), while Windows has both Local accounts and centralized AD domain accounts.  We are going to leverage Windows ADDS to consolidate our future Linux accounts.”


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6e40894e-d47b-4fca-86cd-9ecfd03c99b4)


We will be using the command ‘sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/6e4e9036-2d7f-4881-8bfe-60a119ecced6)


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/dae648c4-a645-4669-816b-5ac9a5e3c605)

—-------------------------

**Join the Domain**


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/297a7cb6-144b-4180-9ff9-5a2386a9bf0a)


We will use the command ‘realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local’ then use your password, and then use the command ‘realm list’ to make sure you’re connected.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/59c1000d-ca04-41fb-846e-2c684b38b0ee)


—-------------------------

For our next deliverable, log into an AD domain named user and use the commands ‘id’, ‘whoami’, and  ‘pwd’


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/48f95321-ccd2-476a-8c26-339c1ee4cbad)

—-------------------------

The realm join operation should add web01 to Active Directory Users and Computers on the Domain Controller.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/10d3be19-3fd1-4c9e-99fe-fd02329d2701)


