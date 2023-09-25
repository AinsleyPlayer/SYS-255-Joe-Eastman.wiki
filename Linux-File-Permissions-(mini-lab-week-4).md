We will be familiarizing ourselves with the Linux Command line more

-how to add users
-how to add groups
-how to assign users to groups
-permissions based on group

—----------------


** Creating Users/Passwords**

First, we will open PuTTY in wks01.
To add users, we need to be in root so put in the command ‘sudo -i’, then to actually add a user put in ‘useradd bob’(to add the user “bob” etc).
 
For this lab we will be creating three users, Alice, Bob, and Fred.

We will also be giving the users a password using the command ‘passwd bob’(use the username instead of bob for each user to give them a password”, for ease at the moment, I am just making their passwords their name. These will get flagged as “bad passwords”, which is an accurate statement, but ignore it for now, it doesn’t matter.

To clear the screen you can use the command ‘clear’, you don’t have to, but just to be able to see better it may help.

—--------

**Creating/adding to groups and making directories**

We will now add groups to add our users to with the command ‘groupadd’ for this instance we will do ‘groupadd marketing’ 

We will now use the command ‘usermod -aG marketing bob’ and ‘usermod -aG marketing fred’ (-aG means append group), now Bob and Fred are members of the group “marketing”

Then do ‘groupadd management’ and add Alice to that group using ‘usermod -aG management alice’.

Now onto adding a directory to apply those group level permissions by using the command ‘mkdir /marketing’ and ‘mkdir /management’  and we will use the command ‘ls -l /’ to lookup the root of the file system, then the new directory should show up.

—----------------

**Ownership and Access**
We are going to change ownership of directory so Bob and Fred can access the marketing directory, and so Alice can’t access it. 

We will use the command ‘chgrp marketing /marketing’ and ‘chgrp management /management’ which changes the group so the owner is still root, but the group is changed to marketing, so now users in the marketing group can read and execute things.

—------------

**Access pt 2**
We will now change things so users of a group may write things by using the command ‘chmod g+w /marketing/’ so that members of the marketing group can also write.  

We don’t want anyone other than management to be able to see what management can see, nor do we want anyone not in marketing to see marketing’s things, so we are going to use the commands ‘chmod o-rxw /management/’ and ‘chmod o-rxw /marketing/’.
