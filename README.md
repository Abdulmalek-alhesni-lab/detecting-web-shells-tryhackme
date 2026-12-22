# Tryhackme Writeup: Detecting Web Shell

Explore web shell detection by analyzing logs, file systems, and network traffic.

In this room, I explored the critical techniques used to detect and mitigate web shells — one of the most common methods attackers use to maintain a persistent foothold on a web server. While general network security often focuses on perimeter defense, this module dives deep into the application layer, examining how adversaries exploit file upload vulnerabilities to execute remote commands.

<img width="1100" height="243" alt="image" src="https://github.com/user-attachments/assets/9bce7683-0e51-4669-924e-5eb3435c717b" />

Access to room: https://tryhackme.com/room/detectingwebshells

## Task 1: Introduction

Knowing how to detect web shells is an essential skill for SOC Analysts and Incident Responders. Web shells are a common technique attackers use to gain an initial foothold on target systems. They provide remote access, enabling various actions later in the attack chain. In this room, we will begin by refreshing our understanding of web shells, then dive into detection techniques using a variety of logs and tools.

### Learning Objectives

- Understand what web shells are and how attackers use them
- Detect web shell activity through log, filesystem, and network analysis
- Understand common tooling in web shell detection

### Answer the questions below

I understand the learning objectives and am ready to embark on a web shell adventure.

**No answer needed.**

## Task 2: Web Shell Overview

### Web Shell

It is a malicious script that an attacker uploads to a website (usually by taking advantage of a weak file upload feature). Once it’s there, the attacker can use a web browser to send commands to the server from anywhere in the world.

### Why do attackers use them?

- To Get In: It’s an easy way to gain initial access.
- To Stay In: It acts as a “backdoor” so they can come back later.
- To Explore: Once they have control, they use the shell to steal data, find other computers on the network, and take over the entire system.

Below is a simple example of a web shell named awebshell.php that can run commands remotely through the web interface. Note that the web shell is located in the /uploads directory of the target server, 10.10.10.100.

<img width="1100" height="587" alt="image" src="https://github.com/user-attachments/assets/e1c19950-72ed-4b69-aae4-bfe9dfeff327" />

### Web Shell Deployment

For an attacker to upload and execute a web shell, a file upload vulnerability, misconfiguration, or prior access to the system is required. These vulnerabilities arise when an application fails to validate file type, extension, content, or destination. While web shells are used as an initial access vector, they can also serve as a persistence mechanism if the attacker has already compromised the system and wants to maintain long-term access.

Imagine a simple website that allows you to upload your pet photos. The website is intended for storing images. However, if developed insecurely, an attacker may upload a web shell like shell.php or mydog.aspx and gain command execution on the server.

### Examples in the Wild

#### Hafnium & ProxyLogon

Hafnium (opens in new tab), a Chinese-based APT, uploaded .aspx web shells to Windows Exchange servers in directories such as \inetpub\wwwroot\aspnet_client\. They have also been seen modifying existing .aspx files in directories such as \install_path\FrontEnd\HttpProxy\owa\auth\.

Once the web shell is successfully deployed, Hafnium continues on to execute commands, perform reconnaissance, dump credentials, further establish persistence through new user accounts, move laterally, exfiltrate data, and cover their tracks to evade detection.

#### Conti Ransomware Attackers

Conti (opens in new tab) Ransomware threat actors abused a similar vulnerability in Microsoft Exchange, which allowed them to upload an aspnetclient_log.aspx file to the same \aspnet_client\ directory as Hafnium. Within minutes of the initial web shell upload, they uploaded a backup web shell and mapped out the network's computers, domain controllers, and domain administrators.

### Answer the questions below

**2.1 Which MITRE ATT&CK Persistence sub-technique are web shells associated with?**

<img width="1100" height="461" alt="image" src="https://github.com/user-attachments/assets/545be93f-6650-4dce-82b1-775559d8fa75" />

**Answer:** T1505.003

**2.2 What file extension is commonly used for web shells targeting Microsoft Exchange?**

**Answer:** .aspx

## Task 3: Anatomy of a web shell

### Anatomy of a Web Shell

#### Legitimate Function Abuse

Web shells rely on the abuse of legitimate functions within programs.

System execution functions in , such as shell_exec(), exec(), system(), and passthru(), can be abused to gain command execution.

#### Under the Hood

Here is a simple web shell written in PHP. Let’s take a look at its functionality.

