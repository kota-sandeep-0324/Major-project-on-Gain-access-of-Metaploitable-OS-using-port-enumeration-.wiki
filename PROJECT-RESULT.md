
![1](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/c4ff9008-0f92-4e68-981f-b602803534fd)

•	First we need to findout nbt scan of  Metasploit <ip> address,after that we need to scan of gmail.com 
•	#To scan the device & username,MAC address,sserver 
![2](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/69a91755-c4bc-4f14-a087-f5a02a7f6f9b)
•	nbtscan -v<ip>:#to know version of the target machine enum4linux 
•	#this tool to get details linux only&This is the direct tool & it works only in LAN 
•	*sudo enum4linux<ip>:#To get OS info &password policy,netbias information 
 
![3](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/0e174177-8b92-4490-9e4f-03f69ec6ea50)
![4](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/52bade2b-e040-488e-8699-a66b511573de)
![5](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/b34d952f-b235-4243-8932-a927f1995231)
![6](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/c0ae0796-31f8-4ed4-a613-af17d468ad80)
![7](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/47c5f8c5-2cee-4022-bef9-3b22829b8f62)
![8](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/9b64dcd3-f78f-48e6-b8ea-4bf521555094)

•	# Telenet Enumeration: 
•	Telenet is a network protocol used to virtually access a computer and to provide a two-way,collaborative and text based communication channel between two machines.  
•	First we have to scan the <ip> using nmap for open portd,if telnet is open then enter in the target system 

![9](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/b2a21545-1589-46c1-98c2-beb8eed326db)

•	telnet<ip>#Using this command we get remote access of the target system,if you know username&password enter it if not go with password cracking tools 

![10](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/203a227d-f86f-4be9-8581-8a316b1fe9e4)
•	#We are doing enumeration using password cracking tools(brutforce attack) 
![11](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/d17e2988-0998-42df-a2bd-df362448c729)
•	Now we using hydra & medusa tools >>create a guessing user name & passwd file and save it (or) uname,passwd download files (or) You know some details about targer so using that details we can generate passwords list using cupp tool (git clone 
https://github.com/Mebus/cupp.git[)](https://github.com/Mebus/cupp.git)
 
![12](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/70cef30c-d2b7-4018-9426-8e05bf57d2fe)
![13](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/530d268a-5987-4412-aef5-10ec971cd9db)

•	python3 cupp.py -i #cupp tool run command 

![14](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/0a0d03b9-0247-4060-8162-efcb2af8ff69)
![15](https://github.com/kota-sandeep-0324/Major-project-on-Gain-access-of-Metaploitable-OS-using-port-enumeration-/assets/138215955/5a92c78e-8b85-445d-8233-6b9378a9f380)

•	#CRACKING LOGIN CREDENTIALS USING HYDRA  
Now we are doing file sharing so we have to check FTP(PORT 21) open or not using [nmap -P ] port scaning Now search the files where you have stored particular path hydra -L /home/kali/Desktop/c.ini -P /home/kali/Desktop/pass.ini ftp://192.168.0.236 Like this you have to replace /home/kali/Desktop/c.ini your files location & ftp:// tar -xvf # to read files force fully poweroff #To shutdown 

