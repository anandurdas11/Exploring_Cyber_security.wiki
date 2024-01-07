
### Usage of SIEM Tool

- Log Analysis
- Security Investigation
- Log Monitoring and perform Incident Response
- Customized Dashboards can be created to analysis and investigate Logs
- Analyze data through patterns in a Analytical Manner

### Components of SIEM Tool:

- Forwarders: Collect Data from various sources and send it to Splunk Indexer
- Indexers: Store and Index the data for fast search and monitoring purpose
- Search Head: Interface for users to search, visualize, and analyze data.
- Splunk Apps/ Add-on: Plugin can be added for specific task
- Deployment Server: Manages configurations and updates across multiple Splunk Instances

### Architecture of SIEM Tool:

- Forwarders - collect data from sources.
- Indexers - store and index the data.
- Search Heads - provide the interface for users to interact with and analyze the indexed data.

### Advantages:

- Real-time Monitoring: Enables real-time monitoring and analysis of machine-generated data.
- Scalability: Distributed architecture allows horizontal scaling to handle increasing data volumes.
- Can add multiple Plug-ins so we can create our own customized dashboards
- Search Capabilities - Powerful search language (SPL) for complex queries and analytics.
- Large community support and numerous pre-built apps and integrations.

### Disadvantages:

- Licensing costs can be significant for large-scale deployments.
- Setting up and maintaining Splunk in a distributed environment can be complex.
- Requires significant hardware resources, especially for large deployments.
- There should be enough knowledge to work with search queries and other apps so effectively one can resolve the security breaches

### Features:

- Search Processing Language (SPL): Allows complex querying and analysis.
- Customized Dashboards: Enables creation of customizable visualizations and dashboards.
- Machine Learning Toolkit: Allows predictive analytics and anomaly detection.
- Data Ingestion: Supports various data sources and formats (logs, metrics, etc.).
- Security and Compliance: Provides features for securing data and meeting compliance requirements.


### Install and configure Splunk

First we install splunk enterprise addition in windows,linux or Mac based on the host os.

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/a41c1076-8b3c-4a5a-838e-eec1a6a3c708)

Then we add the receiving port 

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/347b11dc-b8ec-4ac4-aea5-f28d56d89af0)

Install the splunk universal forwarder in kali linux

Goto opt/splunkforwarder/bin using the terminal
Type the command `sudo ./splunk start --accept-license`

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/8e7bbcac-6f5d-485e-8d34-8939111bce9f)

For the first time it will ask to create a username and password create it.

Then we will forward the logs to the receiving port `9997`

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/2305adb5-e98f-4c26-a5f0-3566d97102fd)


`sudo ./splunk set deploy-poll `: (This you have to enable on Universal Forwarder where host ipaddress will be of the system on which universal forwarder is downloaded and management port no. you have to specify)

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/3d8f6106-5ae3-4b45-9bb2-6ffa46e1526e)

port `8089` management port

`sudo ./splunk add monitor /var/log `

Then we will use this command to monitor the var log

After that we will restart the splunk service in the kali linux

`sudo ./splunk restart`

![image](https://github.com/anandurdas11/Exploring_Cyber_security/assets/83402050/e0a28ed9-ebeb-4099-bd86-3f100ec1dc85)

After we check for splunk enterprise for logs of kali we can see the logs.



