In this lab we will create an organizational unit in our domain, create a group policy that enforces various options, and apply settings to said groups and computers in the newly created organizational unit (OU).

**OU Structure Creation**

First things first, open up Server Manager from your ad01 vm, and go to Server Manager.

Go to the AD Users and Computers 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/dcee310d-0e7d-42bb-9196-bbf21266a6c6)

Our goal right now is to create an organizational unit we will name “SYS255”, and within this we will be adding child OU’s for Accounts, Computers, and Groups. We will also be adding our own ADDS to help distinguish the objects we add from the default ones included,

Right click on yourname.local, go to new, then go to OU

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/659d5195-ce9a-4c06-af47-2ff72f787c48)

Name it as SYS255

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cd8d2786-b272-459f-84a0-cf804fc2172e)

Now that this is created, right click on it and add into that folder three more OUs named Groups, Accounts, and Computers 

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/5878ee5a-6fad-409a-88de-741c0dfb8343)

---------------------------
**Create Users and Groups**

We will now be adding users Alice, Bob, and Charlie to the SYS255/Accounts OU.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/cd88fd91-e8f9-4b72-bf93-497e5f2012ac)

Click off the box that says ‘User must change password’ for this lab and click on the box that says ‘Password never expires’

For ease, I made their passwords what I usually use for school things, they all have the same password because I couldn’t care less in this instance, and it will all be demolished soon.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/82c8ff71-ac9a-4623-a0d9-53a97ff690da)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9c58da35-8e1c-44db-a3dc-3d0f621a502d)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/38595002-e2ef-408a-b923-0634f3aeff2e)

Now that we have made the three new users we are going to drag our WJS01 from our yourname.local\Computers folder into our SYS255\Computers OU, doing this lets us treat SYS255 OU Computers differently than others.

Click and drag from Computers in yourname.local into the folder shown as below.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/be31af88-61ef-4fd9-821f-a2e2e9f00925)


Within the Groups folder in SYS255 we will add a Global Security group named custom-desktop and put the users Alice and Bob (excluding charlie on purpose) as the members.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/626253cd-fa0e-439e-8b77-2de5dafc21d7)

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a1a221c8-66f5-473a-93b1-0fea6e37ddff)

Right click on ’bob’ and go to ‘add to groups’, then enter in ‘custom-desktop’ to the ‘Enter the object names to select’ field.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/29b8c212-b068-48f5-a59f-a38f25496386)

And now do the same with Alice.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/694a0b81-1f94-4453-982b-12f9cb21cfad)

---------------------
**Group Policy - User**

Next, we are going to create a group policy that defines some User level setting for our newly made users

Click on the ‘Tools’ bar and click into the ‘Group Policy Management’ tab.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ce174ffc-01a2-47c4-b77f-fd9077f5f93a)

Keep clicking the down arrow until you see your SYS255 folder pop up

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a751ddb0-a72c-41ab-926d-01878f294446)

There is already a ‘Default Domain Policy’, this is what controls the default password expirations and complexity of password requirements. (In real life on your computers and devices, you should be increasing security credentials to make things more secure)

--------------------------
**Creating a User Policy**

Click on the SYS255 OU folder and click to create a new group policy object or GPO

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/7018f5c9-2780-4cd1-96a6-ef4209e8fac7)

And name the new GPO to ‘sys255-desktop’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a3804055-f631-43ed-9599-fc24d44315b5)

Once it has been created, click into the policy. This policy should only apply to the users in the security group of ‘custom-desktop’, which had been set using the security filters section of the group policy. By default, all authenticated users have access to apply and read the group policy, now we will restrict that through these next steps.

Step 1 - add the custom-desktop group created earlier to the Security Filter
Simply click ‘Add’ and type in the name ‘custom-desktop’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/9be8e68b-d8d8-4310-b8c5-88291e95afc7)

Step 2 - Remove the authenticated users from the security filter

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/bb82e151-930d-463c-ae26-8c0417c7ba10)

Click ‘ok’ to both pop-ups.

Step 3 - Add ‘Domain Computers’ to the security filtering

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0a8351a2-571a-4592-8ec5-b4c6d80cba68)

