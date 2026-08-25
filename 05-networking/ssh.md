# LESSON 10 — SSH (SECURE SHELL) ⭐⭐⭐⭐⭐

Difficulty: ⭐⭐⭐☆☆
Importance for Cybersecurity: ⭐⭐⭐⭐⭐

SSH is one of the most important Linux/networking concepts because it connects your knowledge of networking, ports, services, processes, authentication, and remote administration.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. WHAT IS SSH?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH stands for:

Secure Shell

SSH is a network protocol that lets you remotely log into and control another computer through a terminal securely.

Think:

YOUR COMPUTER (Kali)
        │
        │ SSH connection
        │
        ▼
ANOTHER COMPUTER
(Metasploitable2 / Server)

You get a terminal on the other machine and can interact with it as if you were sitting in front of it.

IMPORTANT:

SSH = Secure remote access through a command-line shell.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. WHY WAS SSH CREATED?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Imagine you have a Linux server sitting in a data center.

        INTERNET
            │
            ▼
       ┌─────────┐
       │ SERVER  │
       └─────────┘

You don't want to physically go to the server every time you need to:

- Check files
- Run commands
- Restart services
- Install software
- Troubleshoot something

SSH allows you to remotely connect to that server.

So instead of physically sitting at the server:

Your Computer
      │
      │ Network
      ▼
    Server

You can control the server remotely through SSH.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. SSH IS NOT THE SAME AS A NORMAL TERMINAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

When you open Kali Terminal:

Kali
 │
 └── Terminal

You're already on Kali.

But imagine:

Kali
 │
 │ Network
 ▼
Metasploitable2

You can use SSH to get a shell on Metasploitable2.

Conceptually:

Kali Terminal
      │
      │ SSH
      ▼
Metasploitable2 Shell

The important idea:

AFTER SSHING INTO ANOTHER MACHINE,
YOUR COMMANDS EXECUTE ON THE REMOTE MACHINE.

Example:

If you are connected to Metasploitable2 and run:

pwd

You get the remote machine's current directory.

If you run:

ip a

You see the remote machine's network interfaces.

You are no longer executing those commands on Kali.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. WHAT DOES "SHELL" MEAN?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

A shell is a program that lets you interact with the operating system using commands.

Examples:

ls
cd
pwd
cat
ip a

Your local Kali shell might look like:

kali@kali:~$

After connecting to another machine, you might see:

user@server:~$

Now you are interacting with the remote machine.

Therefore:

SSH
↓
Secure Shell
↓
Secure remote command-line access


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
5. SSH USES A CLIENT AND SERVER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

There are two sides:

SSH CLIENT
    ↓
Makes the connection.

SSH SERVER
    ↓
Accepts SSH connections.

Example:

SSH CLIENT                  SSH SERVER

Kali                        Metasploitable2
  │                               │
  │────── SSH connection ────────>│
  │                               │

Kali = client

Metasploitable2 = server

The SSH server software is usually called:

sshd

The "d" traditionally means:

daemon

A daemon is a background service/process.

So:

ssh
↓
SSH protocol/client terminology

sshd
↓
Server-side SSH daemon


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
6. WHERE DOES PORT 22 COME FROM?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH normally listens on:

TCP port 22

So:

Kali
 │
 │ TCP connection
 │
 │ Destination port 22
 ▼
Metasploitable2
 │
 └── SSH server

When Nmap gives you:

22/tcp open ssh

Break it down:

22
↓
Port number

tcp
↓
Transport protocol

open
↓
Something is accepting connections

ssh
↓
Nmap believes the service is SSH

So:

22/tcp open ssh

essentially means:

"There is an SSH service accepting TCP connections on port 22."


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7. WHY IS SSH CALLED "SECURE"?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH provides encrypted communication.

Imagine you type:

password123

Conceptually:

You type:
password123
      ↓
SSH encryption
      ↓
Network traffic
      ↓
SSH server decrypts
      ↓
password123

Someone observing the network does not simply see your password in plaintext.

SSH provides mechanisms for:

- Authentication
- Encryption
- Integrity checking
- Secure remote command execution
- Secure file transfer


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
8. HOW DO YOU USE SSH?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Basic syntax:

ssh username@IP_ADDRESS

Example:

ssh kali@192.168.56.102

Break it apart:

ssh
↓
Use SSH

kali
↓
Username

@
↓
"at"

192.168.56.102
↓
Remote computer's IP address

So the command means:

"Connect to the computer at 192.168.56.102 using the user kali."


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
9. WHAT HAPPENS WHEN YOU CONNECT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

The SSH server may respond with something like:

The authenticity of host '192.168.56.102' can't be established.
Are you sure you want to continue connecting?

SSH is asking whether you trust the server's host key.

You might enter:

yes

Then it asks for authentication.

For password authentication:

password:

After successful authentication:

user@server:~$

You are now remotely controlling the machine through SSH.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
10. HOST KEY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH uses host keys to help identify the server.

When connecting to a server for the first time, SSH may warn you that it cannot yet verify the server's identity.

This is why you may see:

The authenticity of host ... can't be established.

The important idea for now:

SSH uses cryptographic keys to identify the server and help establish a trusted connection.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
11. SSH vs HTTP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH and HTTP are completely different protocols.

SSH:
Purpose:
Remote administration

