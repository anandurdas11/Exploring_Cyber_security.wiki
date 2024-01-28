
## TOOL USED HERE ##

### ETTERCAP ###

 >Ettercap is a comprehensive, open-source network security tool used for analyzing, monitoring, and manipulating network traffic in a computer network. Originally developed for Unix-like operating systems, it has since been adapted for Windows as well. Ettercap operates as a man-in-the-middle (MITM) attack tool, allowing cybersecurity professionals, penetration testers, and ethical hackers to inspect and modify data as it passes through a network.
 
### Familiarization with tool ###

![Screenshot 2024-01-28 201532](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/b5450883-ad88-4e55-bcbf-ed23151b2b65)

So here we set  the interface on which have to start sniffing and related attacks. Then we start sniffing on the interface.

## ARP SPOOFING ##


>**ARP spoofing** is the process of linking an attacker’s MAC address with the IP address of a legitimate user on a local area network using fake ARP messages. As a result, data sent by the user to the host IP address is instead transmitted to the attacker.


### CAUSE OF ATTACK ###


> The main cause of ARP spoofing attacks is the fundamental trust issue within the Address Resolution Protocol (ARP) itself. ARP is a network communication protocol that helps devices translate IP addresses, which are easy for humans to remember, into MAC addresses, which are the unique identifiers used by network devices.


### PREVENTION ###

> We can prevent it by implementing the IDS(Intrusion detection system).
> Using the Arp-spoof detecting software.

## PERFORMING THE ATTACK ##

> First we discover all the hosts and choose the target on which we want to perform Arp spoofing attack.

![Screenshot 2024-01-28 225105](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/eeb667ab-bd82-4aa5-8aac-d830a5d5609a)

> So here the target is `192.168.219.142` and the target gateway is `192.168.219.2`

we set  `192.168.219.2` as target 1 and as target 2 `192.168.219.142`

![Screenshot 2024-01-28 230118](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/bdea40b5-bb4c-4c2f-b661-7ab563985ef6)

So the targets  are set in targets list 

![Screenshot 2024-01-28 230443](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/f3470e2e-f999-43be-aa86-8c40cc09776d)

Then we perform the arp poisoning attack

![Screenshot 2024-01-28 230751](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/fbe7baf6-a2c4-4cf7-93b4-a2a9f0a45f6f)

Now we can see that we are able to see the traffic.
So our attack is successful.

### Splunk Logs ###


![Screenshot 2024-01-28 231722](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/769ee021-27c6-4911-a881-6d96f55cd02e)

When analyze the splunk reports we can see that http request was successful but there was no sign of showing arp spoof.


## DNS SPOOFING ##



>In a DNS spoofing attack, the attacker exploits vulnerabilities in the DNS resolution process to provide false information to a DNS resolver, which is responsible for translating domain names into IP addresses. The goal of DNS spoofing is to redirect users to a fraudulent website or to intercept sensitive information.


### CAUSE OF ATTACK ###

>1. **Weaknesses in DNS Protocol:** The DNS protocol itself can have vulnerabilities that attackers exploit. For example, if the DNS messages are not adequately protected, an attacker might inject false DNS responses into the system.  
>
>2. **Lack of DNS Security Extensions (DNSSEC):** DNSSEC is a suite of extensions to DNS designed to add an additional layer of security by signing DNS data with cryptographic signatures. If DNSSEC is not implemented or configured incorrectly, it can leave the DNS system susceptible to spoofing attacks

### PREVENTION ###

>To prevent DNS spoofing, organizations and individuals should implement several key measures. Firstly, deploy DNS Security Extensions (DNSSEC) to authenticate and verify the integrity of DNS data through cryptographic signatures. Additionally, configure DNS resolvers to limit open access, ensuring they respond only to authoritative queries.


### PERFORMING THE ATTACK ###

>So to perform the attack we will be using the dns spoof plugin that is available in Ettercap that we previously used.
>
>And we also have to modify `/etc/ettercap/etter.conf` file and `/etc/ettercap/etter.dns` to change to perform the dns spoofing attack.

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/fca8dcc7-01ab-4d39-b307-c9924164f24d)

>we will turn on the redirection and which website we spoof the DNS.
>So first start the dns spoofing using the plugin in the Ettercap plugins.

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/cab4d2fb-b0ff-4734-a6ef-9e0202974c17)

> So we can see that we have dns_spoof plugin. After starting the dns spoofing we will use
> Arp poisoning again to make the attack successful.

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/ddc7f7f5-00f5-426b-8101-7c49444d0b10)

> We will add all the gate way as the first target and others host as the second target.

Now if we try to navigate to the specified website it should goto Apache server running on the attacker machine.

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/2ce0ec11-8d4d-4a29-8e4f-7c14963de6fd)

So the attack is successful.


### Splunk Logs ###

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/86498b5c-7516-4f08-ab18-471df8335635)


So we can see in the splunk logs that we were redirected to other website that is a Apache server.
 