Step 4 - Click on the ‘Delegation’ tab button

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/2bfe4d31-e2e1-489b-822f-a110ce00d03e)

From there, click on ‘Advanced’ in the bottom right hand corner

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a15778db-c9e0-4e22-ba78-0f4297978db2)

In the ‘Domain Computers’ section, uncheck ‘Apply Group Policy’ and check ‘Deny’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/025961d4-39ef-427d-bcb0-83024a2c0a1c)

And click ‘Apply’, then click ok on the popup.

Once we define who the policy applies to, we are ready to author what the group policy itself does.

-----------------------
**Nuking the Recycle Bin**

Viva la resistance! The users are revolting against the recycle bin, so let's get rid of it.

On Group Policy Manager, right click on ‘sys255-desktop’ and click ‘edit’.

Keep clicking the down trees until you see ‘Desktop’ and click on it.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/ca1d69eb-00f8-4c83-8fd5-8d8437eab674)

From here on the right column there is a setting named ‘Remove Recycle Bin icon from desktop’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a8bd17ec-2ea6-46c7-b7cd-a0d8a84d138e)

Right click on this bar, we are going to enable this setting. You will be enabling/allowing the removal of said feature.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c44bc662-38a9-4342-ac3a-377e46f5f399)

After clicking ‘Enable’, you can click ‘Apply’ and simply close the editor.

------------------
**Alice**

To make sure that the Bin has been removed we are going to log into Alice’s account on our workstations, and make sure it is gone.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/bb92ad4c-0145-4469-af67-f927908839c9)

When logged in as alice@ainsley.local, the recycling bin is gone.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a0fe79dc-dd97-47c6-91bc-e99073fb027c)

The command ‘gpresult /r’ shows the group policies that are applied to the account and user.
-------------------------------
**Creating a Computer Policy**

Computer policies are applied BEFORE someone logs in and affect the whole system and therefore any logged in users (Which is unlike user policies which are associated with the specific logged on user).

----------------------------
**Disable Last Login**

Fun Fact! The default display that shows the previously logged on users is generally considered a security vulnerability especially in shared systems, our next task will be turning off said policy that allows the showing of previously logged in users.

We will first create a new GPO within the SYS255\Computers OU and call it ‘DisableLastLogin’, the way that you name things should have a purpose, as it can tell you the reason for its existence later down the line. Naming things at random will confuse everyone.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/147dedcf-6455-4608-8b24-51bb5f3f8581)

In this ‘Security Filtering’ section we are going to remove ‘Authenticated Users’ and add ‘Domain Computers’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/1ce965ba-a7ef-4b6c-a9b6-79e82cab27d8)

We will now edit the policy so that the ‘Do not display last user name’ setting is enabled.

Right click on the ‘DisableLastLogin’ bar as highlighted in the previous screenshot and click ‘Edit’.

While inside the GPM Editor, go down to ‘Security Options’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/c5cd058a-b6ca-4262-aedd-14d346064428)

Click on ‘Security Options’

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a6143a36-d2d9-43f5-b181-68a91ca474fd)


Find and click on ‘Interactive logon: Don’t display last signed-in’, we will be editing this.

Check the box saying ‘Define this policy setting:’ and click ‘Enabled’.


![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/0f518645-22b4-4723-a28e-72ad70fb4537)

Click ‘Apply’

----------------------
**Check**

Now we will check from our -adm account to see if what we have put in place will actually exists the right way.

From workstation -adm run PowerShell as an administrator.

We will use the commands ‘gpupdate /force’ which forces an group policy update, and the command ‘gpresult /scope computer /r’ which shows the remote computer’s settings.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/a662f657-2133-487f-9964-5fb9982e1eda)

------------------------------------
**Check pt2(electric boogaloo)**

Now we will once again log out of workstation, and make sure the changes are reflected on the login screen, if everything goes smoothly then you should no longer be able to see who was logged in last.

![image](https://github.com/AinsleyPlayer/SYS-255-Joe-Eastman/assets/90421152/289a348f-c8b5-4d9b-8c38-b5e5506a0807)

Success!!!!!
