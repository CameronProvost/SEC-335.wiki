Passive Reconnaissance 

* Passive reconnaissance is a type of information gathering in cybersecurity that does not involve directly interacting with the target system. Instead, it relies on collecting publicly available information or monitoring network traffic passively to gather intelligence about a target.


* Tools Used 

Metagoofil - Searches domains for public files of a specified type, in this lab pdf with a command " sudo metagoofil -d champlain.edu -t pdf -l 10 -f metagoo_out/mydomainfiles.txt. This command searched the champlain.edu domain for pdf public pdf files and exported them to a file called mydoaminfiles.txt. 

exiftool - Metadata extraction for file types such as pdf and docx. In this lab we searched the files from champlain.edu using sudo exiftool "filename" 