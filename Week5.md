
Deliverable 1. Provide a screenshot that shows the lookup and reported hostname.

![5 1 d 1](https://github.com/CameronProvost/SEC-335/assets/89947377/27211c94-f9ce-478d-97c0-1daf363df04f)



* cewl http://10.0.5.21/bios/frodo -d 1 | grep '[A-Z]' > frodo.small.txt
* cewl http://10.0.5.21/bios/pippin -d 1 | grep '[A-Z]' > pippin.small.txt
* cewl http://10.0.5.21/bios/bilbo -d 1 | grep '[A-Z]' > bilbo.small.txt
* cewl http://10.0.5.21/bios/samwise -d 1 | grep '[A-Z]' > samwise.small.txt


* rsmangler --file samwise.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output samwise.mangled.txt
* rsmangler --file frodo.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output frodo.mangled.txt
* rsmangler --file pippin.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output pippin.mangled.txt
* rsmangler --file bilbo.small.txt -x 12 -m 9  -l -s -e -i -p -u  -a --output bilbo.mangled.txt






* Deliverable 2. Using what you have during the reconnaissance modules, run a scan to determine any listening tcp services to include the service versions. Provide a screenshot of both your command and results.

![5,1 d2](https://github.com/CameronProvost/SEC-335/assets/89947377/7fbeae12-1e33-4973-9d2d-70efdbcf1fa4)



* Deliverable 3. Let's see if we can get a little more information on your website such as hidden directories. Research the dirb command and run it against the webserver.  Turn off recursion.   Provide a screenshot of anything secret you've found.

![5 1 d3](https://github.com/CameronProvost/SEC-335/assets/89947377/fa802046-c857-4b26-b12b-940e6732df4a)


I was able to find 10.0.5.21/admin through using the dirb command on the server. 


* Deliverable 4. Provide a screenshot that displays a prompt when attempting to access a protected directory.

![5 1 d 4](https://github.com/CameronProvost/SEC-335/assets/89947377/ff305dbf-44e0-44db-b3ea-4100f62c1b7a)

* Deliverable 5. For at least 3 shire staff, bypass authentication on the protected directory using the tool of your choice. Provide screenshot(s) showing the tool execution and the guessed password. (Make sure you validate all of these work)

![5 1 frodo](https://github.com/CameronProvost/SEC-335/assets/89947377/3c00283c-33bd-46e9-9965-570f3b8d9db5)
![5 1 pippin](https://github.com/CameronProvost/SEC-335/assets/89947377/80670249-8c88-42f8-a632-4324d730c659)
![5 1 samwise](https://github.com/CameronProvost/SEC-335/assets/89947377/97898cda-02ad-45bf-a0fe-87c3c82e0d94)



* Deliverable 6. Submit screenshots of your tool of choice reporting successful ssh password guesses of at least 3 member's linux accounts.


![5 1 d 6 1](https://github.com/CameronProvost/SEC-335/assets/89947377/79569f48-e1a6-410f-a427-1fbde13d476d)
![5 1 d6 ](https://github.com/CameronProvost/SEC-335/assets/89947377/88e0c1e8-30a7-4c52-b294-6070ef01cf31)
![5 1 d 6 2](https://github.com/CameronProvost/SEC-335/assets/89947377/a5d592a0-b6ab-4007-a12f-464ba5340b8e)





