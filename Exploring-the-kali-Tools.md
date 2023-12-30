# Exploring the kali linux tools # 










## Information Gathering Tools ##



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



### Dmitry ###

Dmitry stands for **DeepMagic** Information Gathering Tool. This tool is mainly used for informatation gathering it help in getting many useful info like
emails related to website , finding subdomain , where the server is located etc.


	dmitry -s domain 

This command will help in finding the sub domains of the website main domain 

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/f1f59c9a-1935-4799-be24-b8dde8577125)

we can see in the above example the we are trying to find subdomain of ***amrita.edu*** we can see  that tool have provided as with subdomains info 



	dmitry -e domain

 with the  help ***-e*** flag we can find the emails related to that domain 

  ![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/5889e85a-be22-419c-b3d7-c7fd7cfa7942)

we can see that we got email  ganesh@am.amrita.edu 




## Vulnerability Analysis ##


### Nikto ###

- Nikto is a powerful tool used by hackers and penetration testers to scan websites for vulnerabilities. 
- It helps identify the weakest link in a target, making attacks more efficient. It  requires specific types of information like IP addresses, web domains, or SSL-enabled websites to perform scans.

`nikto -h ip or domain_name` 

 The above command takes ip or domain name as input and scans for vurnerabilities

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/f65876b9-f264-409e-83fc-01d3d5fc567f)

when we can ***amrita.edu*** its give some results such as

***target ip*** 
***target port***


`nikto -h ip or domain -ssl`

this command helps to  scan website that uses https 

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/f65876b9-f264-409e-83fc-01d3d5fc567f)

so we can see the output it is giving the ssl information 