Typical port:
22

Server:
sshd

Interaction:
Terminal/commands

HTTP:
Purpose:
Web communication

Typical port:
80

Servers:
Apache / Nginx / etc.

Interaction:
Web pages / APIs

Secure web version:
HTTPS

So if Nmap finds:

22/tcp open ssh
80/tcp open http

Think:

22
│
└── Remote terminal service

80
│
└── Web server

These are two different services and therefore two different attack surfaces.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
12. SSH AND YOUR PENTESTING LAB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Your lab:

Kali
 │
 │ Host-only network
 │
 ▼
Metasploitable2

You scan Metasploitable2:

nmap -sV <METASPLOITABLE-IP>

You might discover:

21/tcp   ftp
22/tcp   ssh
23/tcp   telnet
80/tcp   http
3306/tcp mysql

Don't think:

"Nmap found random numbers."

Think:

METASPLOITABLE2

        ┌──────────┼──────────┬──────────┐
        │          │          │          │
       21         22         23         80
        │          │          │          │
       FTP        SSH       Telnet      HTTP
        │          │          │          │
     File       Remote      Remote      Web
    service     shell       shell      server

Each exposed service is part of the machine's attack surface.

This is why learning SSH matters.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
13. SSH SERVICE vs SSH PROCESS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This connects directly to your previous Linux lessons.

SSH
│
├── Protocol
│
├── Client
│
└── Server (sshd)
        │
        ▼
     Process
        │
        ▼
       PID

And systemd can manage the SSH server:

systemctl status ssh

Now this command makes sense.

You are asking:

"Hey systemd, what is the current state of the SSH server service?"


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
14. CONNECTION BETWEEN NMAP, SSH, SERVICE AND PROCESS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Nmap finds:

22/tcp open ssh

Think through the layers:

NETWORK
   │
   ▼
TCP PORT 22
   │
   ▼
SSH SERVICE
   │
   ▼
sshd
   │
   ▼
PROCESS
   │
   ▼
PID

So:

Nmap
↓
Finds the exposed network service

systemctl
↓
Manages/checks the service

ps
↓
Shows the process

PID
↓
Identifies the running process


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
15. WHY PENTESTERS CARE ABOUT SSH
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH itself is completely legitimate.

Administrators use it to manage:

- Cloud servers
- Web servers
- Databases
- University servers
- Network infrastructure
- Linux machines
- Containers
- Virtual machines

Pentesters encounter SSH because an SSH server exposed to a network is part of a machine's attack surface.

The important distinction is authorization.

Use SSH against machines you own or are explicitly permitted to test.

Your Metasploitable2 lab is appropriate for learning.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
16. THE SSH MENTAL MODEL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Memorize this instead of random definitions:

                 NETWORK
                    │
                    ▼
             METASPLOITABLE2
                    │
             ┌──────┴──────┐
             │             │
          Port 22        Port 80
             │             │
            SSH           HTTP
             │             │
           sshd          Web server
             │
          Process
             │
            PID


From Kali:

KALI
 │
 │ ssh username@IP
 │
 ▼
METASPLOITABLE2
 │
 ▼
REMOTE SHELL
 │
 ▼
Commands execute HERE


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
17. IMPORTANT SSH TERMS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH
= Secure Shell

Protocol
= Rules that allow secure communication between systems.

SSH Client
= Machine/program making the SSH connection.

SSH Server
= Machine accepting SSH connections.

sshd
= SSH server daemon.

Shell
= Program that lets you interact with the operating system using commands.

Port 22
= Default TCP port normally associated with SSH.

Authentication
= Process of proving who you are.

Encryption
= Protects communication from being read easily by unauthorized observers.

Host Key
= Cryptographic key used to help identify the SSH server.

Remote Shell
= Shell session running on another machine that you access through the network.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
18. COMMAND TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Basic SSH connection:

ssh username@IP_ADDRESS

Example:

ssh kali@192.168.56.102

Check SSH service:

systemctl status ssh

Check SSH process:

ps aux | grep ssh


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
19. 🔥 QUICK REVISION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH
↓
Secure Shell

Purpose:
Secure remote login and command execution.

Default port:
TCP 22

Client:
Makes connection.

Server:
Accepts connection.

Server software:
sshd

Basic syntax:

ssh username@IP

Example:

ssh kali@192.168.56.102

After connecting:

Commands execute on the REMOTE MACHINE.

Nmap:

22/tcp open ssh

means:

TCP port 22 is open and Nmap identifies the service as SSH.

Connection:

Nmap
 ↓
Port 22
 ↓
SSH service
 ↓
sshd
 ↓
Process
 ↓
PID

systemctl status ssh
↓
Checks the SSH service.

ps / ps aux
↓
Shows processes associated with SSH.

The core idea:

KALI
 │
 │ SSH
 ▼
REMOTE SERVER
 │
 ▼
REMOTE SHELL
 │
 ▼
COMMANDS EXECUTE ON REMOTE MACHINE


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
20. ONE-LINE MEMORY TRICK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SSH = "Securely enter another Linux computer's terminal over a network."

Port 22 = SSH's usual door.

sshd = The server waiting at that door.

ssh user@IP = Knock on that door as a particular user.

systemctl status ssh = Ask Linux whether the SSH server is running.