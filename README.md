# BUILDING AND CUSTOMISING THE CYBERSECURITY LAB

Custom personal cybersecurity lab built on a Parrot OS, tailored to a specific security focus. Includes applied security hardening, configuration verification, and full documentation with evidence of the setup.

# INSTALLATION AND SETUP of VM with PARROT OS:
1) Download the VMware/ VirtualBox from its original website.
2) Download the ISO file of the virtual OS required like Kali Linux, Parrot based on the computer configurations (https://parrotsec.org/download/)
  <img width="1920" height="1080" alt="Screenshot (64)" src="https://github.com/user-attachments/assets/2cb88054-c37b-4ab7-81bf-622bb602720e" />

3) Open the VMware and create a new virtual machine.
<img width="1920" height="1080" alt="Screenshot (65)" src="https://github.com/user-attachments/assets/3180b84d-541d-419c-ac93-44692b8fcce6" />

4) Select the Parrot ISO file and select name for the virtual machine.
5) Now, select the location for the configuration files to get saved.
<img width="1920" height="1080" alt="Screenshot (66)" src="https://github.com/user-attachments/assets/5709f575-6bb9-48a3-ae70-4a12b9b4f943" />
<img width="1920" height="1080" alt="Screenshot (67)" src="https://github.com/user-attachments/assets/1aaaa481-46d1-43d7-a8d7-1919cdf4001b" />

6) Customize the virtual machine hardware settings as suitable for the host machine.
<img width="1920" height="1080" alt="Screenshot (68)" src="https://github.com/user-attachments/assets/97faac85-e5b8-426a-b4cd-b9f79ecc220a" />
<img width="1920" height="1080" alt="Screenshot (69)" src="https://github.com/user-attachments/assets/dc94db08-4b1b-470e-9d8d-a279ee4fba8b" />

7) Power ON the Virtual Machine and Do necessary Installation of the Parrot OS in the Virtual Machine.
8) Do, necessary update for the OS and install the cybersecurity and pentest tools for the Virtual Machine like:- for **password cracking**: Nikto, hydra; **Network analysis**: Wireshark; **Sploitable tool**: Metasploit; **Port scanning tools**: nmap; etc.
<img width="1920" height="1080" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/eb3f0a59-e361-4337-932b-c2333baffd9a" />
<img width="1920" height="1080" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/0e81771f-1e50-400f-a6ff-9af9b5b39019" />

# SERVICES IN PARROT OS
1) Parrot OS has many services in running, failed, exited, active and in inactive conditions.
2) To list all the services available in the VM use command: **systemctl list-units --type=services**
<img width="1920" height="1080" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/da45d8b4-ad98-4d3f-898b-7c3ed162970f" />

3) To enable the new services that are present but not in running.
4) Let's start the **SSH** service in the system. To check the status use: **systemctl status ssh**
<img width="1920" height="1080" alt="Screenshot (77)" src="https://github.com/user-attachments/assets/db422fd5-73ef-414c-a265-bd988fcd61e3" />

5) Start the service using: **sudo systemctl enable --now ssh** and check its staus.
<img width="1920" height="1080" alt="Screenshot (78)" src="https://github.com/user-attachments/assets/10b1c16a-9ad1-4189-b595-af2381691a24" />

6) To disable it use: **sudo systemctl disable --now ssh**
<img width="1250" height="181" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/378d1110-4903-4aae-87a2-5d759aad256a" />

# REMOTE ACCESS TO THE TARGET MACHINE USING SSH PORT
1) Start with the port scanning of the target IP using nmap to check the which port is open and is available to take entry.
<img width="1920" height="1080" alt="f524bb27-4f8e-4997-9c49-8c82c2e27afb" src="https://github.com/user-attachments/assets/02b46eaf-8362-4b4a-9c7c-21d33cbf6daf" />

2) As a result of port scanning, it showing that ssh port is open.
3) Now, open the Attack machine(windows) and use command: **ssh [TARGET NAME]@[TARGET IP]**
<img width="1920" height="1080" alt="220b49f5-e6b9-4fb4-9d17-002cb7b459cb" src="https://github.com/user-attachments/assets/5a608e46-0deb-4c33-972f-b3db1692d896" />

