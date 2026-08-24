

LESSON 8 — PROCESSES & PROCESS MANAGEMENT
Difficulty: ⭐⭐⭐⭐☆
Importance for Cybersecurity: ⭐⭐⭐⭐⭐

==================================================
1. WHAT IS A PROCESS?
==================================================

First understand the difference between a PROGRAM and a PROCESS.

PROGRAM
-------

A program is a file stored on disk.

Examples:

/usr/bin/nmap
firefox
python

A program is NOT currently running.

Think:

Recipe book sitting on a shelf
        ↓
     PROGRAM


PROCESS
-------

A process is a program that is currently running.

Example:

Firefox opened
      ↓
Running in RAM
      ↓
Uses CPU
      ↓
Has an ID
      ↓
PROCESS

Think:

Recipe book
    ↓
Program

Actually cooking
    ↓
Process


Example:

You open Firefox.

Linux creates:

Firefox
   ↓
Firefox Process


If you open:

Firefox
VS Code
Terminal
Spotify

Linux may have many processes running at the same time.


==================================================
2. PROGRAM VS PROCESS
==================================================

PROGRAM:

- Stored on disk
- Not necessarily running
- Contains instructions/code

PROCESS:

- Running instance of a program
- Loaded into memory/RAM
- Uses CPU and other resources
- Has a PID


Easy memory trick:

PROGRAM = Recipe

PROCESS = Cooking


==================================================
3. PROCESS LIFECYCLE
==================================================

Program on Disk
      ↓
User opens it
      ↓
Loaded into RAM
      ↓
CPU executes instructions
      ↓
Running Process
      ↓
Finished / Closed
      ↓
Removed from RAM


==================================================
4. PID — PROCESS ID
==================================================

PID means:

Process ID

Linux gives every process a unique number.

Example:

Firefox
   ↓
PID 2845

Chrome
   ↓
PID 3150

Nmap
   ↓
PID 4721


Think of PID like a student's roll number.

Student
   ↓
Roll Number

Process
   ↓
PID


==================================================
5. WHY DOES LINUX NEED PIDs?
==================================================

Imagine you have many Firefox-related processes.

If you simply say:

"Close Firefox"

Linux needs to know exactly which process you mean.

Instead:

Kill PID 2845

The PID identifies the exact process.


Important idea:

PID = Unique identifier for a running process


==================================================
6. PARENT AND CHILD PROCESSES
==================================================

Processes can create other processes.

Example:

You open a Terminal.

Linux creates:

Terminal
PID 5000

Then inside the Terminal you run:

nano notes.txt

Linux creates another process:

Terminal
   ↓
  nano

Terminal = Parent Process

nano = Child Process


Visual:

Terminal (Parent)
       ↓
     nano
     (Child)


This relationship is important because many Linux services,
shells, and applications create child processes.


==================================================
7. COMMAND — ps
==================================================

Command:

ps

Purpose:

Show currently running processes.


Example:

ps


You may see:

PID     TTY      TIME     CMD
2534    pts/0    00:00:00 bash
2754    pts/0    00:00:00 ps


==================================================
8. UNDERSTANDING ps OUTPUT
==================================================

PID

Process ID.

A unique number assigned to the process.


TTY

The terminal associated with the process.

For now remember:

TTY
 ↓
Which terminal is running this process?


TIME

CPU time used by the process.

IMPORTANT:

TIME does NOT simply mean how long the program has been open.

It means approximately how much CPU time the process has consumed.


CMD

The command/program that started the process.


Example:

PID     TTY      TIME        CMD
2534    pts/0    00:00:00    bash

Meaning:

PID:
2534

Terminal:
pts/0

CPU time:
00:00:00

Command:
bash


==================================================
9. WHY DOES ps SHOW SO FEW PROCESSES?
==================================================

If you run:

ps

you may only see a few processes.

Why?

Because basic:

ps

normally shows processes associated with your current terminal/session,
rather than every process running on the entire system.

Later you will learn commands/options that show much more of the system.


==================================================
10. IMPORTANT MENTAL MODEL
==================================================

PROGRAM

↓
File stored on disk


PROCESS

↓
Running instance of a program


PID

↓
Number identifying the process


PARENT

↓
Process that creates another process


CHILD

↓
Process created by another process


ps

↓
View processes


==================================================
11. CYBERSECURITY IMPORTANCE
==================================================

Processes are extremely important in cybersecurity.

When analyzing a Linux system, you may need to know:

