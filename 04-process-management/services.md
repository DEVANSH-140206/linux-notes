# LESSON 9 — LINUX SERVICES & SYSTEMCTL ⭐⭐⭐⭐⭐

Difficulty: ⭐⭐⭐⭐☆
Importance: ⭐⭐⭐⭐⭐

This lesson connects PROCESSES to SERVICES and is extremely important for cybersecurity, pentesting, system administration, SOC, IDS, web servers, SSH, databases, etc.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. PROCESS vs SERVICE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

A PROCESS is a running instance of a program.

A SERVICE is a program designed to run in the background and provide some function to the system or network.

Think:

PROGRAM
   ↓
Started
   ↓
PROCESS
   ↓
Runs continuously in background
   ↓
Provides functionality
   ↓
SERVICE

Examples:

SSH service
↓
Allows remote SSH connections

Apache service
↓
Provides a web server

MySQL service
↓
Provides a database server

Suricata service
↓
Monitors network traffic

IMPORTANT:

A service is generally backed by one or more processes.

SERVICE
   ↓
PROCESS
   ↓
PID


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2. WHY SERVICES MATTER TO A PENTESTER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Suppose you scan a machine and discover:

22/tcp     SSH
80/tcp     HTTP
3306/tcp   MySQL

You now know the machine is exposing services.

Your next question becomes:

"What software is actually running behind these ports?"

Example:

Port 80
↓
Apache
↓
Web service
↓
Web application

Or:

Port 22
↓
SSH
↓
sshd process
↓
Remote login service

This connects directly to Nmap.

Typical workflow:

Nmap
 ↓
Discover open port
 ↓
Identify service
 ↓
Determine software/version
 ↓
Understand what service does
 ↓
Check configuration/security
 ↓
Test in authorized lab


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3. WHAT IS systemctl?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

systemctl is the main command used on modern Linux systems to communicate with systemd.

Think:

You
 ↓
systemctl
 ↓
systemd
 ↓
Service

You use systemctl to ask Linux things like:

"Is SSH running?"
"Start Apache."
"Stop Apache."
"Restart Suricata."
"Start SSH automatically when Linux boots."


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
4. systemctl status
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This is one of the most useful commands.

Syntax:

systemctl status SERVICE

Example:

systemctl status ssh

You might see:

● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded
     Active: active (running)

The important part is:

Active: active (running)

Meaning:

The service is currently running.

Example:

systemctl status apache2

Possible output:

Loaded: loaded
Active: active (running)
Main PID: 1234


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
5. UNDERSTANDING status
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LOADED

Loaded: loaded

Means Linux knows about the service and has loaded its service definition.

ACTIVE

active (running)
↓
Service is currently running.

inactive
↓
Service is not running.

failed
↓
Something went wrong.

activating
↓
Service is currently starting.

MAIN PID

Example:

Main PID: 1234

This is the process ID of the main process associated with the service.

This connects directly to the previous lesson:

SERVICE
   ↓
PROCESS
   ↓
PID


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
6. TRY status ON KALI
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Run:

systemctl status ssh

If SSH isn't installed/running, don't panic.

You can inspect another service:

systemctl status NetworkManager

Press:

q

to exit the status screen.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
7. systemctl start
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Starts a service NOW.

Syntax:

sudo systemctl start SERVICE

Example:

sudo systemctl start ssh

Breakdown:

sudo
↓
Administrator privileges

systemctl
↓
Talk to systemd

start
↓
Start something

ssh
↓
SSH service

Then check:

systemctl status ssh


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
8. systemctl stop
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Stops a service NOW.

Example:

sudo systemctl stop ssh

Then:

systemctl status ssh

You may see:

inactive (dead)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
9. systemctl restart
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Restarts a service.

Example:

sudo systemctl restart ssh

Conceptually:

STOP
 ↓
START

Useful when a service configuration has been changed and needs to be reloaded/restarted.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
10. systemctl enable
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

VERY IMPORTANT:

There is a difference between:

"Start this service now."

and:

"Start this service automatically whenever Linux boots."

START:

sudo systemctl start ssh

Means:

Start SSH NOW.

ENABLE:

sudo systemctl enable ssh

Means:

Start SSH automatically during future boots.