- Checks if the cmd parameter is present in the URL ?cmd=whoami
- Stores the user supplied command in the variable $cmd
- Executes the command using shell_exec()
- Displays the output
- HTML for the user interface
- Command to execute
- Output

<img width="1100" height="305" alt="image" src="https://github.com/user-attachments/assets/c674e460-6761-4775-a688-d1216f8e7144" />


Web shells vary in complexity and capabilities. They can range from simple one-liners that execute commands via a URL, to fully-featured interfaces with graphical user interfaces (GUIs), password protection, and built-in file managers.

### Answer the questions below

**3.1 Access the shell and determine which account you have access to by running the whoami command.**

<img width="1100" height="352" alt="image" src="https://github.com/user-attachments/assets/7417801b-ee3a-457b-8783-0c27d21cb5ad" />


**Answer:** www-data

**3.2 List the directory contents and find the flag using the ls and cat commands.**

<img width="1078" height="369" alt="image" src="https://github.com/user-attachments/assets/981a1735-aaa4-425f-991c-5ee30dd01d61" />

**Answer:** THM{W3b_Sh3ll_Usag3}

## Task 4: Log-Based Detection

### Web Server Logs

Web shells rely on the abuse of web servers, so web server logs are a natural place to start our hunt for evidence. We will explore what to look for in popular web servers like apache & Nginx. Understanding the difference between normal and suspicious behavior can help uncover malicious activity.

While the format of web server logs varies depending on the service, access logs generally follow a similar structure and include the following information.


The remote log name field is typically represented by a hyphen (-), as it is a legacy field that is rarely used today. However, it still appears in access logs for compatibility. Similarly, the authenticated user field is usually shown as a hyphen as well, unless the server required prior authentication, in which case it may contain the actual username.

<img width="1100" height="201" alt="image" src="https://github.com/user-attachments/assets/e23bbee3-aa39-443e-9744-04e62a76220a" />

### Web Indicators

#### Unusual HTTP Methods & Request Patterns

- Repeated GET requests in quick succession could mean an attacker is probing for a valid place to upload a shell
- POST requests to valid upload locations following repeated GET requests
- Repeated GET or POST requests to the same file could indicate web shell interaction

### Auditd

A native Linux utility that tracks and records events, creating an audit trail. Rules can be created for auditd, which determine what is logged in the audit.log. Rules can be highly configured to match specific conditions, such as when certain programs are run or files are modified in a particular directory. In the example below, ausearch is used to search for any logs matching the web_shell rule.

### Web & Auditd Correlation

Detecting web shells effectively requires correlating multiple log sources. Combining web access and error logs with auditd provides more insight and can confirm if a file was created, modified, or executed, and by which user or process. A suspicious POST request in web logs can be linked to an audit event that includes a creat or execve syscall, showing a script wrote a file or ran commands. Combining this information helps us build a clearer picture of the attack sequence.

### Leverage SIEM Platforms

Some benefits of Security Information and Event Management (SIEM) platforms include:

- Centralized log collection and correlation, which is especially useful when dealing with many different log types.
- Targeted queries can be created to uncover signs of malicious activity, including web shells.
- Allows analysts to search and analyze logs more efficiently.

### Answer the questions below

**4.1 What is the part of the URL that associates values to parameters and can be a valuable indicator of web shell activity?**

**Answer:** Query strings

**4.2 What auditd syscall would confirm that a file was written to disk following a suspicious POST request to /upload.php?**

**Answer:** creat

## Task 5: Beyond Logs

### File System Analysis

An attacker’s web shell must be stored somewhere. Analyzing web server files is crucial in identifying uploaded web shells or locating files modified to include a web shell payload.

It should be noted that some platforms like WordPress and Django store page content in a database rather than a file system, so malicious code may be injected into posts, themes, or settings and won’t appear in normal file system searches.

Here are some common web server directories where web shells are typically placed:

- Apache : /var/www/html/ Default on most Linux distros
- Nginx: /usr/share/nginx/html/ Default on many Linux setups
- Even if a custom root path is configured, attackers can guess or scan for common upload directories, like /uploads/, /images/, or /admin/ like we saw in Task 3.
- Temporary directories like /tmp can also be abused if file permissions are not configured securely.

### Suspicious or Random File Names

Can be used by attackers to evade detection. Be on the lookout for names that deviate from standard application files.

- Monitor files with executable extensions like .php & .jsp
- Be on the lookout for double extensions to disguise malicious files image.jpg.php

