
# IKB21403 – Vulnerability Analysis

## Lab 5: TryHackMe – Vulniversity

**Student Name:** Siti Zukrina Munawwarah binti Zul Azri  
**Student ID:** 52215125652  
**Programme:** Bachelor in Cybersecurity Technology (BCS)  
**Class:** L01 – B04  
**Platform:** TryHackMe  
**Room:** [Vulniversity](https://tryhackme.com/room/vulniversity)

---

## 1. Introduction

This practical was carried out in the Vulniversity room on TryHackMe. The aim was to practise a basic vulnerability-assessment workflow, beginning with network reconnaissance and moving on to web directory discovery, inspection of a file-upload feature, HTTP request inspection, and a reverse-shell exercise.

I used the TryHackMe AttackBox and the tools provided in the controlled lab environment. This report documents the procedures performed, commands used, evidence collected, results observed, and the security significance of the findings.

## 2. Objectives

The objectives of this practical were to:

- Deploy the Vulniversity target and verify connectivity from the AttackBox.
- Identify open ports, services, and service versions using Nmap.
- Discover web directories using Gobuster.
- Examine the web application's file-upload page.
- Inspect HTTP proxy settings and requests using Burp Suite Community Edition.
- Identify the file extension accepted in the room's upload exercise.
- Establish a reverse-shell connection in the authorised lab environment.
- Verify the account associated with the shell and retrieve the user flag.

## 3. Scope and Lab Environment

All testing described in this report was conducted against the intentionally vulnerable Vulniversity machine provided by TryHackMe. The activities were limited to the assigned lab target and its private lab network.

The following addresses and service details were recorded during the later practical session. TryHackMe assigns private IP addresses to each deployment, so these values may change when the room is restarted or redeployed.

| Item | Observed details |
|---|---|
| Platform / room | TryHackMe – Vulniversity |
| Attacker machine | `10.48.122.200` (AttackBox) |
| Target machine | `10.48.174.247` |
| Target web service | HTTP on TCP port `3333` |
| Target operating system | Ubuntu/Linux, based on the recorded service and shell information |
| Web server | Apache HTTP Server `2.4.41` |

**IP address note:** The addresses above are specific to the later session. Earlier screenshots may show different addresses because the target was redeployed and assigned new private IP addresses.

### Figure 1 – Target deployment

**[INSERT FIGURE 1 HERE]**

<!-- ![Figure 1 – TryHackMe lab environment](images/figure-01.png) -->

## 4. Methodology and Tools Used

The practical followed a sequence of target deployment, network reconnaissance, web directory enumeration, upload-page inspection, HTTP request inspection, and controlled reverse-shell verification.

| Tool / resource | Purpose in this practical |
|---|---|
| **Nmap** | Identify open ports and detect services and versions running on the target. |
| **Gobuster** | Enumerate web directories and locate paths that are not linked from the main page. |
| **Burp Suite Community Edition** | Inspect proxy settings and review HTTP requests during the upload exercise. |
| **Netcat** | Listen for the incoming connection during the reverse-shell stage. |
| **PHP reverse-shell file supplied by the room** | Used as part of the controlled TryHackMe file-upload exercise. |

## 5. Practical Steps, Evidence and Analysis

### Step 1 – Deploy the target and check connectivity

I deployed the Vulniversity target and connected to the TryHackMe AttackBox. Before starting the assessment, I checked that the target was reachable from the attacker environment.

The addresses visible in the later session were `10.48.122.200` for the AttackBox and `10.48.174.247` for the target.

**Finding and interpretation:** The target was available from the AttackBox, allowing the network and web enumeration stages to proceed. The IP addresses are session-specific and may change after redeployment.

**[INSERT FIGURE 1 HERE – Target and AttackBox deployment.]**

<!-- ![Figure 1](images/figure-01.png) -->

### Step 2 – Scan services with Nmap

I used Nmap with service-version detection to identify open ports and the services running on the target.

**Command used:**

```bash
nmap -sV 10.48.174.247
```

**Observed results:**

| Port | Service / version identified |
|---|---|
| `21/tcp` | FTP – vsftpd `3.0.5` |
| `22/tcp` | SSH – OpenSSH `8.2p1` Ubuntu |
| `139/tcp` | NetBIOS-SSN – Samba smbd `4.6.2` |
| `445/tcp` | NetBIOS-SSN – Samba smbd `4.6.2` |
| `3128/tcp` | HTTP proxy – Squid `4.10` |
| `3333/tcp` | HTTP – Apache httpd `2.4.41` (Ubuntu) |

**Finding and interpretation:** Nmap identified six open TCP ports exposing FTP, SSH, Samba, Squid proxy, and Apache HTTP services. These services represent the target's observable network attack surface. The web service on port `3333` was selected for further investigation because it hosted the Vulniversity application. Service-version information can help an assessor identify components that may require configuration review or patch verification; however, a version string alone does not prove that a service is vulnerable.

**[INSERT FIGURE 2 HERE – Nmap service scan and relevant terminal output.]**

<!-- ![Figure 2](images/figure-02.png) -->

### Step 3 – Enumerate web directories with Gobuster

After identifying the web service on port `3333`, I used Gobuster with the common directory wordlist to search for directories and paths on the web server.

**Command used:**

```bash
gobuster dir -u http://10.48.174.247:3333 -w /usr/share/wordlists/dirb/common.txt
```

The scan discovered several paths, including `/css`, `/fonts`, `/images`, `/internal`, `/js`, and `/server-status`.

**Finding and interpretation:** The `/internal/` directory was particularly relevant because it contained the file-upload page used in the next stage. Directory enumeration can reveal web resources that are not linked from the application's main page. Discovered paths should be reviewed carefully because their presence does not automatically mean that they are vulnerable.

**[INSERT FIGURE 3 HERE – Earlier Gobuster evidence showing directory enumeration.]**

<!-- ![Figure 3](images/figure-03.png) -->

**[INSERT FIGURE 4 HERE – Later terminal output showing the completed Gobuster scan and preparation of the PHP file.]**

<!-- ![Figure 4](images/figure-04.png) -->

### Step 4 – Inspect the upload page

I opened the `/internal/` page in the browser and found a simple file-upload form. I examined the page as part of the room's file-upload exercise. After selecting and submitting the file, the page displayed a success message.

**Finding and interpretation:** The page accepted the submitted file and returned a success message. This observation made it necessary to investigate how the application handled uploaded files and which file extensions were accepted. A success message confirms that the application processed the submission, but does not by itself establish where the file was stored or whether it could be executed.

**[INSERT FIGURE 5 HERE – The `/internal/` upload form before submission.]**

<!-- ![Figure 5](images/figure-05.png) -->

**[INSERT FIGURE 6 HERE – The upload page after submission, displaying “Success”.]**

<!-- ![Figure 6](images/figure-06.png) -->

### Step 5 – Inspect HTTP traffic using Burp Suite

I opened Burp Suite Community Edition and reviewed the proxy configuration and HTTP traffic during the upload exercise. The proxy listener was configured on `127.0.0.1:8080`.

**Finding and interpretation:** The proxy configuration demonstrated how browser requests can be routed through Burp Suite for inspection. Intercepting and reviewing HTTP requests is useful for understanding how an application handles submitted data, request parameters, and file-upload operations. The evidence for this step should show the relevant Burp Suite proxy configuration or captured request, rather than only the Burp Suite application window.

**[INSERT FIGURE 7 HERE – Burp Suite proxy configuration or captured upload request.]**

<!-- ![Figure 7](images/figure-07.png) -->

### Step 6 – Identify the accepted file extension

The TryHackMe task confirmed that the accepted extension for the next stage was `.phtml`.

**Finding and interpretation:** The `.phtml` extension is associated with PHP-related content. If a web server executes uploaded PHP-related files in an upload directory, insufficient file validation and unsafe storage configuration may create a risk of server-side code execution. Secure applications should validate file content and permitted extensions, store uploads outside executable web directories where possible, and prevent uploaded content from being interpreted as server-side code.

**[INSERT FIGURE 8 HERE – TryHackMe confirmation showing `.phtml` as the accepted file extension.]**

<!-- ![Figure 8](images/figure-08.png) -->

### Step 7 – Prepare the reverse-shell file and start Netcat

I opened the PHP reverse-shell file supplied by the room and checked its callback settings. The room instructions required the callback IP to be set to the AttackBox's `tun0` address and the file to be renamed as `php-reverse-shell.phtml`.

I then started a Netcat listener on port `1234` to wait for the incoming connection.

**Command used:**

```bash
nc -lvnp 1234
```

**Finding and interpretation:** The listener waited for a connection on the specified port. This step prepared the receiving side of the controlled reverse-shell exercise. A listener being active does not itself prove that a shell connection has been established; that must be verified by the incoming connection output in the next step.

**[INSERT FIGURE 9 HERE – PHP reverse-shell source showing the callback address and port settings.]**

<!-- ![Figure 9](images/figure-09.png) -->

### Step 8 – Confirm the incoming shell and inspect the target

After the file was uploaded and the listener was running, the Netcat terminal showed an incoming connection from `10.48.174.247`. I used the `whoami` command to identify the account associated with the shell.

**Command used:**

```bash
whoami
```

**Observed output:**

```text
www-data
```

**Finding and interpretation:** The incoming connection confirmed that the reverse-shell exercise worked. The `whoami` output identified the shell account as `www-data`, which is commonly used by web server processes. This is a limited service account and is **not** the root account. Therefore, this evidence demonstrates a shell connection but does not demonstrate successful privilege escalation to root.

**[INSERT FIGURE 10 HERE – Netcat connection from the target and `whoami` output showing `www-data`.]**

<!-- ![Figure 10](images/figure-10.png) -->

I then used basic navigation and listing commands to inspect the target's directories. The terminal output showed the system's root directory and the `/home` directory, which contained user directories named `bill` and `ubuntu`.

**Finding and interpretation:** Listing the home directory helped identify the user directory to inspect in the following step. Directory visibility does not imply that the shell has administrative privileges.

**[INSERT FIGURE 11 HERE – Listing of `/home` showing the `bill` and `ubuntu` directories.]**

<!-- ![Figure 11](images/figure-11.png) -->

### Step 9 – Locate and read the user flag

I inspected `/home/bill` and found a file named `user.txt`. I used the `cat` command to display its contents.

**Command used:**

```bash
cat /home/bill/user.txt
```

**User flag recorded during the lab:**

```text
8bd7992fbe8a6ad22a63361004cfcedb
```

**Finding and interpretation:** The command successfully displayed the contents of the user flag file. This confirms that the shell had sufficient permissions to read this particular file. It does not establish root access.

**[INSERT FIGURE 12 HERE – Terminal output showing `/home/bill/user.txt` and the retrieved user flag.]**

<!-- ![Figure 12](images/figure-12.png) -->

## 6. Results and Key Findings

The practical produced the following results:

1. The target was reachable from the TryHackMe AttackBox during the recorded session.
2. Nmap identified six open TCP ports: `21`, `22`, `139`, `445`, `3128`, and `3333`.
3. The target exposed FTP, SSH, Samba, Squid proxy, and Apache web services.
4. Apache HTTP Server `2.4.41` was identified on port `3333`.
5. Gobuster discovered several web paths, including `/internal/`.
6. The `/internal/` page contained a file-upload form and displayed a success message after submission.
7. The room identified `.phtml` as the accepted file extension for the next exercise stage.
8. Burp Suite Community Edition was used to review proxy configuration and HTTP traffic during the upload exercise.
9. Netcat received a reverse-shell connection from the target.
10. The shell account was identified as `www-data`, not `root`.
11. The user flag file was located at `/home/bill/user.txt` and its displayed value was recorded.

### Security implications

- **Exposed services:** Services that are not required should be disabled or restricted. Required services should be patched and securely configured.
- **Discoverable directories:** Sensitive or administrative paths should not rely on obscurity for protection. Access controls must be enforced server-side.
- **File-upload handling:** Applications should validate file type and content, apply size limits, store uploads safely, and prevent execution of uploaded files.
- **Web server privileges:** Web applications should run with least-privilege accounts. A web-service account such as `www-data` should not have unnecessary permissions over system files.
- **Privilege verification:** The obtained account must be checked explicitly. A successful reverse shell is not equivalent to root access.

## 7. Completion Status and Limitations

The report's recorded TryHackMe completion evidence indicates that the room reached 100% progress, with five tasks marked as completed and 104 points earned.

However, the terminal evidence documented in this report shows the reverse shell running as `www-data`. It does not show successful privilege escalation to root or a root flag. I have therefore not claimed root access.

**Important follow-up before resubmission:** The lecturer's Lab 5 feedback says that the main Lab 2 requirements also apply to Lab 5, and the Lab 2 feedback specifically states that obtaining root access is compulsory. Check the Lab 5 task instructions and your lecturer's expected scope. If root access is required for this submission, complete the relevant privilege-escalation task in the authorised TryHackMe room and add genuine evidence showing the command used, the resulting `whoami` output (`root`), and the root flag if the room requires it. Do not change the existing `www-data` result to `root` unless you have actually obtained and captured that evidence.

A further limitation is that some screenshots were captured during different deployments. Since TryHackMe can assign new private IP addresses after redeployment, the addresses may differ between figures. The report identifies the addresses from the later session and explains this difference.

**[INSERT FIGURE 13 HERE – TryHackMe Vulniversity room completion screen showing 100% progress, five completed tasks and 104 points.]**

<!-- ![Figure 13](images/figure-13.png) -->

## 8. Conclusion

This lab provided practical experience with the early stages of a vulnerability assessment and basic web application testing. I used Nmap to identify open ports and services, Gobuster to discover web directories, and Burp Suite to inspect HTTP traffic.

I also examined the file-upload feature and completed the documented reverse-shell exercise using the file supplied by TryHackMe and a Netcat listener. The incoming connection demonstrated how an insecure upload feature may create a path to remote command execution. I confirmed that the shell account was `www-data` and retrieved the user flag from `/home/bill/user.txt`.

The practical reinforced the importance of reconnaissance, evidence-based reporting, secure file-upload handling, least-privilege configuration, and verifying the actual access level obtained during a security assessment. The current evidence demonstrates a `www-data` shell; root access should only be reported if it is separately achieved and supported by evidence.

## 9. References

- TryHackMe. (n.d.). [Vulniversity room](https://tryhackme.com/room/vulniversity).
- Zul Azri, S. Z. M. (n.d.). [IKB21403-Lab5-Vulniversity GitHub repository](https://github.com/zukrinamunawwarah67/IKB21403-Lab5-Vulniversity).

---


## References

TryHackMe. (n.d.). *Vulniversity*. https://tryhackme.com/room/vulniversity

Zul Azri, S. Z. M. (n.d.). *IKB21403-Lab5-Vulniversity* [GitHub repository]. GitHub. https://github.com/zukrinamunawwarah67/IKB21403-Lab5-Vulniversity

---

**Note:** This lab was initially carried out on an earlier date, during which the target and attacker machines were assigned different IP addresses. After pausing the practical session, I accidentally terminated the lab machine. When I redeployed the room to continue and capture the remaining screenshots, new IP addresses were assigned. Therefore, some screenshots may show different IP addresses. All screenshots are taken from my own practical work on the TryHackMe Vulniversity room.