4) After successful entry change the configurations of ssh port in the system like-
   a) PasswordAuthentication no
   b) PubkeyAuthentication yes
using the command: **nano /etc/ssh/sshd_config**
<img width="1920" height="543" alt="m" src="https://github.com/user-attachments/assets/ac3cde15-cc36-4c72-a937-ebf7ec4fc69e" />
<img width="1920" height="1080" alt="Screenshot (92)" src="https://github.com/user-attachments/assets/546b65ab-b9d2-429d-a045-3ce25ac4c67f" />

6) Now, Restart the ssh service using the remote machine inside the target machine using: **sudo systemctl restart ssh**
<img width="1920" height="1080" alt="9e9cb9eb-887d-4650-bb57-f009af3902d9" src="https://github.com/user-attachments/assets/f96108f1-2d6e-4172-8a95-2f5a504c0124" />

# GAINING ACCESS USING KEYS
1) Generate the key in remote machine using: **ssh-keygen -t rsa -b 4098 -C [KEYNAME]
2) Give the file its name and click on enter.
3) Its optional to give the passphrase and click enter.
4) It generated the both public and private key to the system in folder: /root/.ssh/id_rsa/[KEY FILE NAME]
<img width="1920" height="652" alt="new" src="https://github.com/user-attachments/assets/37869eca-e532-48ef-ba24-90c5512ca5d2" />

5) Use: cat [KEY NAME] to view the public key and private key
<img width="1920" height="1080" alt="2e1a2998-1009-4f70-8fae-b7f46caa6c0c" src="https://github.com/user-attachments/assets/c11254a4-8d5a-4317-9412-4eb389c1346f" />

6) Now, take the public to copy it into the target machine so that it become easy to gain access using keys only.
7) Create the ssh folder in the root folder of the target machine and activate it for read, write and execute access using-
**mkdir -p ~/.ssh**
**chmod 700 ~/.ssh** ; where chmod: change mode and 700: Read, Write, Execute access
9) Now, create and edit the text editor as same as the name of the public key mentioned in above step using:
**nano ~/.ssh/[PUBLIC KEY NAME]**
10) Exit from the editor and Give it raed and write access but remove access from of writing from all the home using-
**chmod 600 ~/.ssh/[PUBLIC KEY NAME]**
**chmod go-w ~** ; where 600: Read and write access; g: group; o: Others (everyone else); - : Remove; w :	Write permission; ~	: Your home directory
It is neccessary because ecause the SSH server refuses to use authorized_keys if other users could read or modify it. Loose permissions are one of the most common reasons key login silently falls back to asking for a password.
11) Now, try to login using- **ssh -i $env:USERPROFILE\.ssh\[PRIVATE KEY NAME] [TARGET NAME]@[TARGET IP]**.
12) Now, you able to get successful entry using keys only without the need for the password again.
<img width="1920" height="1080" alt="Untitled Design" src="https://github.com/user-attachments/assets/dedcd7c0-197d-46b5-9720-0ba9f2eb1e0e" />

# FIREWALL AND ITS IMPLEMENTATION
1) Parrot OS has the default firewall. To install and enable use: **sudo apt install ufw** and **sudo ufw enable**
2) Now, check the status using: **systemctl status ufw**
<img width="1920" height="1080" alt="Screenshot (95)" src="https://github.com/user-attachments/assets/edf45e0d-9d18-4e1e-8e21-8d5af6008cbc" />

3) Now, disable and stop the ufw service in order make changes in it rules.
<img width="1250" height="181" alt="Screenshot (99)" src="https://github.com/user-attachments/assets/d195fae8-e483-4a7c-a4d3-b538cdc3a652" />

4) Now, make changes in firewall like allowing outgoing but denying all incoming packets using:
**sudo ufw default deny incoming**
**sudo ufw default allow outgoing**
<img width="1920" height="959" alt="Untitled Design" src="https://github.com/user-attachments/assets/56a9bda0-cca6-4d57-b730-adb1e95cd64b" />

5) This is for all packets. But to make only one service to get denied we use: **sudo ufw deny [SERVICE NAME]**
EXAMPLE: To refuse the packets from or to the ssh service use: **sudo ufw deny 22/tcp**
6) Now, Enable the ufw service again and check whether the rule is updated or not using: **sudo ufw enable** and **sudo ufw status numbered**
<img width="1920" height="1080" alt="Screenshot (98)" src="https://github.com/user-attachments/assets/6bb724f6-cb09-4cb9-80a5-9a8f50eb77b7" />