### Helpful Commands

You can use find to search for recently modified scripts. In the example below, it is used to search the /var/www directory for .php files modified between two specific dates using the -newerct option. Another helpful tool, grep, can be used to track down suspicious functions like eval( within files. In the example below, we use it to search the WordPress directory wp-content.

#### Find & Grep Command Usage to Locate Specific Files

```bash
user@tryhackme$ find /var/www -type f -name "*.php" -newerct "2025-07-01" ! -newerct "2025-08-01"
/var/www/html/uploads/awebshell.php          // Web shell created between the dates above.

user@tryhackme$ grep -r "eval(" wp-content
/wp-content/uploads/awebshell2.php :eval(b64_dd($['cmd']));  // Web shell containing eval(
```

### Network Traffic Analysis

Network traffic analysis allows analysts to go beyond logs by examining the data exchanged between a client and a server. By inspecting packet payloads, it becomes possible to observe attacker behavior on a more detailed level.

Many of the indicators that analysts need to be on the lookout for in log analysis can be applied to network traffic analysis as well.

- Unusual HTTP Methods & Request Patterns
- Suspicious User-Agents & IP Addresses
- Encoded Payloads
- Malicious Code or Commands in Request Bodies
- Unexpected Protocols or Ports
- Unexpected Resource Usage
- Web Server Processes Spawning Command Line Tools

Packet captures provide important details that can be critical in confirming an attack. For example, in a PCAP showing a POST /upload.php request, you might see a PHP web shell (webshell.php) being uploaded directly with the shell's source code visible in the payload. This level of detail helps further validate exploitation attempts.

Some useful Wireshark http filters.

```text
http.request.method == “METHOD”
```

Hunting for repeated or unusual requests can be useful

```text
http.request.uri contains “.php”
```

Can be helpful in finding suspicious or modified files

```text
http.user_agent
```

Used to locate unusual or outdated User-Agents

### Answer the questions below

**5.1 What command would you use to locate .php files in the /var/www/ directory?**

**Answer:** find /var/www/ -type f -name “*php”

**5.2 Which Wireshark filter would you use to search specifically for PUT requests?**

**Answer:** http.request.method == “PUT”

## Task 6: Investigation

### Answer the questions below

**6.1 Which IP address likely belongs to the attacker?**

<img width="1100" height="272" alt="image" src="https://github.com/user-attachments/assets/b0c8f2df-8ed1-442d-8b88-8fa1b0c37a3a" />


**Answer:** 203.0.113.66

**6.2 What is the first directory that the attacker successfully identifies?**

<img width="1100" height="244" alt="image" src="https://github.com/user-attachments/assets/129b2744-781f-4b9a-9d26-73ab991b9e7e" />


**Answer:** /wordpress

**6.3 What is the name of the .php file the attacker uses to upload the web shell?**

<img width="1100" height="192" alt="image" src="https://github.com/user-attachments/assets/4369a723-12c4-4efd-ad92-8ed698abf07d" />


**Answer:** upload_form.php

**6.4 What is the first command run by the attacker using the newly uploaded web shell?**

<img width="1100" height="153" alt="image" src="https://github.com/user-attachments/assets/b35e38fd-d566-4caa-a04c-0cfd502cebf4" />


**Answer:** whoami

**6.5 After gaining access via the web shell, the attacker uses a command to download a second file onto the server. What is the name of this file?**

<img width="1100" height="109" alt="image" src="https://github.com/user-attachments/assets/54ae71d5-ef5c-4742-8873-e637f97e84f5" />


**Answer:** linpeas.sh

**6.6 The attacker has hidden a secret within the web shell.**

Use cat to investigate the web shell code and find the flag.

<img width="1048" height="230" alt="image" src="https://github.com/user-attachments/assets/947125bc-3d80-4025-bdfe-3f52e48893cf" />


**Answer:** THM{W3b_S3ll_Int3rnals}

Finally I completed the lab successfully .

## Original Source and Attribution
Original Author: Sampana
Original Documentation:
https://medium.com/@sampanaacresth03/tryhackme-writeup-detecting-web-shell-047d4fa01996

The original documentation belongs to its respective author. Refer to the original publication for its screenshots and walkthrough. Any reused material must comply with the author's applicable licence or permission.
## Attribution
A huge credit to Sampana for creating the original documentation featured in this repository!

I have completed this learning path myself and am sharing these materials here as evidence of my course completion and to track my personal learning journey.

Thanks for reading.
