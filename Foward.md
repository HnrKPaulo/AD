
Foward

- Platform: TryHackMe
- Difficulty: Medium
- Operating System: Windows / Active Directory

Objective

The objective was to compromise the Active Directory environment, identify an attack path from the provided user credentials, escalate privileges, and ultimately obtain administrative access to the Domain Controller.

---

Attack Path

Service Enumeration -> SMB User Enumeration -> LDAP Reconnaissance -> RDP Access -> KeePass Database Discovery -> Credential Recovery -> Password Reuse -> Authentication as r.williams -> BloodHound Enumeration -> 'AddAllowedToAct' Permission -> Resource-Based Constrained Delegation(RBCD) > Kerberos S4U Abuse -> Administrator Impersonation -> SYSTEM Access on the Domain Controller.

---

Methodology

1. Initial Enumeration
2. Initial Access & Credential Discovery
3. Privilege Escalation
4. Lessons Learned
5. Final Thoughts

---

1. Initial Enumeration

Port Enumeration

sudo nmap --top-ports 1000 $target -v

	53/tcp   open  domain
	88/tcp   open  kerberos-sec
	135/tcp  open  msrpc
	139/tcp  open  netbios-ssn
	389/tcp  open  ldap
	445/tcp  open  microsoft-ds
	464/tcp  open  kpasswd5
	593/tcp  open  http-rpc-epmap
	636/tcp  open  ldapssl
	3268/tcp open  globalcatLDAP
	3269/tcp open  globalcatLDAPssl
	3389/tcp open  ms-wbt-server

The combination of LDAP, Kerberos, SMB and Global Catalog indicates that the target is a Domain Controller in a Active Directory environment.

---

SMB

I enumerated the available SMB shares and did not identify a direct attack vector.
I also used nxc smb to enumerate domain users and saved the discovered usernames for further enumeration.

LDAP

LDAP enumeration provided several important pieces of information about the Active Directory environment.

- Domain: ctf.local
- Domain Controller: DC01

I added the domain and hostname information to /etc/hosts to facilitate subsequent interactions with the AD services.

- User: j.smith
	- Groups:
		- AppLocker-Restricted
		- Remote Desktop Users

---

2. Initial Access & Lateral Movement

RDP

Using the credentials provided by the room, I was able to establish a RDP session as 'j.smith'
Once inside the Windows environment, I performed local enumeration of the user's profile and available directories.

- tree /F

I discovered the 'Database.kdbx' file under 'j.smith' Documents directory.
I was unfamiliar with the .kdbx file format. Further research identified it as a KeePass password database.
The database was accessible using KeePass2 and contained credentials for another domain user 't.jones.'

Credential Reuse

I tested the recovered credentials against other accounts in the environment since t.jones account did not provide a useful path foward.
I identified other user 'r.williams' that just like 't.jones' was associated with Help Desk, and belonged to the sysadmin group.
Testing the recovered password against r.williams revealed that the same password had been reused.

--- 

'r.williams' Enumeration

After obtaining a session as 'r.williams', I inspected his profile and discovered 'Automation-Notice.txt' in his Desktop. The file indicated that a background automation process handled ticket processing and service-account maintenance for the Help Desk system. It also indicated that the automation periodically stored temporary working files under 'C:\Windows\Temp'.

I investigated this directory and discovered files related to the Help Desk automation, including 'HelpDesk-Auth.b64' and another file that could not be read due to insufficient permissions

The Base64-Encoded file did not provide useful readable information after decoding.
At this point, manual enumeration had not revealed a clear privilege-escalation path, so I moved to BloodHound to analyze the relationships and permissions within the Active Directory environment.

---

3. Privilege Escalation

BloodHound

BloodHound provided the information that 'r.williams' had 'AddAllowedToAct' permission over the Domain Controller.
This permission can be abused to configure Resource-Based-Constrained-Delegation (RBCD).
The attack path identified by BloodHound allowed me to use 'r.williams' privileges to create a new computer account that I named 'HACKED$', and configure the Domain Controller to trust this computer for delegation.

RBCD

After configuring the delegation, the next step was to abuse the Kerberos S4U2Self and S4U2Proxy extensions to obtain a service ticket while impersonating the Administrator account.

The resulting Kerberos ticket was exported and used for authentication without requiring the Administrator's password.

Finally, smbexec.py was used with the obtained service ticket to authenticate to the Domain Controller over SMB and obtain a SYSTEM shell.

The room's flag was located on the Administrator's Desktop.

---

4. Lessons Learned

- Credentials recovered from one account should not automatically be assumed to be unique.
- **Password reuse** between domain accounts can turn a low-privileged credential into access to a more privileged account.
- Service accounts deserve particular attention because they may have elevated permissions or be associated with Kerberos SPNs.

### Active Directory Attack Paths

One of the most important lessons from this machine was the difference between **individual permissions and attack paths**.

Although `r.williams` was not a Domain Administrator, BloodHound revealed that his permissions allowed an attacker to establish an RBCD relationship with the Domain Controller.

This demonstrated that:

> A user does not need to be a member of a highly privileged group to have a path to administrative access.

### Kerberos

This room also helped reinforce the distinction between:

- **TGT (Ticket Granting Ticket)** — used to request service tickets.
- **TGS (Ticket Granting Service ticket)** — used to authenticate to a specific Kerberos service.
- **S4U2Self / S4U2Proxy** — Kerberos extensions that can be abused in delegation attacks such as RBCD.

### Automated Enumeration

Manual enumeration was valuable for understanding the environment and identifying individual clues. However, BloodHound provided a much broader view of the relationships and permissions within Active Directory.

This demonstrated the importance of combining **manual enumeration with automated relationship analysis**, rather than relying exclusively on either approach.



---

5.  Final Thoughts

This machine was particularly useful for understanding why Active Directory environments can initially feel significantly more complex than standalone Windows or Linux machines.

The initial enumeration produced a large amount of information, but individual findings did not immediately reveal the complete attack path. The attack required correlating information from multiple sources, including SMB, LDAP, Windows file-system enumeration, credential reuse and Active Directory permissions.

The most important takeaway was that successful Active Directory attacks often depend less on finding a single vulnerable service and more on identifying **relationships and trust between accounts, computers and services**.

In this case, the progression from a low-privileged user to `r.williams`, followed by the discovery of the `AddAllowedToAct` permission and exploitation of RBCD, demonstrated how seemingly limited privileges can ultimately lead to full administrative compromise of a Domain Controller.