7) This shows that the firewall is now activated and rule is to deny the SSH request.
8) Now, use you Remote machine to ping the VM on its open ssh port, if you successful then the result must be show: failed
<img width="1920" height="1080" alt="Untitled Design (1)" src="https://github.com/user-attachments/assets/5d387f1a-a3c0-41e0-94d2-eac3ffd15938" />

9) This shows that now firewall is successfully implemented.

# UNECCESSARY SERVICE FINDING AND ITS KILLING
1) Create or find the unnecessary service for the VM. Lets create a service SLEEP in loop mode for the system. Its work is just performs no real task. It doesn't open a network port, read files, accept connections or change anything. Its only visible actions are:
   a) Writing one log line when it starts.
   b) Waiting in a loop.
   c) Writing one log line when it receives SIGTERM.
Name the service as lab-dummy
2) Now, Restart the services and start the lab_dummy service and check its status.
<img width="1920" height="564" alt="Screenshot (111)" src="https://github.com/user-attachments/assets/8fbe7c02-3fdf-46fd-96cd-40f5f9e8f8b7" />
<img width="1920" height="1080" alt="Screenshot (112)" src="https://github.com/user-attachments/assets/2f66e54b-5987-4da4-8bdc-0dcc88130106" />

3) Now use journalctl -t lab-dummy command to view the PID of the service. Journalctl reads the systemd journal, the central log that systemd collects from almost everything on the system.
<img width="1920" height="726" alt="s" src="https://github.com/user-attachments/assets/227daf7d-0ab8-4446-b776-b89ae4cbf982" />

4) Now, Kill the service using either Kill -15 [SERVICE NAME] to kill the service gracefully or use Kill -9 [SERVICE NAME] to kill service forcefully. When killed gracefully it comes written when we see using jounalctl command while when killed forcefully, nothing show in journalctl instead when check status of service there it show status failed.
<img width="1920" height="351" alt="f" src="https://github.com/user-attachments/assets/523649f8-0633-4f75-8db2-73308172b216" />
<img width="1920" height="1080" alt="Screenshot (114)" src="https://github.com/user-attachments/assets/e0c9cc3b-0c85-4388-a19d-ece27b905771" />
 
# REVIEW ACCOUNTS, GROUPS AND ADMINISTRATIVE PRIVILEGES
1) To lists all user accounts on the system, one per line, from the system's user database, use command: **getent passwd**
<img width="1920" height="1080" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/54fda424-863f-49f4-ae6e-0d0ab6cb707f" />

2) Now, to list all the groups in the system and with which user its access to, use command: **getent group**.
EXAMPLE: For the "group sudo:x:27:owl,labuser" it means Group name(The name of the group) : Password placeholder(Group passwords aren't used, so it's always x) : GID(The group's numeric ID) : Members(Users in the group (comma-separated). Empty means no secondary members).
<img width="1920" height="1080" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/cfe40946-6dbb-4882-ab34-4e6ae4aa74e8" />

3) Now, lets make the new user in the group, lets name it as "labtest1" using command: **sudo useradd -m labtest1** and to check whether the user present in t he database or not use command: **sudo cat /etc/passwd**
<img width="1920" height="1080" alt="Screenshot (118)" src="https://github.com/user-attachments/assets/bc0e8959-3ef4-495e-a195-1014b1ab1a5d" />
<img width="1920" height="364" alt="b" src="https://github.com/user-attachments/assets/80490d09-8d73-434a-bbf7-1e0a5fe49cf6" />

4) Now, add the password to the user using command: **sudo passwd labtest1** and to view password in hashed form use command: **sudo cat /etc/shadow**
<img width="1920" height="1080" alt="Screenshot (119)" src="https://github.com/user-attachments/assets/5cd31df8-b280-41ed-8894-839af90b16c9" />
<img width="1705" height="406" alt="g" src="https://github.com/user-attachments/assets/f15142e6-60be-4a5b-b115-14e0c54fb8f9" />

