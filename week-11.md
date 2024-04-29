Deliverable 1.  A screenshot showing your session information from your foothold session and optionally, a screenshot showing your root shell.

![11 1 6](https://github.com/CameronProvost/SEC-335/assets/89947377/bc75e367-4d22-480c-ac6b-32f39d627f2e)
![11 1 5](https://github.com/CameronProvost/SEC-335/assets/89947377/f0d91d54-d9b6-465d-9308-1bc821a2866e)



Deliverable 2. Gain a foothold on Nancurinir using Metasploit. Provide a series of screenshots that document your interactions with the target via your Metasploit session(s). 

First I load my exploit that I used to access Nancurinir.

![11 1 1](https://github.com/CameronProvost/SEC-335/assets/89947377/67b6af51-bef2-4048-b7db-b1ce887cfc29)


For this exploit I need to add the options needed to execute the exploit which I have from previous labs.
Password: shallnotpass
RHOSTS: 10.0.5.28
USERAGENT
USERNAME: gandalf

![11 1 2](https://github.com/CameronProvost/SEC-335/assets/89947377/513c9cf7-9cc2-4f32-88cf-a85e415e21b6)


Then run the exploit and access the shell on Nancurinir. 

![11 1 3](https://github.com/CameronProvost/SEC-335/assets/89947377/8d26fe70-ad1b-4221-a04a-5e4e48d5fd11)



Now with access to the target’s shell I used a python command to make the shell interactive which will allow me to find the root flag. Through the shell I used Gandalf's password because from the last lab I know that he has root access. Once into gandalf's account I can escalate to root and cat the flag. 

![11 1 4](https://github.com/CameronProvost/SEC-335/assets/89947377/2df79006-4df8-4268-bc12-a582f32fa6c0)


**Reflection:**
Metasploit makes what we do in this class much easier as everything is set up and all that is needed is adding target information. There are limitations compared to out own created shells as Metasploit is premade so you can't always customize to exactly what you want. However this is much more efficient then doing it by hand. 