- What programs are running?
- Which user is running them?
- What PID does a process have?
- Which process started another process?
- Which process is consuming CPU?
- Which process should be stopped?
- Is a suspicious process running?
- Is a vulnerable service running?

This is why process management is a core Linux skill for:

- Penetration testing
- CTFs
- SOC analysis
- Malware analysis
- Incident response
- System administration
- Linux security


==================================================
12. COMMANDS COMING NEXT
==================================================

The rest of Process Management will cover commands such as:

ps
ps aux
top
htop
kill
killall

and concepts such as:

PID
PPID
Foreground processes
Background processes
&
bg
fg
Process termination
Process monitoring


==================================================
13. QUICK REVISION
==================================================

PROGRAM
→ File containing instructions stored on disk.

PROCESS
→ A running instance of a program.

PID
→ Process ID; identifies a running process.

PARENT PROCESS
→ A process that creates another process.

CHILD PROCESS
→ A process created by another process.

ps
→ Displays processes.


==================================================
14. EASY MEMORY TRICK
==================================================

Think about a recipe:

RECIPE BOOK
    ↓
PROGRAM

COOKING THE RECIPE
    ↓
PROCESS

ORDER NUMBER
    ↓
PID

COOK CREATES ASSISTANT
    ↓
PARENT → CHILD

CHECK WHO IS COOKING
    ↓
ps


==================================================
15. COMMANDS LEARNED TODAY
==================================================

ps

Purpose:
Show currently running processes associated with the current
terminal/session.

Important output fields:

PID
TTY
TIME
CMD


==================================================
16. PRACTICE
==================================================

Run:

ps

Then identify:

1. What is the PID of bash?
2. What is the TTY?
3. What is the CPU TIME?
4. What command appears under CMD?
5. What is the PID of the ps command itself?

Then open another program from the terminal and run:

ps

Observe how the process list changes.


==================================================
LESSON 8 — CORE TAKEAWAY
==================================================

A PROGRAM is a file.

A PROCESS is a running program.

Every process has a PID.

Processes can have parent-child relationships.

The command:

ps

lets you view processes.

The next step is learning how to see ALL processes,
monitor them, identify suspicious processes,
and control/terminate them.


LESSON 8 — PROCESSES & PROCESS MANAGEMENT ⭐⭐⭐⭐⭐

Difficulty: ⭐⭐⭐⭐☆
Importance: ⭐⭐⭐⭐⭐

This is one of the most important Linux topics for cybersecurity.

==================================================
1. WHAT IS A PROCESS?
==================================================

First understand the difference between a PROGRAM and a PROCESS.

PROGRAM
-------

A program is a file stored on disk.

Examples:

/usr/bin/nmap
firefox

It is NOT running.

Think:

Recipe book sitting on a shelf
        ↓
     PROGRAM


PROCESS
-------

A process is a running program.

Example:

Firefox opened
      ↓
Running in RAM
      ↓
Uses CPU
      ↓
Has an ID
      ↓
This is a PROCESS

Think of cooking:

Recipe Book
    ↓
Program

Cooking Food
    ↓
Process


EXAMPLE
-------

Suppose you open:

Firefox

Linux creates:

Firefox Process

If you open:

VS Code
Firefox
Terminal
Spotify

Linux may have many processes running simultaneously.


==================================================
2. PROCESS LIFECYCLE
==================================================

Program on Disk
      ↓
User opens it
      ↓
Loaded into RAM
      ↓
CPU executes instructions
      ↓
Running Process
      ↓
Finished / Closed
      ↓
Removed from RAM


==================================================
3. EVERY PROCESS HAS A PID
==================================================

PID means:

Process ID

Linux gives every process a unique number.

Example:

Firefox
   ↓
PID 2845

Chrome
   ↓
PID 3150

Nmap
   ↓
PID 4721

Think of PID like a student's roll number.

Student
   ↓
Roll Number

Process
   ↓
PID


==================================================
4. WHY DOES LINUX NEED PIDs?
==================================================

Imagine saying:

"Close Firefox."

Which one?

You may have many Firefox processes.

Instead Linux can identify the exact process using its PID.

Example:

Kill PID 2845

PID = exact process identifier.


==================================================
5. PARENT AND CHILD PROCESSES
==================================================

Processes can create other processes.

Example:

You open Terminal.

Linux creates:

Terminal
PID 5000

Now inside Terminal you run:

nano notes.txt

Linux creates another process.

Terminal
   ↓
nano

Terminal = Parent Process

nano = Child Process


Visual:

Terminal (Parent)
       ↓
     nano
    (Child)

This relationship is important because many services and shells
create child processes.


