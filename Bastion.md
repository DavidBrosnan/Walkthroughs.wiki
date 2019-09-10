![image0](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/0_bastion.png)


## Recon

 First things first, lets run an nmap scan and see what we can start poking and prodding at on this box!

What immediately looks most interesting to me is an SSH server running on a Windows box (don't see those everyday!), and an SMB share. Let's take a closer look.

 ![image00](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/00_nmap_scan.png)

Running smbmap we attempt to login to the available SMB shares via anonymous login to see where permissions are a bit lax.

We find a share called "Backups" where we have read and write permissions... interesting.

![image01](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/01_smb_listing.png)

## Free Backups!

Connecting via a client with an anonymous login, two things that stick out as interesting are a small note.txt file and the WindowsImageBackup directory.

![image02](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/02_smb_backup.png)

The note.txt file has a friendly note concerning the sysadmins of the system. Looks like theres a backup file somewhere in here that we'll be able to use.

![image03](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/03_note_hint.png)

Investigating further into the WindowsImageBackup directory we find a pair of vhd (virtual hard-disk) files, based on the size of the files and our handy note we probably shouldn't attempt to copy these files over to our local drive.

![image04](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/04_vhd_files.png)

Doing a bit of research to see how we can do this remotely, I found the following article: https://medium.com/@klockw3rk/mounting-vhd-file-on-kali-linux-through-remote-share-f2f9542c1f25

![image05](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/05_mount_smb.png)

Now we can mount the smb share using the guestmount command (also isntalling the dependencies described in the article).

<code>guestmount --add ~/htb/ACTIVE/bastion/mount/WindowsImageBackup/L4mpje-PC/'Backup 2019-02-22 124351'/9b9cfbc4-369e-11e9-a17c-806e6f6e6963.vhd --inspector --ro ~/htb/ACTIVE/bastion/vhd_mount/ -v</code>

and we end up with the directory structure of what looks to be the backed up machine's C: drive!

![image06](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/06_vhd_mount.png)

## Needle in the SAM stack

Looking through the users directories I don't find anything interesting that sticks out. So I decide to see if I have access to the SAM database files where Windows stores users passwords. We can use the pwdump utility to pull the hashes out of the files, where we find the password hash of the L4mpje user.

![image07](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/07_pwdump_hashes.png)

Running that hash through hashcat we obtain the users plaintext password, and we use that password to now login via SSH and obtain the user hash!

![image08](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/08_password.png)
![image09](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/09_user_hash.png)


## Static Encryption != Security

I'll admit that I spent a little too much time looking at false leads on this machine, most things I tried resulted in "access denied" messages, but eventually something that stuck out like a sore thumb to me was this mRemoteNG application that was installed.

![image10](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/10_mremote_ng.png)

Researching the product for potential vulnerabilites resulted in this gem: http://hackersvanguard.com/mremoteng-insecure-password-storage/

It looks like this program thats meant to be used as a remote connection manager, retains credentials encrypted with a static string!

First thing is to retrieve the confCons.xml file mentioned in the writeup

<code>scp l4mpje@10.10.10.134:"C:\Users\L4mpje\AppData\Roaming\mRemoteNG\confCons.xml" .</code>

We can see the password string contained in the file which we'll need for the decryption.

![image11](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/11_conf_cons.png)

I found a useful decryption tool on github that can pull the plaintext password for us (since I had trouble getting the ruby script mentioned in the article to work): https://github.com/kmahyyg/mremoteng-decrypt/blob/master/mremoteng_decrypt.py

![image12](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/12_decrypt_password.png)

Finally using the decrypted password we can login via SSH to the administrator account on the machine and obtain the root hash!

![image13](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Bastion/13_admin_hash.png)