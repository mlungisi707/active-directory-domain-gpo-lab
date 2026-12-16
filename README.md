<div align="center">

![header](https://capsule-render.vercel.app/api?type=waving&color=0:10B981,100:064E3B&height=230&section=header&text=Active%20Directory%20Domain%20Lab&fontSize=44&fontColor=ffffff&desc=DNS%20%7C%20OUs%20%7C%20Domain%20Join%20%7C%20Group%20Policy%20%7C%20Fault%20Tests&descSize=18&descAlignY=65)

![Windows Server](https://img.shields.io/badge/Windows%20Server-2025-0078D4?style=for-the-badge&logo=windows&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-Workstation%20Pro-607078?style=for-the-badge&logo=vmware&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows%2011-Enterprise%20LTSC%202024-005A9E?style=for-the-badge&logo=windows11&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-lab.local-10B981?style=for-the-badge)
![Roles](https://img.shields.io/badge/Roles-AD%20DS%20%2B%20DNS-064E3B?style=for-the-badge)
![Policy](https://img.shields.io/badge/Policy-GPO%20linked%20to%20OU-6A1B9A?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-Before%20%2F%20After%20%2B%20Fault%20Tests-F57C00?style=for-the-badge)

**A Windows Server 2025 domain built from nothing and proven with tests.**
Every step has a before view, an after view and a test from a real domain client.

</div>

---

## 01 · 🧭 Network design
![NETWORK DESIGN](https://img.shields.io/badge/NETWORK_DESIGN-10B981?style=for-the-badge)

One domain controller and one Windows 11 client share an isolated VMware LAN segment called `AD-LAB`. There is no router, no gateway and no DHCP. Both machines use fixed addresses, and both use the domain controller as their only DNS server.

```
        DC01  Windows Server 2025                WIN-CLIENT  Windows 11 Enterprise LTSC
        192.168.50.10/24  (Ethernet0)             192.168.50.20/24  (Ethernet0)
        DNS = 192.168.50.10 (itself)              DNS = 192.168.50.10
              |                                          |
              +--------- VMware LAN segment "AD-LAB" ----+
                         no gateway, no internet

        DC01 adapter 2 (NAT, Ethernet1) is disabled inside Windows on purpose.
```

| Device | Adapter | Address | DNS | Role |
|---|---|---|---|---|
| DC01 | Adapter 1, LAN segment `AD-LAB` (Ethernet0) | 192.168.50.10/24, no gateway | 192.168.50.10 | Domain controller, DNS server, global catalog |
| DC01 | Adapter 2, NAT (Ethernet1) | disabled in Windows | - | Not used, no internet on purpose |
| WIN-CLIENT | LAN segment `AD-LAB` (Ethernet0) | 192.168.50.20/24, no gateway | 192.168.50.10 | Domain member, test client |

| Name | Value |
|---|---|
| DNS domain name | `lab.local` |
| NetBIOS name | `LAB` |
| Forest and domain level | Windows Server 2025 |
| Domain controllers | 1 (`DC01`) |

---

## 02 · 🖥️ Building the domain controller
![DC BUILD](https://img.shields.io/badge/DOMAIN_CONTROLLER-0A66C2?style=for-the-badge)

DC01 is prepared first: it moves from a Bridged adapter to the isolated LAN segment, gets a fixed address and uses itself as DNS. Then the AD DS and DNS roles are installed in Server Manager and the server is promoted with the wizard **Add a new forest**. The wizard settings were: root domain `lab.local`, forest and domain level Windows Server 2025, DNS server and Global Catalog ticked, the Directory Services Restore Mode (DSRM) password set (not shown here) and the default database paths.

<p align="center">
<img src="images/01-vmware-adapter-before.png" width="900"><br>
<em>Figure 01 - DC01 VMware settings before the change: the network adapter is Bridged.</em>
</p>

<p align="center">
<img src="images/02-vmware-lan-segment.png" width="900"><br>
<em>Figure 02 - The adapter is changed to the LAN segment AD-LAB.</em>
</p>

<p align="center">
<img src="images/03-dc01-network-before.png" width="900"><br>
<em>Figure 03 - DC01 before: computer name DC01 and a 169.254 address, so no address was assigned.</em>
</p>

<p align="center">
<img src="images/04-dc01-network-after.png" width="900"><br>
<em>Figure 04 - DC01 after: 192.168.50.10 set manually, DNS pointing to itself, 3 GB RAM, still in WORKGROUP.</em>
</p>

<p align="center">
<img src="images/05-roles-before.png" width="900"><br>
<em>Figure 05 - Server Manager before: no roles installed.</em>
</p>

<p align="center">
<img src="images/06-roles-installed.png" width="900"><br>
<em>Figure 06 - Role installation succeeded.</em>
</p>

<p align="center">
<img src="images/07-forest-wizard-script.png" width="900"><br>
<em>Figure 07 - The wizard "Add a new forest" and its script, which calls Install-ADDSForest.</em>
</p>

<p align="center">
<img src="images/08-domain-in-server-manager.png" width="900"><br>
<em>Figure 08 - Server Manager, Local Server: the domain is now lab.local.</em>
</p>

---

## 03 · 🌐 DNS: how clients find the domain
![DNS](https://img.shields.io/badge/DNS_ZONES_AND_RECORDS-2E7D32?style=for-the-badge)

Active Directory depends on DNS. A client does not know where the domain controller is. It asks DNS for an **A record** (name to address) and for **SRV records** (service to server and port). The wizard created both zones, and both are stored inside Active Directory (Active Directory-Integrated).

| Zone or record | What was seen | What it does |
|---|---|---|
| `lab.local` | Active Directory-Integrated Primary, Running | The domain zone |
| `_msdcs.lab.local` | Active Directory-Integrated Primary, Running | Holds the records used to find domain controllers |
| A `dc01` | 192.168.50.10 | Name to address for the domain controller |
| NS and SOA | `dc01.lab.local.` | DC01 is the name server and the authority for the zone |
| SRV `_kerberos._tcp.dc._msdcs` | priority 0, weight 100, port 88, `dc01.lab.local.` | Where to log in (Kerberos) |
| SRV `_ldap._tcp.dc._msdcs` | priority 0, weight 100, port 389, `dc01.lab.local.` | Where to search the directory (LDAP) |
| Reverse lookup zone | none for 192.168.50.0/24 | Not needed for the domain to work (checked in DNS Manager, no figure) |

<p align="center">
<img src="images/09-dns-zones.png" width="900"><br>
<em>Figure 09 - DNS Manager, Forward Lookup Zones: _msdcs.lab.local and lab.local, both Active Directory-Integrated Primary, Running, DNSSEC Not Signed.</em>
</p>

<p align="center">
<img src="images/10-dns-a-record.png" width="900"><br>
<em>Figure 10 - Zone lab.local: SOA and NS records for dc01.lab.local and A records for the zone and for dc01, both 192.168.50.10.</em>
</p>

<p align="center">
<img src="images/11-dns-srv-records.png" width="900"><br>
<em>Figure 11 - Zone _msdcs.lab.local, folder dc, folder _tcp: SRV records _kerberos [0][100][88] and _ldap [0][100][389], both pointing to dc01.lab.local.</em>
</p>

<p align="center">
<img src="images/12-dns-resolve-commands.png" width="900"><br>
<em>Figure 12 - Resolve-DnsName: the A record of dc01.lab.local is 192.168.50.10, and the SRV record _ldap._tcp.dc._msdcs.lab.local answers priority 0, weight 100, port 389, target dc01.lab.local.</em>
</p>

How to read the SRV data `[0][100][389]`: priority, weight, port. The first answer also shows an AAAA line that starts with `fe80::`. This is the IPv6 link-local address Windows gives itself. It is not part of the design.

---

## 04 · 🗂️ OUs, users and groups
![STRUCTURE](https://img.shields.io/badge/OUS_USERS_AND_GROUPS-F57C00?style=for-the-badge)

An Organizational Unit (OU) is a folder inside the domain. It organises objects and it is the place where Group Policy is linked. A group is a list of accounts that is used to give permissions. Everything here was created in Active Directory Users and Computers.

| Object | Name | Where | Notes |
|---|---|---|---|
| OU | `IT` | `lab.local` | Protect from accidental deletion left ticked |
| OU | `Sales` | `lab.local` | Same |
| OU | `Workstations` | `lab.local` | Holds the client computer account |
| User | Thabo Ndlovu, logon name `thabo` | OU `IT` | Lab-only password, not in this repo |
| User | Lerato Khumalo, logon name `lerato` | OU `Sales` | Lab-only password, not in this repo |
| Group | `GG-IT` (global, security) | OU `IT` | Member: `thabo` |
| Group | `GG-Sales` (global, security) | OU `Sales` | Member: `lerato` |

Two password options were chosen for the lab only: "User must change password at next logon" was **unticked** so the client login needs no extra screen, and "Password never expires" was **ticked** so the lab accounts keep working. In a real company the first is normally ticked for every new user, and the second is mostly used for service accounts.

<p align="center">
<img src="images/13-aduc-before.png" width="900"><br>
<em>Figure 13 - Active Directory Users and Computers before: only the default containers (Builtin, Computers, Domain Controllers, ForeignSecurityPrincipals, Managed Service Accounts, Users).</em>
</p>

<p align="center">
<img src="images/14-group-members.png" width="900"><br>
<em>Figure 14 - Get-ADGroupMember: GG-IT has Thabo Ndlovu (OU=IT) and GG-Sales has Lerato Khumalo (OU=Sales).</em>
</p>

How to read `CN=Thabo Ndlovu,OU=IT,DC=lab,DC=local`: read it from right to left. `DC=local` and `DC=lab` are the domain `lab.local`, `OU=IT` is the OU and `CN=Thabo Ndlovu` is the user. It is the full address of the object in the directory.

---

## 05 · 💻 Joining the Windows 11 client
![CLIENT JOIN](https://img.shields.io/badge/DOMAIN_JOIN-6A1B9A?style=for-the-badge)

Before the join, WIN-CLIENT is tested from the outside: can it find the domain through DNS, and can it reach the LDAP port on DC01. Then it is joined with the System Properties window (`sysdm.cpl`), restarted, and its computer account is moved from the default `Computers` container to the `Workstations` OU. The last test is a login as a domain user.

<p align="center">
<img src="images/15-client-before-join.png" width="900"><br>
<em>Figure 15 - WIN-CLIENT before the join: lab.local resolves to 192.168.50.10, TCP port 389 on DC01 succeeds from 192.168.50.20, and the domain shows WORKGROUP.</em>
</p>

<p align="center">
<img src="images/16-client-joined.png" width="900"><br>
<em>Figure 16 - The join: "Welcome to the lab.local domain", computer name WIN-CLIENT.</em>
</p>

<p align="center">
<img src="images/17-computer-in-workstation.png" width="900"><br>
<em>Figure 17 - Active Directory Users and Computers: the computer account WIN-CLIENT sits in the Workstations OU, and the default Computers container shows no expand arrow.</em>
</p>

<p align="center">
<img src="images/18-domain-user-login.png" width="900"><br>
<em>Figure 18 - Logged in as lab\thabo: whoami shows lab\thabo, the domain is lab.local and the logon server is \\DC01.</em>
</p>

---

## 06 · 📜 Group Policy
![GROUP POLICY](https://img.shields.io/badge/GROUP_POLICY-C62828?style=for-the-badge)

A Group Policy Object (GPO) is a bundle of settings stored on the domain controller. Linking it to an OU gives the settings to every user or computer in that OU. One GPO was created and linked to the `IT` OU, then checked with `gpresult` on the client. Lerato is in `Sales`, so she is the control user.

| Item | Value |
|---|---|
| GPO name | `IT-Restrict-ControlPanel` |
| Created and linked | Group Policy Management, right-click OU `IT`, "Create a GPO in this domain, and Link it here" |
| Setting | User Configuration, Policies, Administrative Templates, Control Panel, "Prohibit access to Control Panel and PC settings" = Enabled |
| Should apply to | `thabo` (OU `IT`) |
| Should not apply to | `lerato` (OU `Sales`) |
| Client refresh | `gpupdate /force`, then `gpresult /r /scope user` |

<p align="center">
<img src="images/19-gpresult-thabo.png" width="900"><br>
<em>Figure 19 - gpresult for LAB\thabo: user object CN=Thabo Ndlovu,OU=IT, policy applied from DC01.lab.local, applied GPO IT-Restrict-ControlPanel, member of GG-IT.</em>
</p>

<p align="center">
<img src="images/20-gpresult-lerato.png" width="900"><br>
<em>Figure 20 - gpresult for LAB\Lerato: user object in OU=Sales, applied Group Policy Objects shows N/A, member of GG-Sales.</em>
</p>

With the policy on, Settings did not open for Thabo and Windows showed no message, so this result is not a figure. Figure 19 does not list the Default Domain Policy. This is probably because it has no user settings, but that was not checked.

---

## 07 · 🧯 Fault tests
![FAULT TESTS](https://img.shields.io/badge/FAULT_TESTS-00838F?style=for-the-badge)

Five faults were created on purpose. Each test shows the same five steps: it works, it is broken, the symptom appears, it is fixed, it works again. Faults 1, 4 and 5 are broken and fixed from PowerShell. Faults 2 and 3 are broken and fixed on DC01 in Active Directory Users and Computers. Fault 4 is broken in DNS Manager.

| Fault | Break | Symptom | Fix | Figure |
|---|---|---|---|---|
| 1. Client points to the wrong DNS server | DNS set to 192.168.50.99 | `Resolve-DnsName` times out, `nltest /dsgetdc /force` gives 1355 `ERROR_NO_SUCH_DOMAIN` | DNS set back to 192.168.50.10 | 21 |
| 2. Broken computer trust | Reset Account on `WIN-CLIENT` in DC01 | `nltest /sc_verify` gives 86 `ERROR_INVALID_PASSWORD` | `Test-ComputerSecureChannel -Repair` | 22 |
| 3. User account disabled | Disable Account on Lerato in DC01 | `runas` fails with error 1327 | Enable Account | 23 |
| 4. SRV record missing | `_ldap` record deleted in DNS Manager | SRV lookup says "DNS name does not exist" | `nltest /dsregdns` on DC01 | 24 |
| 5. Netlogon service stopped | `Stop-Service netlogon` on WIN-CLIENT | `nltest /sc_verify` fails with 1717 `RPC_S_UNKNOWN_IF` | `Start-Service netlogon` | 25 |

<p align="center">
<img src="images/21-fault1-wrong-dns.png" width="900"><br>
<em>Figure 21 - Fault 1: lab.local resolves, the DNS server is changed to 192.168.50.99, Resolve-DnsName times out and nltest /force shows status 1355, then DNS is set back and nltest finds DC01 again.</em>
</p>

<p align="center">
<img src="images/22-fault2-broken-trust.png" width="900"><br>
<em>Figure 22 - Fault 2: after the account reset, nltest /sc_verify shows 86 ERROR_INVALID_PASSWORD. After Test-ComputerSecureChannel -Repair, nltest shows NERR_Success.</em>
</p>

<p align="center">
<img src="images/23-fault3-disabled-account.png" width="900"><br>
<em>Figure 23 - Fault 3: runas as lab\lerato works, fails with error 1327 while the account is disabled, and works again after Enable Account (the window title reads cmd running as lab\lerato).</em>
</p>

<p align="center">
<img src="images/24-fault4-missing-srv.png" width="900"><br>
<em>Figure 24 - Fault 4: the _ldap SRV record resolves, then fails with "DNS name does not exist" after it is deleted, and resolves again after nltest /dsregdns on DC01. Note that nltest /dsgetdc /force still finds DC01 while the record is missing.</em>
</p>

<p align="center">
<img src="images/25-fault5-netlogon-stopped.png" width="900"><br>
<em>Figure 25 - Fault 5: nltest /sc_verify shows NERR_Success, Netlogon is stopped on WIN-CLIENT, nltest fails with 1717 RPC_S_UNKNOWN_IF, then Netlogon is started and nltest shows NERR_Success again.</em>
</p>

Fault 5 was also tried by stopping Netlogon on DC01 from the client with `sc.exe \\DC01 stop netlogon`. The symptom was the same 1717, and it recovered after the service was started and `nltest /sc_reset:lab.local` was run. That run is not a figure.

---

## 08 · ⚠️ Lab limits
![LAB LIMITS](https://img.shields.io/badge/LAB_LIMITS-F9A825?style=for-the-badge&labelColor=F9A825)

This is a small lab on one laptop. These are the limits seen, and what was done about each one.

| Area | What was seen | Evidence | What was done |
|---|---|---|---|
| Domain controllers | One domain controller only, so there is no replication and no failover | Figures 08 and 18 | Not tested, not claimed |
| Licences | Both operating systems are evaluation versions. The client desktop shows "Windows License valid for 90 days". | Seen on the desktop, no figure | Lab only, can be rebuilt |
| Internet | No gateway on the LAN segment, DC01 NAT adapter disabled | Figure 04 and the design | No updates or internet tests |
| Snapshots | VMware snapshots were taken as restore points | - | A snapshot is not a backup |
| Passwords | Lab-only passwords. "Password never expires" ticked, "must change at next logon" unticked | Section 04 | Real systems use the opposite |
| Group Policy | One user setting only. No gpresult before the policy for Thabo, so Lerato is the control user. The blocked Settings result was not captured. | Figures 19 and 20 | Stated here, not claimed |
| Clock and Kerberos | A 10 minute clock skew did not stop ticket requests. The fault was not reproduced and was dropped. | No figure | Not claimed |
| Reverse DNS | No reverse zone exists | Section 03 | Not needed for the lab |
| IPv6 | A link-local `fe80::` address appears in Resolve-DnsName output | Figure 12 | Not part of the design |
| RAM | The client was installed with 4 GB, then both machines were lowered to fit an 8 GB laptop (DC01 2 GB, WIN-CLIENT 3 GB) | - | Both ran, with some lag |
| Not tested | FSMO roles, replication, sites, DHCP, a second domain controller | - | Not claimed |

---

## 09 · 🛠️ Troubleshooting matrix
![TROUBLESHOOTING](https://img.shields.io/badge/TROUBLESHOOTING-AD1457?style=for-the-badge)

These are real problems met while building the lab.

| Symptom | Cause | Fix or check |
|---|---|---|
| OU shown as `Workstation` | Typing slip, the "s" was missing | Select it, press F2, rename to `Workstations` |
| `nslookup` prints "DNS request timed out" and "Server: UnKnown" but the answer is correct | Probably no reverse zone for 192.168.50.0/24 (not confirmed) | Use `Resolve-DnsName`, which prints no warning |
| `nslookup` says "unknown query type" | No space between `-type=SRV` and the name | Put a space before the record name |
| `Resolve-DnsName` says "DNS server failure" for the `_ldap` name | The name was typed as `_msdcslab.local`, the dot was missing | Type the full name `_ldap._tcp.dc._msdcs.lab.local` |
| `nltest /dsregdns` on the client says `ERROR_NOT_SUPPORTED` | The command works only on a domain controller | Run it on DC01 |
| `klist` "not recognized" | The PowerShell window was the 32-bit one, its title ends with (x86) | Open the 64-bit Windows PowerShell, `klist` then worked |
| `klist` error 0xc00002fd stayed after the clock was corrected | `klist purge` had probably deleted the main ticket | Log off and on, and ask for a ticket to a new service instead of purging |
| A 10 minute clock skew did not break ticket requests | Not confirmed | Not reproduced, fault dropped |
| `Test-ComputerSecureChannel` prints True after Reset Account | The quick check does not see the wrong password | Use `nltest /sc_verify:lab.local`, it showed 86 ERROR_INVALID_PASSWORD |
| `nltest /dsgetdc` still finds DC01 with the wrong DNS server or with a missing SRV record | Probably a saved domain controller answer (not confirmed) | Add `/force`, and for the SRV fault use `Resolve-DnsName` |
| `Test-Path \\DC01.lab.local\NETLOGON` stays True while Netlogon is stopped | `Get-SmbShare` still listed NETLOGON and SYSVOL | Use `nltest /sc_verify`: 1717 on a logged-in client, 1311 `ERROR_NO_LOGON_SERVERS` when it had to look for DC01 again |
| `runas` as a disabled user | Error 1327, account restrictions | Enable the account in Active Directory Users and Computers |
| Settings does not open for Thabo and shows no message | The policy blocks Control Panel and PC settings | Check with `gpresult /r /scope user` |
| WIN-CLIENT would not power on, the message said the disk was too small | Not confirmed | The virtual disk was increased to 71 GB in the VM settings |
| Both VMs lag together | 7 GB of the 8 GB laptop RAM was in use (a guess) | RAM was lowered after the install |

---

## 10 · 📁 Config files
![CONFIGS](https://img.shields.io/badge/CONFIG_FILES-455A64?style=for-the-badge)

```
.
├── README.md
├── configs/
│   ├── lab-addressing.txt
│   ├── dns-records.txt
│   ├── ad-structure.txt
│   └── gpo-it-restrict-controlpanel.txt
└── images/
    ├── 01-vmware-adapter-before.png        ├── 14-group-members.png
    ├── 02-vmware-lan-segment.png           ├── 15-client-before-join.png
    ├── 03-dc01-network-before.png          ├── 16-client-joined.png
    ├── 04-dc01-network-after.png           ├── 17-computer-in-workstation.png
    ├── 05-roles-before.png                 ├── 18-domain-user-login.png
    ├── 06-roles-installed.png              ├── 19-gpresult-thabo.png
    ├── 07-forest-wizard-script.png         ├── 20-gpresult-lerato.png
    ├── 08-domain-in-server-manager.png     ├── 21-fault1-wrong-dns.png
    ├── 09-dns-zones.png                    ├── 22-fault2-broken-trust.png
    ├── 10-dns-a-record.png                 ├── 23-fault3-disabled-account.png
    ├── 11-dns-srv-records.png              ├── 24-fault4-missing-srv.png
    ├── 12-dns-resolve-commands.png         └── 25-fault5-netlogon-stopped.png
    └── 13-aduc-before.png
```

The domain was built in graphical tools, so there is no device backup to copy, as there would be for a firewall. The four text files in `configs/` are written records of what was built. They were written from the screens and outputs in the figures above, not exported from the servers. They contain no passwords.

---

## 11 · 🧪 Re-run the tests
![RE-RUN](https://img.shields.io/badge/RE_RUN_THE_TESTS-3949AB?style=for-the-badge)

Each block says which machine to use.

**DC01 (Windows PowerShell as administrator).** Group members and DNS records:

```
Get-ADGroupMember -Identity GG-IT
Get-ADGroupMember -Identity GG-Sales
Resolve-DnsName dc01.lab.local
Resolve-DnsName -Type SRV -Name _ldap._tcp.dc._msdcs.lab.local
```

**WIN-CLIENT (Windows PowerShell as administrator).** Domain checks:

```
Resolve-DnsName lab.local
Test-NetConnection 192.168.50.10 -Port 389
(Get-CimInstance Win32_ComputerSystem).Domain
whoami
$env:LOGONSERVER
```

**WIN-CLIENT, logged in as a domain user.** Group Policy:

```
gpupdate /force
gpresult /r /scope user
```

**WIN-CLIENT.** Fault 1, wrong DNS server:

```
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.50.99
Clear-DnsClientCache
Resolve-DnsName lab.local
nltest /dsgetdc:lab.local /force
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.50.10
nltest /dsgetdc:lab.local /force
```

**DC01, then WIN-CLIENT.** Fault 2, broken trust. On DC01, right-click `WIN-CLIENT` in the Workstations OU and choose Reset Account. Then on WIN-CLIENT:

```
nltest /sc_verify:lab.local
Test-ComputerSecureChannel -Repair -Credential lab\administrator
nltest /sc_verify:lab.local
```

**DC01, then WIN-CLIENT.** Fault 3, disabled account. On DC01, right-click Lerato Khumalo and choose Disable Account, later Enable Account. On WIN-CLIENT:

```
runas /user:lab\lerato cmd
```

**DC01, then WIN-CLIENT.** Fault 4, missing SRV record. On DC01, delete the `_ldap` record in DNS Manager (`_msdcs.lab.local`, `dc`, `_tcp`). On WIN-CLIENT:

```
Clear-DnsClientCache
Resolve-DnsName -Type SRV -Name _ldap._tcp.dc._msdcs.lab.local
```

Then on DC01 register the records again, wait 10 seconds, and repeat the two commands on WIN-CLIENT:

```
nltest /dsregdns
```

**WIN-CLIENT.** Fault 5, Netlogon stopped:

```
nltest /sc_verify:lab.local
Stop-Service netlogon
Get-Service netlogon
nltest /sc_verify:lab.local
Start-Service netlogon
Get-Service netlogon
nltest /sc_verify:lab.local
```

---

## 12 · 🎓 Skills shown
![SKILLS](https://img.shields.io/badge/SKILLS_SHOWN-00695C?style=for-the-badge)

| Skill | Where it shows |
|---|---|
| Building a domain controller and a new forest | Sections 01 and 02 |
| AD-integrated DNS, A and SRV records | Section 03 |
| OU design, users and global security groups | Section 04 |
| Joining a client and logging in as a domain user | Section 05 |
| Group Policy linked to an OU, checked with gpresult and a control user | Section 06 |
| Proving a result with a before view, a test and an after view | Figures 15 to 20 |
| Fault finding with nltest, Resolve-DnsName and runas | Section 07 |
| Reading limits honestly | Section 08 |
| Troubleshooting from symptoms | Section 09 |

---

<div align="center">

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:064E3B,100:10B981&height=140&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=24&fontColor=ffffff&fontAlignY=65)

</div>