==================================================
6. COMMAND — ps
==================================================

Command:

ps

Purpose:

Show currently running processes.

Run:

ps

Example output:

PID TTY          TIME CMD

2534 pts/0 00:00:00 bash

2754 pts/0 00:00:00 ps


UNDERSTANDING THE OUTPUT
------------------------

PID
---

Unique process number.


TTY
---

The terminal associated with the process.

For now:

TTY
 ↓
Which terminal is running this process?


TIME
----

CPU time used by the process.

IMPORTANT:

TIME does NOT simply mean how long the program has been open.

It means approximately how much CPU time the process has consumed.


CMD
---

The command/program that started the process.


==================================================
7. WHY DOES ps SHOW SO FEW PROCESSES?
==================================================

Basic:

ps

normally shows processes associated with your current terminal/session.

It does NOT show every process running on the entire system.

To see much more of the system, we use:

ps aux


==================================================
8. COMMAND — ps aux
==================================================

Command:

ps aux

Think of it as:

Show ALL running processes.

You'll see many more processes.

Example:

USER       PID   %CPU   %MEM   COMMAND

root       100    0.0    0.1   systemd
kali      2534    0.1    2.0   bash
kali      3000   10.2    5.0   firefox


UNDERSTANDING THE COLUMNS
--------------------------

USER
----

Who owns/runs this process?

Example:

root

means root owns/runs the process.


PID
---

Process ID.

Unique number identifying the process.


%CPU
----

How much CPU the process is using.

Example:

45%

means the process is currently consuming a significant amount
of CPU.


%MEM
----

How much RAM the process is using.

Example:

12%

means the process is using approximately 12% of system memory.


COMMAND
-------

The program/command running.

Examples:

firefox
bash
systemd
NetworkManager


==================================================
9. WHY PENTESTERS USE ps aux
==================================================

Suppose you've gained access to a Linux machine.

One of the first questions is:

"What is running?"

You may find:

apache2

↓

Web server

Interesting.

mysql

↓

Database

Interesting.

python server.py

↓

Custom application

Interesting.

Running services and applications tell you what software is
active and where further investigation may be useful.


==================================================
10. COMMAND — top
==================================================

Command:

top

Purpose:

Live process monitoring.

Think of it as Linux's version of Windows Task Manager.

Run:

top

You will see information such as:

CPU
RAM
Running Processes
PID
User
CPU Usage
Memory Usage

The display updates continuously.


USEFUL KEYS IN top
------------------

q

↓

Quit top


P

↓

Sort processes by CPU usage


M

↓

Sort processes by memory usage


==================================================
11. COMMAND — htop
==================================================

Command:

htop

Purpose:

Interactive process viewer.

It is similar to top but easier to read and interact with.

If installed:

htop

If not installed:

sudo apt install htop


Advantages:

- Arrow key navigation
- Mouse support
- Easy sorting
- Better readability
- Interactive interface


Exit:

q


==================================================
12. COMMAND — kill
==================================================

Suppose Firefox freezes.

First find its PID.

For example:

ps aux

Suppose Firefox has:

PID = 5231

Then:

kill 5231

Meaning:

Send a termination signal to process 5231.

Normally this gives the process a chance to shut down cleanly.


IMPORTANT:

kill does NOT necessarily mean "immediately destroy."

It sends a signal to the process.


==================================================
13. COMMAND — kill -9
==================================================

Sometimes a process does not respond to the normal termination request.

Then:

kill -9 PID

Example:

kill -9 5231

-9 sends SIGKILL.

SIGKILL tells the kernel to terminate the process immediately.

The process does not get a chance to clean up or save work.

Therefore:

Use normal:

kill PID

first.

Use:

kill -9 PID

only when necessary.


==================================================
14. COMMAND — killall
==================================================

Instead of specifying a PID, you can specify the process name.

Example:

killall firefox

This terminates matching Firefox processes.

Difference:

kill
 ↓
Uses PID

killall
 ↓
Uses process name


==================================================
15. FOREGROUND VS BACKGROUND
==================================================

Suppose you run:

ping google.com

The terminal becomes busy.

You cannot normally use that terminal for another command.

This is called:

FOREGROUND

The process is attached to your current terminal.


BACKGROUND
----------

You can run:

ping google.com &

The:

&

means:

Run this command in the background.

You immediately get your terminal prompt back.


==================================================
16. COMMAND — jobs
==================================================

Command:

jobs

Purpose:

Show background/stopped jobs associated with the current shell.

Example:

jobs

Output:

[1] Running    ping google.com


