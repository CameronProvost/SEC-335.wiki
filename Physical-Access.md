**Physical Access (Windows)**


**1) Download Windows 10 VM from:**
https://drive.google.com/file/d/1gfnJ_xJF6-zX1_pN09Jwks-qNyJtEeLC/view?usp=sharing 

**2) Open VMWare Workstation**
**3) Click File-Open and Browse to the downloaded Windows 10 File**
**4) Select the Windows 10 OVA File and Open- it will take a bit to import**
**The password for champuser is Ch@mpl@1n!22**


**1) Download Kali Live Boot from https://www.kali.org/get-kali/#kali-platforms **
**2) From VMWare settings, choose your image as your CD/USB for the Windows Virtual Machine.**
**3) Start your Windows VM. As it is starting, press ‘F2’ in order to open BIOS settings.**
**4) Move to Boot tab and increase the ‘CD-ROM Drive’ to the top of the order:**
**5) ‘F10’ for save and exit**
**6) Start your system as ‘Live system’:**


**Deliverable-1: Screenshot of your Windows Machine starting with Kali Live. Similar to this:**

![physical 1](https://github.com/CameronProvost/SEC-335/assets/89947377/d8e2246f-c13a-4399-8051-20b41b43c4c3)


**7) Find the right command to list disks in kali. It should give a result similar to this:**
 
sudo fdisk -l

**8) Detect the right disk where your Windows OS is installed.**
**9) Create a directory to mount your disk, and mount the right disk to this directory:**

sudo mkdir /mnt/windows
mount /dev/sda2 /mnt/windows

**10) Change your directory to the System32 directory, where all the OS files are stored:**

cd /mnt/windows/Windows/System32

**11) Here,**
**a) move Utilman.exe to another name**

mv Utilman.exe Utilman.exe.bak

**b) copy cmd.exe as Utilman.exe**

cp cmd.exe Utilman.exe

**12) Shut down VM and start as regular Windows VM**
**13) Ctrl+U should open terminal (Alternatively, you can click on Ease of Access button):**

**Deliverable-2: Screenshot of cmd on the login screen**
![physical 3](https://github.com/CameronProvost/SEC-335/assets/89947377/2691b757-afd9-4eb1-81e9-d685bbbead7d)


**14) Add a new user called “Kali”:**

Net user Kali <password> /add

**15) Add this user as Administrator**

Net localgroup administrators Kali /add

**16) Restart the Windows VM to have the new account listed:**

**Deliverable-3: Screenshot of the user “Kali” appearing on the login screen**
![physical 2](https://github.com/CameronProvost/SEC-335/assets/89947377/fdc189f1-fa3e-4e15-ae52-03ec7c4488ff)


**17) Start your Windows VM as “Kali Live” again and restore Utilman.exe**
**(As an ethical hacker, you can’t break things and leave them broken)**

**Deliverable-4: Reflection and Journal**

**Reflection:**
I enjoyed this lab and using Kali to gain access to a Windows machine through corrupt files. This is something I have done in the past on my own machines so I had a sense of what to do. I think this was a good experience in practicing how to use a tool like Kali to gain access to machines. 
