![image00](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/Querier-Title.png)

## Recon

As with most machines we start off with a nmap of the machine to get an idea of what ports and services are running. 

`nmap -sV -sC -p- -T4 -oA /home/enigma/htb/ACTIVE/querier/scans/nmap/querier 10.10.10.125  `

The things that instantly look interesting to me are that SMB is available on TCP/445 and an MSSQL database is listening publicly.

`445/tcp   open  microsoft-ds?`<br/>
`1433/tcp  open  ms-sql-s      Microsoft SQL Server  14.00.1000.00`<br/>
`| ms-sql-ntlm-info:`<br/>
`|   Target_Name: HTB`<br/>
`|   NetBIOS_Domain_Name: HTB`<br/>
`|   NetBIOS_Computer_Name: QUERIER`<br/>
`|   DNS_Domain_Name: HTB.LOCAL`<br/>
`|   DNS_Computer_Name: QUERIER.HTB.LOCAL`<br/>
`|   DNS_Tree_Name: HTB.LOCAL`<br/>
`|_  Product_Version: 10.0.17763`<br/>
`| ssl-cert: Subject: commonName=SSL_Self_Signed_Fallback`<br/>
`| Not valid before: 2019-02-18T06:52:04`<br/>
`|_Not valid after:  2049-02-18T06:52:04`<br/>
`|_ssl-date: 2019-02-18T06:57:44+00:00; 0s from scanner time.`<br/>

Since I don't have any kind of credentials to login to the database, my first thought is to check if this machine has any open SMB shares that allow anyone to view. I'll use smbclient to check this out since I was having issues with smbmap.

![image01](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/01_smb_list_and_reporting.png)

*Note: You can enter any password when it asks, these shares are open so it doesn't do any validation.

## Open shares and saved credentials

ADMIN$, C$, and IPC$ don't seem to be accessible, but looking through the Reports share we find it has an excel document we can access! Taking a look inside doesn't seem to have anything interesting, but since the extension is .xslm I check if there are any macros defined.

![image02](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/02_excel_macro.png)

Aha! There is code commented out that was trying to setup a database connection... looks like this could be useful in accessing that MSSQL database we saw in our nmap scan.

The Impacket python library (found here: https://github.com/SecureAuthCorp/impacket) just so happens to have a handy python script for remotely connecting to an MSSQL database from linux, so let's enter the information we obtained from the excel macro.

![image03](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/03_mssql_login_reporting.png)

*Note you have to escape the "$" character in the password as it is a special character in the bash terminal.

Doing some research on potentially risky commands in MSSQL reveals one called "xp_cmdshell" which is a stored procedure that allows you to execute commands via Windows cmd. Sadly it seems we don't have the proper permissions to run this command, and attempts to turn on the command are met with permission issues. 

Refer to: http://pentestmonkey.net/cheat-sheet/sql-injection/mssql-sql-injection-cheat-sheet

![image04](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/04_try_xpcmdshell.png)

## Kicking Hashes and Taking Names

Hmmm... so if we can't use our database access to get a direct path to command execution, we may have to start exploring what other options we can leverage. Since the database admin seemed to pay close attention to things that execute on the local system, how about we have querier reach out to our machine?

For this we're going to use the tool Responder to setup a false SMB listening service on our attacker machine, then using the xp_dirtree command we can have MSSQL attempt to reach out to our machine for a directory listing, but it will pass over its hash in an attempt to authenticate to our machine.

`enigma@kali:$ sudo responder -I tun0`

![image05](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/05_send_request.png)
![image06](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/06_responder.png)

Now with the hash in hand for the mssql-svc account we can run it through hashcat to crack the hash to obtain the password.

![image07](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/07_crack_hash.PNG)

Using this password we can login to MSSQL with a higher-privileged account via mssqlclient.py, this user has the access we needed in order to run the configurations for xp_cmdshell we attempted before.

![image08](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/08_enable_cmdshell.png)

From here we can use this command execution to get us a little more stable of a shell with netcat.

First we'll start up a lightweight webserver with python to download our nc64.exe file from.

![image09](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/09_python_grab.png)

We'll have xp_cmdshell execute wget to obtain the file and save it to the local drive.

![image10](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/10_wget_n64.png)

Just have to listen on our side and we now have a user level shell on the system.

![image11](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/11_nc_shell.png)

## Behind Enemy Lines

After performing some information gathering, I was having trouble finding another point to leverage for privilege escalation so I decided to try using the PowerSploit modules for the first time what information it can provide. Looking at the default powershell PSModulePath environment variable we see that we can load the modules into folders under mssql-svc's Documents folder! 

![image12](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/12_powershell_path.png)

All we have to do is create the folders and transfer the files over using the same python http server and wget method.

![image13](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/13_mkdir.png)

Once transferred we import the privesc module and run "Invoke-AllChecks" command.

![image16](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/16_import_run_privesc.png)

And Lo and behold....

![image17](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/17_group_policy.png)

With the group policy preference file revealing the password (due to a little work on the backend of Powersploit) we now have the Administrator password and can own the box!

![image18](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/18_admin_shell.png)


# Other Approaches

## Decrypting Group Policy Preference file by hand

This is the second or third time I've had a challenge with a leftover group policy preference file, going to have to add that to my enumeration process for Windows machines. If we hadn't gone the Powersploit route and instead had thought to check for the group policy preferences file by hand we would've found the file in this state:

![image19](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/19_manual.png)

We can take the cpassword field and use the "gpp-decrypt" tool to decrypt and get the plaintext password.

## Write Permission to a LocalSystem service

One of the things PowerSploit reported on was the Update Orchestrator service that runs with LocalSystem privileges but as our current user (mssql-svc) having write privileges. This route to Administrator looked really interesting and I'm glad the machine had multiple paths to owning the machine.

![image22](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/22_other_methods.png)

Using the "sc" command we can alter the BINARY_PATH_NAME attribute of the service so it'll execute a command that we want with LocalSystem privileges on start, we will have it start a netcat shell to our attacker machine.

![image23](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/23_UsoSvc.png)

Then we start a netcat listener on our side and.... 

![image24](https://github.com/DavidBrosnan/Walkthroughs/blob/master/images/HTB-Querier/24_root_UsoSvc.png)

Bam! root shell.