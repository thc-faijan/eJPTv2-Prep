# 📜 SMB Enumeration

SMB, which stands for "**Server Message Block**," is a way computers talk and share stuff, like files and printers, on a network. It's like a language they use to understand each other. Imagine it as a system that helps computers in an office share documents with each other easily. Just like passing notes between friends, SMB lets computers pass files and info back and forth, so everyone can work together and access the same stuff on the network. The default port for <mark style="background-color:yellow;">**SMB (Server Message Block) is TCP port 445**</mark>. This is the port used for communication between computers sharing files and resources on a network using the SMB protocol.

## SMB: Windows Discover & Mount

In this section, the focus was on SMB (Server Message Block) and its protocol (port 445). The content covered how to detect SMB on a Windows system and provided a general example of SMB usage. Below are the commands that can aid in identifying SMB services on any Windows system:

To identify SMB services using Nmap, you can use the following command:&#x20;

```bash
nmap -p 445 <target_IP>
```

To check if the target system supports SMB version 1 using Nmap, you can use the following command:&#x20;

```bash
nmap --script smb-vuln-ms17-010 -p 445 <target_IP>
```

```bash
nmap -p 445 --script smb-protocols <target_IP>
```

Other Nmap Flags which can help: `-sV` `-p-` `-A` `-T4`

Remove / Delete SMB Drive from your computer:&#x20;

```bash
net use * /delete
```

Add / Access SMB Drive from your computer:&#x20;

```bash
net use <your_drive_letter> \\\\<smb_server_ip\\drive$> <password>/user:<username>
net use z: \\\\10.17.3.2\\C$ this-is-my-pass/user:admin
```

## SMB: Nmap Enumeration Scripts

Nmap Scripts to enumerate the running SMB and Samba services.

* **smb-protocols**: Attempts to list the supported protocols and dialects of a SMB server. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-protocols.html)

{% code fullWidth="false" %}

```bash
nmap -p445 --script smb-protocols <target>
```

{% endcode %}

* **smb-security-mode**: Returns information about the SMB security level determined by SMB. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-security-mode.html)

```bash
nmap --script smb-security-mode.nse -p445 <target>
```

* **smb-enum-sessions**: Enumerates the users logged into a system either locally or through an SMB share. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-sessions.html)

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-sessions.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

{% code overflow="wrap" %}

```bash
nmap --script smb-enum-sessions.nse -p445 <target>
```

{% endcode %}

* **smb-enum-shares:** Attempts to list shares using the *`srvsvc.NetShareEnumAll`* MSRPC function and retrieve more information about them using *`srvsvc.NetShareGetInfo`*. If access to those functions is denied, a list of common share names are checked. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-shares.html)

{% code overflow="wrap" %}

```bash
nmap --script smb-enum-shares.nse -p445 <target>
```

{% endcode %}

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-shares.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-shares.nse,smb-ls --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

* **smb-enum-users**: Attempts to enumerate the users on a remote Windows system, with as much information as possible, through two different techniques (*both over MSRPC, which uses port 445 or 139; see smb.lua*). The goal of this script is to discover all user accounts that exist on a remote system. This can be helpful for administration, by seeing who has an account on a server, or for penetration testing or network footprinting, by determining which accounts exist on a system. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-users.html)

{% code overflow="wrap" %}

```bash
nmap --script smb-enum-users.nse -p445 <target> 
```

{% endcode %}

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-users.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

* **smb-server-stats**: Attempts to grab the server's statistics over SMB and MSRPC, which uses TCP ports 445 or 139. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-server-stats.html)

```bash
nmap --script smb-server-stats.nse -p445 <target>
```

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-server-stats.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

* **smb-enum-domains**: Attempts to enumerate domains on a system, along with their policies. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-domains.html)

```bash
nmap --script smb-enum-domains.nse -p445 <target>
```

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-domains.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

* **smb-enum-groups**: Obtains a list of groups from the remote Windows system, as well as a list of the group's users. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-groups.html)

```bash
nmap --script smb-enum-users.nse -p445 <target>
```

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-users.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

