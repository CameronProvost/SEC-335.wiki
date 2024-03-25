**Deliverable 1. Provide screenshots of open ports, their services and versions.**

![7 1 1](https://github.com/CameronProvost/SEC-335/assets/89947377/c8eacd16-3a35-4d89-82af-2fd133d8f68e)





**Deliverable 2. Provide screenshots of the services as they respond to client applications like web browsers and command line clients.**
![7 1 2](https://github.com/CameronProvost/SEC-335/assets/89947377/371122fd-c18c-4bf6-9548-ea0a6b115f5b)
![7 1 d2](https://github.com/CameronProvost/SEC-335/assets/89947377/fb6824bd-02b7-4392-8ba8-818f214194e6)






**Deliverable 3. Have you found any of the services particularly interesting? Please explain using annotated screenshots and brief captions or descriptions.**


FTP allows me to log in using anonymous with no password and upload my files. 

**Deliverable 4. Upload a test file (give it a distinctive Safe for Work name) and provide proof that you've done so in the form of screenshots of commands and output.**
![7 1 4](https://github.com/CameronProvost/SEC-335/assets/89947377/1b95063c-9fe8-428b-b4a4-df231286c222)

![7 1 4 1](https://github.com/CameronProvost/SEC-335/assets/89947377/b047af78-8077-4b3d-9c0c-37014de5c83a)
![7 1 4 2](https://github.com/CameronProvost/SEC-335/assets/89947377/fbd093c0-c758-410e-ae58-beb317f34034)








**Deliverable 5. Provide evidence of remote code execution such that you can output the systems /etc/passwd file. How did you do this?  Are there any accounts of interest? (At this point you should at least have the privileges of the attacked service)**

![7 1 5](https://github.com/CameronProvost/SEC-335/assets/89947377/7fae1651-d54c-4e6f-86ae-900389ea2ca9)
![7 1 5 2](https://github.com/CameronProvost/SEC-335/assets/89947377/cee86f91-8b60-45d4-88be-e755f7c49aed)




**Deliverable 6. What did you find and how did you find it?  Can you leverage this data to your advantage?**

I found an mysql user and a user called peregrin.took and after reading more about mediawiki found to look for user information and passwords in a file called LocalSettings.php.From this file I found the password 1Tookie.


![7 1 6](https://github.com/CameronProvost/SEC-335/assets/89947377/23342df4-e576-4188-9a22-80bb5e2291bd)




**Deliverable 7. You should be able to get into pippin as an authorized user. Provide a screenshot showing your session and cat the user-flag**

![7 1 7](https://github.com/CameronProvost/SEC-335/assets/89947377/ea996cee-5dc2-463a-b58f-75e2de7ac2ef)


**Deliverable 8. Enumerate this internal data source to determine where and in what fields useful data might exist. You very likely learned about this system in SYS255,265 and SEC260. Break out your old notes and get on with it. Describe what you found. In the end, you are looking for a new identity and a credential.**

![7 1 8](https://github.com/CameronProvost/SEC-335/assets/89947377/da43bc36-68cb-47c3-a3ab-8ce87ea222b8)


**Deliverable 9. The credentials you've found are not terribly useful by themselves, you will need to use advanced hash cracking techniques to get what you need. There are very few references on how to get this done, but the following [linkLinks to an external site.](https://forum.hashkiller.io/index.php?threads/25-reward-need-help-in-formatting-modifying-mediawiki-pbkdf2-sha512-hashes.32787/) might push you in the right direction.**
![7 1 9 1](https://github.com/CameronProvost/SEC-335/assets/89947377/ca79a99d-dc2f-4a72-a896-82c80c4fd7b1)

![7 1 9 2](https://github.com/CameronProvost/SEC-335/assets/89947377/41dbc1b6-54aa-48db-b07d-344ea43eb571)
![7 1 9 3](https://github.com/CameronProvost/SEC-335/assets/89947377/f59069a0-7712-4f93-a0ad-53928662615d)

**Reflection**

This lab made it clear the dangers of unsecure system configuration settings and password security as I was able to exploit a misconfigured ftp system and find root access. The system admin made mistakes allowing for anonymous FTP logins and not disabling this. Also allowing for root SSH access which allows attackers access and a way to test passwords. 

