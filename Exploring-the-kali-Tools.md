# Exploring the kali linux tools # 











### Nmap ###

NMAP, the Network Mapper. NMAP is designed for network exploration and security auditing. It can scan a host or series of hosts using IP packets looking for hosts and devices and the ports, services, and applications running on those hosts and devices.

##### NMAP SCAN TYPES

-sS TCP SYN stealth port scan (default for root user)

-sP Ping Scan

-sU Udp port scan 

-sT TCP connect() port scan (default for normal user)


![Screenshot 2023-12-29 225317](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/a31e7b3f-c058-4783-bcb1-aec79929944d)


-sV this command can be used give services running on the machine and its detail 

	nmap -sV ip_address 

![nmap-sV](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/93e4f519-aae9-4e1f-b0f4-67860a92cbc4)

  so we can see in the above image many services along with the detials such as    version etc are listed in the scan.


	nmap -O ip_address can help to identify the os the target is system is running 

![Screenshot 2023-12-30 082754](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/48581df1-a9cd-4b66-a6b7-1e13eb459549)

So here we can see the os details


	nmap -sP network address 


This -sP flag help in discovering the live hosts in the network 

![Screenshot 2023-12-30 083309](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/84a4c23c-cbe5-4140-8e98-319d2a439937)




### Netdiscover ###

Netdiscover  used to inspect your network ARP traffic, or find network addresses using auto scan mode, which will scan for common local networks.


	sudo netdiscover -r network_address


![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/243e5085-d404-4493-886d-040ff50f23b4)