==================================================
17. COMMAND — bg
==================================================

Command:

bg

Purpose:

Resume a stopped job in the background.

Example:

bg


==================================================
18. COMMAND — fg
==================================================

Command:

fg

Purpose:

Bring a background job back to the foreground.

Example:

fg

Now the process takes control of your terminal again.


==================================================
19. WHY PENTESTERS CARE ABOUT BACKGROUND PROCESSES
==================================================

Suppose you start a long-running scan.

You don't want to sit there waiting.

You can run it in the background:

command &

Now you get your terminal back and can continue working.

This is useful for:

- Long-running scans
- Monitoring tools
- Servers
- Scripts
- Large tasks


==================================================
20. PRACTICE LAB
==================================================

Open Terminal 1.

Run:

sleep 300

The terminal will appear to "hang" for 5 minutes because the
sleep process is running.

Stop it:

Ctrl + C


Now try:

sleep 300 &

Notice:

You immediately get your prompt back.

Check the background job:

jobs

Bring it to the foreground:

fg

Stop it:

Ctrl + C


Now inspect running processes:

ps

ps aux

top

If htop is installed:

htop

Exit htop:

q


==================================================
21. COMMANDS YOU SHOULD KNOW
==================================================

ps

→ Processes associated with the current terminal/session.


ps aux

→ View a much broader list of running processes.


top

→ Live process monitor.


htop

→ Interactive process monitor.


kill PID

→ Send a normal termination signal to a process.


kill -9 PID

→ Forcefully terminate a process using SIGKILL.


killall NAME

→ Terminate matching processes by name.


jobs

→ Show background/stopped jobs in the current shell.


bg

→ Resume a stopped job in the background.


fg

→ Bring a background job to the foreground.


==================================================
22. CYBERSECURITY IMPORTANCE
==================================================

Processes are extremely important in cybersecurity.

When analyzing a Linux system, you may need to determine:

- What programs are running?
- Which user is running them?
- What PID does a process have?
- Which process created another process?
- Which process is consuming CPU?
- Which process is consuming memory?
- Is a suspicious process running?
- Is a vulnerable service running?
- Which process should be stopped?


Process management is important for:

- Penetration Testing
- CTFs
- SOC Analysis
- Malware Analysis
- Incident Response
- System Administration
- Linux Security


==================================================
23. YOUR CYBERSECURITY PROJECT
==================================================

As Team Member 1 (Attack Simulation), process management will be
useful for:

- Running tools such as nmap and hydra
- Monitoring whether tools are still running
- Checking whether target VM services are active
- Running long tasks in the background
- Continuing work while another task runs
- Stopping tools cleanly
- Investigating running services


==================================================
24. CORE MENTAL MODEL
==================================================

PROGRAM

↓

File containing instructions stored on disk.


PROCESS

↓

Running instance of a program.


PID

↓

Number identifying a process.


PARENT PROCESS

↓

Process that creates another process.


CHILD PROCESS

↓

Process created by another process.


ps

↓

View processes.


ps aux

↓

View a much broader list of processes.


top / htop

↓

Monitor processes.


kill

↓

Send a signal to a process.


jobs / bg / fg

↓

Manage background and foreground jobs.


==================================================
25. QUICK REVISION
==================================================

PROGRAM
→ A file containing instructions stored on disk.

PROCESS
→ A running instance of a program.

PID
→ Process ID; identifies a running process.

PARENT PROCESS
→ A process that creates another process.

CHILD PROCESS
→ A process created by another process.

ps
→ Shows processes associated with the current terminal/session.

ps aux
→ Shows a much broader list of running processes.

top
→ Live process monitoring.

htop
→ Interactive process monitoring.

kill PID
→ Sends a normal termination signal.

kill -9 PID
→ Sends SIGKILL to force termination.

killall NAME
→ Terminates matching processes by name.

jobs
→ Shows background/stopped jobs.

bg
→ Resumes a stopped job in the background.

fg
→ Brings a background job to the foreground.

&
→ Runs a command in the background.


==================================================
LESSON 8 — MOST IMPORTANT TAKEAWAY
==================================================

A PROGRAM is a file.

A PROCESS is a running program.

Every process has a PID.

Processes can have parent-child relationships.

ps lets you view processes.

ps aux lets you inspect a much broader set of processes.

top and htop let you monitor processes live.

kill lets you send signals to processes.

jobs, bg, and fg help manage background/foreground jobs.

Understanding processes is essential before moving into
Linux services, systemctl, logs, networking services, reverse
shells, and security monitoring.