IMPORTANT:

enable does NOT necessarily mean "start it right now."

If you want BOTH:

sudo systemctl enable --now ssh

Meaning:

Enable it for boot
+
Start it now


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
11. systemctl disable
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Opposite of enable.

Example:

sudo systemctl disable ssh

Means:

Don't automatically start SSH during future boots.

IMPORTANT:

Disabling boot startup is different from stopping a currently running service.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
12. START vs ENABLE — MEMORIZE THIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

start
↓
START NOW

stop
↓
STOP NOW

restart
↓
RESTART NOW

enable
↓
START AUTOMATICALLY AT BOOT

disable
↓
DON'T START AUTOMATICALLY AT BOOT

status
↓
SHOW CURRENT STATE


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
13. systemctl is-active
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

If you only want a simple answer:

systemctl is-active ssh

Possible output:

active

or:

inactive

This is useful in scripts.

It asks:

"Is this service running NOW?"


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
14. systemctl is-enabled
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Check whether a service is configured to start automatically:

systemctl is-enabled ssh

Possible output:

enabled

or:

disabled

IMPORTANT DIFFERENCE:

is-active
↓
"Is it running NOW?"

is-enabled
↓
"Will it automatically start at boot?"

These are completely different questions.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
15. LISTING SERVICES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Show services:

systemctl --type=service

Another form:

systemctl list-units --type=service

This is useful for understanding what services are currently running/loaded.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
16. SERVICES IN A METASPLOITABLE2 LAB
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Suppose you're working with your Metasploitable2 machine.

Conceptually:

Metasploitable2
       │
       ├── SSH
       │
       ├── HTTP
       │
       ├── FTP
       │
       ├── MySQL
       │
       └── Other services

Your workflow becomes:

Nmap
 ↓
Discover open port
 ↓
Identify service
 ↓
Determine software/version
 ↓
Understand what service does
 ↓
Check configuration/security
 ↓
Test in authorized lab

Don't blindly attack a machine.

First understand WHAT IS EXPOSED.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
17. service COMMAND
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

You may encounter:

service ssh status

or:

sudo service ssh start

service is an older interface for managing services.

On modern Debian/Kali systems, prefer:

systemctl

But recognize service because you'll encounter it on older Linux systems, including older vulnerable machines.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
18. journalctl — LINUX LOGS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Services generate logs.

Example:

SSH
 ↓
Someone attempts login
 ↓
SSH records event
 ↓
Log

You can inspect systemd's journal with:

journalctl

This can produce a LOT of output.

journalctl is extremely important for cybersecurity because logs provide evidence of system activity.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
19. VIEW RECENT LOGS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Command:

journalctl -n 20

Breakdown:

journalctl
↓
Show journal

-n
↓
Number of lines

20
↓
Show 20 lines


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
20. FOLLOW LOGS LIVE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Command:

journalctl -f

-f means:

FOLLOW

It behaves somewhat like:

tail -f

You watch new log entries appear as events happen.

Exit with:

Ctrl + C


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
21. LOGS FOR A SPECIFIC SERVICE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Instead of looking at the entire system:

journalctl -u ssh

-u means:

unit

A systemd service is a type of unit.

Therefore:

journalctl -u ssh

means:

"Show logs associated with the SSH service."

Recent SSH logs:

journalctl -u ssh -n 20

Follow SSH logs live:

journalctl -u ssh -f


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
22. WHY PENTESTERS NEED LOGS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Logs can tell you what happened.

Example:

SSH login attempt
       ↓
Authentication
       ↓
Success / failure
       ↓
Log entry

During your IDS project, logs become another source of evidence about system activity.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
23. CONNECTION TO YOUR IDS PROJECT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Your security environment can eventually look like:

Kali
 │
 │ Attack / Scan
 ▼
Metasploitable2
 │
 │ Network Traffic
 ▼
IDS / Suricata
 │
 ▼
Alert
 │
 ▼
Dashboard

Logs provide another source of evidence about system activity.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
24. HANDS-ON PRACTICE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 1:

systemctl status NetworkManager

Understand what you're seeing.

STEP 2:

systemctl is-active NetworkManager

Expected:

active

STEP 3:

systemctl is-enabled NetworkManager