5) Now, login to the user created using the password just generated using: **su labtest1**
<img width="1718" height="509" alt="Screenshot (120)" src="https://github.com/user-attachments/assets/8da8475e-710c-45c2-be2d-e7144fd2e8ef" />

6) Let's change the group for the user from existing to the "devs" group using command: **sudo usermod -aG devs labtest1** and to check its group use command: **groups labtest1**
<img width="1920" height="1080" alt="Untitled Design (2)" src="https://github.com/user-attachments/assets/967f1eea-56c5-45cf-80bd-214897691260" />

7) With above command the user is now shifted to the devs group.
8) Now, Let's change the login shell for the newly added user using command: **sudo usermod -s /bin/zsh labtest1** and to check it use command: **getent passwd labtest1**.
<img width="1920" height="449" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/748fbc1a-8274-4f0e-9b55-0dfd97cf2f81" />

# CHANGING OWNERSHIP AND REAS-WRITE PRIVILAGES FOR FILE
1) Let's create a file name as "test.txt" and location of file is given to "/srv/test" as if text file is in root than the new user get permission denied to access it.
2) Write something inside it and check the privileges of the file and whom it is given to.
<img width="698" height="241" alt="p" src="https://github.com/user-attachments/assets/0ebfec33-c95e-4e09-bc50-37565547d0a3" />

3) Now, login to new user i.e. labtest1 and check its privileges. It seen that the user only able to read it not able to write it. As in above image it is clearly visible that only root has read-write access rest has only read access.
<img width="698" height="176" alt="Screenshot 2026-12-08 170347" src="https://github.com/user-attachments/assets/8ca13f6c-ba0f-4591-b6cf-0ee5dfddfabe" />

4) Now, lets make the new user i.e. labtest1 owner and give him the privileges to write also.
<img width="707" height="438" alt="Screenshot (126)" src="https://github.com/user-attachments/assets/d071f882-c7cf-4bed-adf5-4c8ea5bbaa4f" />

5) Now, again login to the new user using credentials and check whether it able to write or not.
<img width="709" height="223" alt="Screenshot (127)" src="https://github.com/user-attachments/assets/ad528d9c-ad03-4311-8e41-8fe610cf2f1a" />

6) Now, user also able to right we able to change privileges of new user and give it the read and write privileges like root user.

# DATA RECOVERY OR BACKUP USING SNAPSHOT
1) Data Backup and Initial stage recovery is the crucial step during any malware analysis or the system get affected with any malware.
2) Now, lets take example that my system has active SSH service and also active Firewall service with SSH service packets blocked by user to protect the open SSH port. Take snapshot of this stage.
<img width="1920" height="1080" alt="Screenshot (100)" src="https://github.com/user-attachments/assets/ba98d34b-34d1-4eee-b1f5-31f7fbfd8765" />

3) Now, disable and stop the SSH service and also disable the firewall service also.
<img width="1242" height="603" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/ff609942-207a-4b9d-95e5-9a08f62b8916" />
<img width="1242" height="603" alt="Screenshot (101)" src="https://github.com/user-attachments/assets/a3d38377-8594-4e2f-87c5-925ae63c7106" />

4) Now, to restore the initial stage. Click on the Revert to the snapshot stage option present on the topbar. Clicking on it and confirming yes the whole VM with revert back to its initial stage at which that snapshot was taken.
<img width="1920" height="1080" alt="Screenshot (103)" src="https://github.com/user-attachments/assets/bbd7ec19-1392-46e4-85d0-7f549c82d2ed" />
<img width="1920" height="1080" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/14a5e6a8-f958-4269-b002-ec781267cc0d" />
<img width="1920" height="1080" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/ffa067ae-4bbc-4120-9025-5ef762c98c71" />
<img width="1920" height="1080" alt="Screenshot (106)" src="https://github.com/user-attachments/assets/ceef87c2-1384-487c-8ddf-160c05957103" />

5) Now, Lets verify that our SSH services and Firewall is active or not.
<img width="1920" height="1080" alt="Screenshot (107)" src="https://github.com/user-attachments/assets/f7cd71c6-ac1f-4374-b57d-4a3cb9b9d5d5" />

6) This shows own snapshot backup worked successfully.


******************************************************************************************THANK YOU******************************************************************************************
