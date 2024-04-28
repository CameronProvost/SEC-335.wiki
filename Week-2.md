Activity 2.1 Host Discovery 

Technical 

One liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt

* for ip in $(seq 2 50); do ping -c 1 10.0.5.$ip &> /dev/null && echo "Up: 10.0.5.$ip" >> sweep.txt; done



Fping

* fping -g 10.0.5.2 10.0.5.50 -a -q > sweep.txt

NMAP

* nmap -sn 10.0.5.21
* sudo nmap -n -vv -sn 10.0.5.2-50 | grep -E 'Nmap scan report for|Host is up' | awk '/Nmap scan report/{ip=$NF} /Host is up/{print ip}' > sweep3.txt


Reflections 

I was struggling to get the nmap one liner to produce results for only the reachable ips so I had to specify for only hosts that are up. 


Lab 2.2 port Scanning 2

Reflection:

This weeks lab allowed me to learn a lot about network scanning and the process of using NMAP. There is a lot of documentation online that helped me with my troubleshooting which allowed for this lab to be an easy process. 

