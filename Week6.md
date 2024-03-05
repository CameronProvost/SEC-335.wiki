* Deliverable 1. Provide screenshots similar to the ones above showing the last 3 entries in /etc/passwd and /etc/shadow.


![6 1 1](https://github.com/CameronProvost/SEC-335/assets/89947377/aeb90108-d498-46f9-a3d5-867993ce33a1)


* Deliverable 2. Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this.



In this case this server is using the hashing algorithm SHA-512 because the prefix $6 indicates SHA-512. In the screenshots above the hashes have a prefix of $6.

* Deliverable 3. Examine user Galadriel's shadow entry.
What is the salt?
What is the hashed salt+password?

![6 1 d 3](https://github.com/CameronProvost/SEC-335/assets/89947377/23d27f2b-e331-4f5a-96e2-11f5426ac557)


The underlined red is the salt and the yellow underlined is the hash. 

* Deliverable 4. Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR. Provide a screenshot showing your results. 

Sudo apt install john

Copy etc/passwd and etc/shadow results to files etc_password.txt and etc_shadow.txt 
  
unshadow etc_passwd.txt etc_shadow.txt > unshadowed.txt


![6 1 d 4](https://github.com/CameronProvost/SEC-335/assets/89947377/140e5d1d-ee56-4964-9b0b-a84e062b9b48)

![6 1 4 2](https://github.com/CameronProvost/SEC-335/assets/89947377/e9166d0e-ced6-45d9-860b-e538dbe958f2)







* Deliverable 5. Let's see if you can reverse engineer the shadow file using python. The grayed out area has the plaintext password for gandalf. In the clear text part, you can see the rounds and the salt. Provide a screenshot similar to the one below. Use Boromir or Galadriel's shadow entry.


![6 1 d 5](https://github.com/CameronProvost/SEC-335/assets/89947377/6c3bfa89-ab11-4e4c-b650-ff92edd1a317)




* Deliverable 6. Crack at least one of the hashes using hashcat and show the result in a screenshot similar to the one below:


![6 1 d 6](https://github.com/CameronProvost/SEC-335/assets/89947377/1babd2d1-4d24-4d66-9135-f4c58cf48c02)


* Deliverable 7. Start a text or csv or markdown file similar to the one below. Include your successful guesses from Week 5 as well as the cracks from this week. We will need this data in our future adventures. A listing or screenshot of all your acquired passwords. This type of material is normally called "loot" in hacker parlance. Documenting uncracked hashes is also a great idea. You may have better luck cracking them as you learn more about your target or decide to crack on a real workstation instead of a kali vm.


| Username        | Password           | Service |
|-----------------|--------------------|---------|
| gandalf.grey    | gandalfrockyou     | SSH     |
| peregrin.took   | 28Peregrin         | SSH     |
| bilbo.baggins   | Frodo2013          | SSH     |
| samwise.gamgee  | Mallorn79          | SSH     |
| boromir         | BoRomir2000Z       | SSH     |
| galadriel       | galadrielarwen111  | SSH     |
| samwise         | RosieRosie         | HTTP    |
| bilbo           | Rivendell107       | HTTP    |
| pippin          | adminPippin        | HTTP    |