* **smb-enum-services**: Retrieves the list of services running on a remote Windows system. Each service attribute contains service name, display name and service status of each service. - [Nmap Doc Page.](https://nmap.org/nsedoc/scripts/smb-enum-services.html)

```bash
nmap --script smb-enum-services.nse -p445 <target>
```

{% code overflow="wrap" %}

```bash
nmap -p445 --script smb-enum-services.nse --script-args smbusername=administrator,smbpassword=smbserver_771 <target>
```

{% endcode %}

### **Knowledge Center:**

A "**`null session`**" in SMB networking is an unauthenticated connection allowing access to resources without credentials. Historically for tasks like resource enumeration, it's now a security risk, potentially granting unauthorized entry to sensitive data and system resources if not managed properly.

## SMB: SMBMap

[**`Smbmap`**](https://github.com/ShawnDEvans/smbmap) is a tool designed to enumerate shared resources on a network through the SMB (Server Message Block) protocol. It allows penetration testers to identify accessible shares, enumerate permissions, and read or write files on shared directories, aiding in the discovery of potential security issues in SMB implementations.

***

* This command uses "`smbmap`" to list accessible shares on the specified target using a ***null session*** (guest access) without a password and specifying a comma as a delimiter for domain enumeration.

{% code overflow="wrap" %}

```bash
smbmap -u guest -p"" -d, -H <target>
```

{% endcode %}

* This command uses "`smbmap`" to enumerate shares on the indicated target, employing the "administrator" username and "smbserver\_771" password for authentication, while using a comma as a domain delimiter.

```bash
smbmap -u administrator -p"smbserver_771" -d, -H <target>
```

* This command employs "`smbmap`" to execute the 'ipconfig' command on the specified target using the "administrator" username and "smbserver\_771" password for authentication, aiming to gather network configuration information.

```bash
smbmap -H <target> -u administrator -p"smbserver_771" -x 'ipconfig’
```

* This command utilizes "`smbmap`" to list shares on the provided target, authenticating as "administrator" with the password "smbserver\_771" and displaying share information.

```bash
smbmap -H <target> -u administrator -p"smbserver_771" -L
```

* This command employs "`smbmap`" to access the 'C$' administrative share on the specified target, using "administrator" as the username and "smbserver\_771" as the password for authentication.

```bash
smbmap -H <target> -u administrator -p"smbserver_771" -r 'C$’
```

* This command uses "`smbmap`" to upload the 'backdoor' file from '/root' to the 'C$\backdoor' directory on the specified target, authenticating as "administrator" with the password "smbserver\_771".

{% code overflow="wrap" %}

```bash
smbmap -H <target> -u administrator -p"smbserver_771" --upload '/root/backdoor' 'C$\backdoor’
```

{% endcode %}

* This command employs "smbmap" to download the 'flag.txt' file from the 'C$' share on the given target, using "administrator" as the username and "smbserver\_771" as the password for authentication.

```bash
smbmap -H <target> -u administrator -p"smbserver_771" --download 'C$\flag.txt’
```

## SMB: Samba

Samba is an open-source software suite that provides seamless file and print services to SMB/CIFS clients, enabling interoperability between Unix/Linux servers and Windows-based clients. It allows Unix/Linux systems to share files, printers, and other services with Windows systems, facilitating cross-platform network communication and resource sharing. we will explore SMB on Linux systems, also known as Samba (utilizing Port No. 139 & 445). Through the utilization of various tools and scripts, we will conduct Samba discovery and enumeration on Linux systems. The tools and scripts used are outlined below.

### RPC-Client tool for Samba Enumeration

RPC **(Remote Procedure Call)** is a protocol that lets **programs on different computers communicate and request services from each other over a network**. It allows remote execution of functions and procedures as if they were local. The most common **port for RPC is 135**, and additional ports are dynamically allocated for specific services.

[**`Rpcclient`**](https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html): is a command to interact with Windows RPC (Remote Procedure Call) services for various administrative tasks and network information gathering.

* This command is used to connect to the specified target's RPC services without providing a username or password, using anonymous authentication.

```bash
rpcclient -U "" -N <target>
```

* This command is used to retrieve basic information about the remote server's operating system and version using the RPC protocol.

```bash
rpcclient $> srvinfo
```

* This command is used to list user accounts from the domain using the RPC protocol.

```bash
rpcclient $> enumdomusers
```

* This command is used to retrieve information about a specific user's SID (Security Identifier) and related attributes using the RPC protocol.

```bash
rpcclient $> lookupnames <user_name>
```

* This command is used to enumerate domain groups on a remote system using the RPC protocol.

```bash
rcpcliet $> enumdomgroups
```

### Enum4linux tool for Samba Enumeration

[**`enum4linux`** ](https://github.com/CiscoCXSecurity/enum4linux)is a Linux tool for gathering information from Windows systems via the SMB protocol. It extracts details such as user accounts, group memberships, shared resources, and more from the target, which aids in network reconnaissance and vulnerability assessment during penetration testing.

***

* This command is used to perform a comprehensive enumeration of information from the specified target's SMB services, revealing details about users, shares, and more.

```bash
enum4linux -o <target>
```

* This command is used to enumerate user and group information from the specified target in a Windows network using SMB and NetBIOS.

```bash
enum4linux -U <target>
```

* This command is used to perform a complete enumeration of information from the specified target using the SMB protocol, focusing on gathering user and group information.

```bash
enum4linux -S <target>
```

* This command is used to enumerate group memberships from the specified target using the SMB protocol.

```bash
enum4linux -G <target>
```

* This command is used to retrieve information about the specified target's users, shares, and other details using the SMB protocol.

```bash
enum4linux -i <target>
```

### Smbclient tool for Samba Enumeration

[**`Smbclient`**](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) is a command-line tool for accessing and interacting with shared resources on SMB/CIFS servers. It allows users to list, download, upload, and manage files on remote Windows or Samba shares, providing a way to perform basic file operations and explore shared directories over the network.

* This command is used to list available shares on the specified target without providing a password, using anonymous authentication.

```bash
smbclient -L <target> -N
```

* This command is used to access the "Public" share on the specified target without providing a password, using anonymous authentication.

```bash
smbclient //<target>/Public -N
```

* These commands are used within an interactive SMB session (smbclient) for: displaying help, listing files and directories, changing directories, and retrieving files:

```bash
smb: \> help
```

```bash
smb: \> ls
```

```bash
smb: \> cd
```

```bash
smb: \> get
```

### Msfconsole tool for Samba Enumeration

[**`Msfconsole`**](https://docs.rapid7.com/metasploit/msf-overview/) is the main command-line interface for the Metasploit Framework, a comprehensive penetration testing tool. It allows users to launch exploits, manage payloads, run auxiliary modules, and conduct various security assessments, offering a powerful environment for discovering and exploiting vulnerabilities in target systems.

* `auxiliary/scanner/smb/smb_version`: is used to select the SMB version scanner module for identifying SMB protocol versions on a target network.
* `auxiliary/scanner/smb/smb2`: is used to perform SMB version 2 scanning for vulnerabilities and information gathering.
* `auxiliary/scanner/smb/smb_enumshares`: it is use to perform SMB share enumeration for network analysis.

### Nmblookup tool for Samba Enumeration

[**`nmblookup`**](https://www.samba.org/samba/docs/current/man-html/nmblookup.1.html) is a command-line tool used to perform NetBIOS name lookups over the SMB protocol. It helps identify the IP address associated with a NetBIOS name, which can be useful for network reconnaissance and discovering machines in a local network environment.

```bash
nmblookup -A <target>
```

* This command is used to perform a NetBIOS lookup for the specified target, providing information about its NetBIOS name and associated IP address.

## SMB: SMB Dictionary Attack

**SMB Dictionary Attack** is a method used to guess credentials for SMB (Server Message Block) services by systematically trying a list of usernames and passwords. Attackers use tools to automate the process of attempting different username-password combinations to gain unauthorized access to shared resources or administrative functions on a target system.

* In `msfconsole`, you can use the `smb_login` auxiliary module to test SMB credentials and attempt to log in to target systems.

```bash
use auxiliary/scanner/smb/smb_login 
```

* The following command uses Hydra to perform a brute-force attack on the SMB service of the target using the username **"admin"** and the **rockyou.txt** wordlist for password guessing.

```bash
hydra -l admin -P /usr/share/wordlists/rockyou.txt <target> smb
```

In `msfconsole`, the `pipe_auditor` auxiliary module is employed to perform SMB named pipe security assessments on a target network.

```bash
use auxiliary/scanner/smb/pipe_auditor
```

> In SMB, **pipes** are virtual communication channels between computers. They allow programs on different machines to exchange messages and share information. Think of them as **"secret tunnels"** for sending data and commands across the network, enabling computers to work together and share resources like files or instructions.

