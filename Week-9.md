**Lab 9.2 Exploiting Gloin**

Deliverable 1. Provide the Following Information to include commands and screenshots.  Create a tech journal page that covers the following.

**●    Target IP Address**
![9 1 1](https://github.com/CameronProvost/SEC-335/assets/89947377/650eb52b-e13a-4e16-9090-ae46a188c64c)


**●    Open Ports**
![9 1 2](https://github.com/CameronProvost/SEC-335/assets/89947377/261c909a-b514-4a44-847d-e0c254fd8015)



The open ports are 
22 OpenSSH
443 Apache httpd, OpenSSl, PHP
3389 Microsoft Terminal Services

**●    Discovered Vulnerability**

After navigating to the server through a browser I discovered a from page, so I used dirb to see if there is any other info we can access. 
![9 1 3](https://github.com/CameronProvost/SEC-335/assets/89947377/db10a19a-85e7-42ff-9750-67110f1e460c)

Using dirb I discovered both an admin directory and a db directory with a database that when accessed through the browser allowed me to download the database's data. Within this data is information on an admin account including the username and a password hash.  
![9 1 4](https://github.com/CameronProvost/SEC-335/assets/89947377/36f8b84d-3718-4f54-9ceb-8d00cf122668)

**●    How you achieved a foothold**

With this hash I will use hashcat to find the password for the admin account to login with on the admin directory. 
![9 1 5](https://github.com/CameronProvost/SEC-335/assets/89947377/44036e82-561e-4e4e-8cd4-8503d1c44724)
![9 1 6](https://github.com/CameronProvost/SEC-335/assets/89947377/f594e25b-7c20-4077-bd98-471443873ebe)


Through hashcat I found the password Moria2Featon6 which can be used to ssh into the server with the admin account. 
![9 1 7](https://github.com/CameronProvost/SEC-335/assets/89947377/297e4b3a-5abe-4869-87ff-8b352920fddc)

**●    How you achieved root/Administrative level compromise**

Once I am in with an admin account I have to find the root flag which is located in the same directory I am in. 
![9 1 8](https://github.com/CameronProvost/SEC-335/assets/89947377/20f0abcd-b5a8-4df7-b294-0b9c322ec56c)

**●    User Flag**
To get the user flag I need to change directories to find the gloin user and then that user flag. 
![9 1 10](https://github.com/CameronProvost/SEC-335/assets/89947377/3d523b03-7176-42b6-9397-1717fcc23104)

Then navigate to the gloin directory and find the User Flag
![9 1 11](https://github.com/CameronProvost/SEC-335/assets/89947377/c2c60f3d-272b-4f57-b6f8-0d20987661e9)


**●    Root Flag**

![9 1 9](https://github.com/CameronProvost/SEC-335/assets/89947377/107efdfe-575c-4fc9-aac4-24e1472a3f79)

**●    How might the vulnerabilities be mitigated by the systems administrator and developer?**

The system administrator made mistakes in how the server was set up allowing for SQL attacks. They also allowed password information to be publicly viewed which is what allowed me to access the server. 

**●    Reflection**
The lab went surprisingly easy as I was able to find the password hash quickly which allowed me access into the system. From there is was only a matter of finding the flags and navigating through the system to find the correct flags for the user. 