See whether it is configured to start automatically.

STEP 4:

systemctl --type=service

Press:

q

to exit.

STEP 5:

journalctl -n 20

Look at recent system logs.

STEP 6:

journalctl -u NetworkManager -n 20

Look at NetworkManager logs.

STEP 7:

journalctl -f

Let it run for a few seconds.

Then:

Ctrl + C


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
25. IMPORTANT COMMANDS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

systemctl status SERVICE
# Show current service status

sudo systemctl start SERVICE
# Start service NOW

sudo systemctl stop SERVICE
# Stop service NOW

sudo systemctl restart SERVICE
# Restart service NOW

sudo systemctl enable SERVICE
# Enable automatic startup at boot

sudo systemctl disable SERVICE
# Disable automatic startup at boot

sudo systemctl enable --now SERVICE
# Enable at boot + start NOW

systemctl is-active SERVICE
# Check whether running NOW

systemctl is-enabled SERVICE
# Check whether enabled at boot

systemctl --type=service
# List services

service SERVICE status
# Older service-management command

journalctl
# Show system journal/logs

journalctl -n 20
# Show last 20 log lines

journalctl -f
# Follow logs live

journalctl -u SERVICE
# Show logs for a specific service

journalctl -u SERVICE -n 20
# Show last 20 lines for a service

journalctl -u SERVICE -f
# Follow a service's logs live


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
26. THE MOST IMPORTANT MENTAL MODEL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Don't memorize random commands.

Think in layers:

PROGRAM
   │
   │ executed
   ▼
PROCESS
   │
   │ may run continuously
   ▼
SERVICE
   │
   │ managed by
   ▼
systemd
   │
   ├── start
   ├── stop
   ├── restart
   ├── enable
   ├── disable
   └── status
   │
   ▼
LOGS
   │
   └── journalctl


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
27. CONNECT THIS TO NETWORKING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Think about Nmap.

NETWORK
   │
   ▼
OPEN PORT
   │
   ▼
NETWORK SERVICE
   │
   ▼
PROCESS
   │
   ▼
PROGRAM

When Nmap says:

22/tcp open ssh

Don't just think:

"Port 22 is open."

Think:

"There is a network-accessible SSH service listening on TCP port 22, backed by a running process and ultimately some executable/software."

That is the beginning of thinking like a pentester.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
28. QUICK REVISION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PROGRAM
= File/software stored on disk.

PROCESS
= Running instance of a program.

SERVICE
= Background program/process providing a system or network function.

systemd
= Linux system and service manager.

systemctl
= Command used to communicate with systemd.

start
= Start NOW.

stop
= Stop NOW.

restart
= Restart NOW.

enable
= Automatically start at boot.

disable
= Don't automatically start at boot.

is-active
= Is it running NOW?

is-enabled
= Will it start automatically at boot?

status
= Show service information.

journalctl
= View systemd journal/logs.

journalctl -f
= Follow logs live.

journalctl -u SERVICE
= View logs for a specific service.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
29. 🔥 COMMANDS TO MEMORIZE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

systemctl status ssh

sudo systemctl start ssh

sudo systemctl stop ssh

sudo systemctl restart ssh

sudo systemctl enable ssh

sudo systemctl disable ssh

sudo systemctl enable --now ssh

systemctl is-active ssh

systemctl is-enabled ssh

systemctl --type=service

journalctl

journalctl -n 20

journalctl -f

journalctl -u ssh

journalctl -u ssh -n 20

journalctl -u ssh -f


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
30. CONNECTION WITH PREVIOUS LESSONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

LESSON 6 — FILE SEARCHING

find
locate
grep
which
whereis
file
stat

↓

LESSON 7 — PERMISSIONS & OWNERSHIP

ls -l
chmod
chown
chgrp
groups
id
umask

↓

LESSON 8 — PROCESSES

ps
ps aux
top
htop
kill
kill -9
killall
jobs
bg
fg

↓

LESSON 9 — SERVICES & LOGS

systemctl
service
journalctl

The progression is:

FILES
 ↓
PERMISSIONS
 ↓
PROCESSES
 ↓
SERVICES
 ↓
LOGS

This gives you a much stronger understanding of how a Linux system actually works and how a pentester investigates it.