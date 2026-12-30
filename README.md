<div align="center">

# 🔐 TACACS+ AAA Authentication

**Router R1 asks a TACACS+ server who may log in, and falls back to a local login if the server is silent.**

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=flat-square)
![AAA](https://img.shields.io/badge/AAA-TACACS%2B-e5383b?style=flat-square)
![Level](https://img.shields.io/badge/Level-CCNA%20Security-2a9d8f?style=flat-square)

![Topology](images/topology.svg)

</div>

## 📑 Contents
- [Overview](#-overview)
- [Addressing](#-addressing)
- [Configuration](#-configuration)
- [How the Login Works](#-how-the-login-works)
- [Run the Lab](#-run-the-lab)
- [Repository Structure](#-repository-structure)
- [Author](#-author)

## 🔎 Overview
| Item | Value |
|---|---|
| Goal | Log in to R1 with an account kept on a central server |
| Protocol | TACACS+ (TCP port 49) |
| AAA method list | `MR` = `group tacacs+` then `local` |
| Applied to | `line vty 0 4` and `line vty 5 15` |
| Network | 192.168.1.0/24, one switch |

AAA means **A**uthentication (who are you?), **A**uthorization (what may you do?) and **A**ccounting (what did you do?). This lab uses the first A: R1 does not keep the user list itself, it sends the question to Server0.

## 🧭 Addressing
| Device | Interface | IP address | Mask | Gateway |
|---|---|---|---|---|
| R1 | Gi0/0 | 192.168.1.1 | 255.255.255.0 | n/a |
| PC0 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| Server0 (TACACS+) | Fa0 | 192.168.1.100 | 255.255.255.0 | 192.168.1.1 |
| Switch0 | Fa0/1 to PC0, Fa0/2 to R1, Fa0/3 to Server0 | n/a | n/a | n/a |

## ⚙️ Configuration
```
aaa new-model
aaa authentication login MR group tacacs+ local
tacacs-server host 192.168.1.100 key <removed>
!
line vty 0 4
 password <removed>
 login authentication MR
line vty 5 15
 password <removed>
 login authentication MR
```

| Command | Purpose |
|---|---|
| `aaa new-model` | Turns on AAA on the router |
| `aaa authentication login MR group tacacs+ local` | Creates the method list `MR`: ask the TACACS+ servers first, use the local password second |
| `tacacs-server host 192.168.1.100 key ...` | Tells R1 where the server is and the shared key |
| `login authentication MR` | Makes the vty lines use the list `MR` |

The key and the passwords are removed from this repository. Choose your own when you build the lab: the key on R1 and the key of the client entry on Server0 must be identical.

## 🔄 How the Login Works
![Flow](images/flow.svg)

1. A user connects to R1 on a vty line.
2. R1 sends the user name and password to 192.168.1.100 using TACACS+.
3. Server0 answers accept or reject.
4. R1 gives the prompt on accept. The word `local` at the end of the list is used only if the server cannot be reached.

## ▶️ Run the Lab
```
git clone https://github.com/mohamed-bensakar/TACACS-AAA.git
```
1. Open `TACACS-AAA.pkt` in Cisco Packet Tracer.
2. Click **Server0**, open **Services**, then **AAA**. Set the service **On**.
3. Under **Network Configuration** add a client: name `R1`, IP `192.168.1.1`, the same key as R1, server type **TACACS**.
4. Under **User Setup** add a user name and a password.
5. Click **PC0**, open **Desktop**, then **Telnet / SSH Client**. Connect to `192.168.1.1` with the user from step 4.
6. On R1 check the setup:
```
R1# show running-config | include aaa
R1# show running-config | include tacacs
```

## 🗂 Repository Structure
```
TACACS-AAA/
├── TACACS-AAA.pkt
├── README.md
├── configs/
│   ├── R1.cfg
│   └── Switch0.cfg
├── docs/
│   ├── cabling.md
│   ├── verification.md
│   └── troubleshooting.md
└── images/
    ├── topology.svg
    └── flow.svg
```

## 👤 Author
**Mohamed Bensakar** · IT Infrastructure | Networking | Cybersecurity
[github.com/mohamed-bensakar](https://github.com/mohamed-bensakar)
