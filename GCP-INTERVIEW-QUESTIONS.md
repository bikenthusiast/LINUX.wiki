https://github.com/chassing/linux-sysadmin-interview-questions
https://www.reddit.com/r/leetcode/comments/1fv4vko/senior_systems_development_engineer_at_google/

## Simple Linux Questions:

* What is the name and the UID of the administrator user?

The administrator user on most Unix-like systems, including Linux, is named root and has a User ID (UID) of 0. This UID is a numerical identifier that the system uses to distinguish users. The name "root" is often associated with the administrator role, but in some cases, other names like "administrator" or "admin" might also be used.

* How to list all files, including hidden ones, in a directory?

ls -a

* What is the Unix/Linux command to remove a directory and its contents?

rm -rf directoryname

* Which command will show you free/used memory? Does free memory exist on Linux?

free -m
Due to disk caching no "free" memory on Linux. When data is read from or written to a disk, a copy of that data is stored in the disk cache (which is a portion of RAM.

* How to search for the string "my konfu is the best" in files of a directory recursively?

`grep -R "my konfu is the best" ./directory/`


* How to connect to a remote server or what is SSH?

SSH standards for Secure Shell. It’s a way to remotely connect to a server via command line over an encrypted connection.

The basic syntax for ssh’ing into a server is:

`ssh username@servername`

How to get all environment variables and how can you use them?

I get "command not found" when I run ifconfig -a. What can be wrong?

1. The program is not installed.
2. The executable is not found anywhere in the PATH.
3. The program was configured by the System Administrator to only be executable by root. The cruelty. So a non-sudo user will not be able to execute it.

What happens if I type TAB-TAB?

The first TAB press will attempt to autocomplete whatever command is being written in the terminal. On the second `TAB` press, if the command cannot be further autocompleted due to more than one possible matching command, a prompt will appear on the terminal to list all possibble suggestions. If no autocomplete is possible at all, then the second `TAB` press will do nothing.


* What command will show the available disk space on the Unix/Linux system?

`df -h`

* What commands do you know that can be used to check DNS records?

`nslookup [domain name or IP address]`

`gib`

* What Unix/Linux commands will alter a files ownership, files permissions?

[File Permissions & Ownership](https://www.hostinger.in/tutorials/how-to-change-linux-permissions-and-owners#)

Modifying File Permissions: `chmod`
`chmod +x FILENAME`: will make FILENAME executable
Modifying file Ownership: `chown`

* What does chmod +x FILENAME do?

* What does the permission 0750 on a file mean?

https://www.linode.com/docs/guides/modify-file-permissions-with-chmod/

What does the permission 0750 on a directory mean?
Owner: read write execute 7
Group: read execute 5
Other: 0

It restricts access to the user's home directory, preventing other users from accessing files without authorization, according to Datadog Docs.

* How to add a new system user without login permissions?

`sudo useradd -r -s /sbin/nologin <username>`

# How to add/remove a user from a group?

* What is a bash alias?
An alias in Bash (and most shells) is a way to run a long command using a short one. If you repeat a command often in the terminal, an alias can save you a lot of typing. Creating an alias in Bash (and most shells) is pretty easy.

To create an alias in Bash:

`alias NAME="COMMAND TO PERFORM"`

* How do you set the mail address of the root/a user?

`/etc/aliases`
--> `username user@domain`

* What does CTRL-c do?

Interrupt the process currently being run by sending a SIGINT to the process.

* What does CTRL-d do?

Sends an exit() to whatever process is running, but doesn’t interupt it. Commonly used to exit a shell.

* What does CTRL-z do?
Instead of interrupting the process like CTRL-c, CTRL-z will suspend the process and put it into the background. Be careful with this, as it may leave inactive processes lying around!

* What is in /etc/services?

A human readable mapping of what port common networked services typically listen on.

* How to redirect STDOUT and STDERR in bash? (> /dev/null 2>&1)
TDOUT goes to output 1. STDERR goes to output 2.

So one can run a command like cat file.txt 1> output.txt to redirect the standard output of the cat command to output.txt. Running cat file.txt > output.txt does the same thing.
If one wants to ignore an errors their command may throw, they can do something like command `2> /dev/null` to not see any errors printed out.

Interestingly, STDERR can be redirected into STDOUT using `2>&1`. That notation will take some [explaining](https://stackoverflow.com/a/13299397/7255394).

What 2>&1 means, is to make a copy of file descriptor 1 using file descriptor 2. So whenever the command outputs to STDERR the user will receive it in STDOUT. The example shows a clever way to get STDERR and STDOUT to swap.

* What is the difference between UNIX and Linux.

Linux ist ein Open-Source-Projekt, das von einer globalen Community von Entwicklern entwickelt wird, während Unix proprietär ist und von Unternehmen wie AT&T oder IBM kontrolliert wurde.
Lizenzen:
Linux ist frei verfügbar und unterliegt einer Open-Source-Lizenz wie der GNU General Public License (GPL), während Unix lizenziert ist und kostenpflichtig ist.
Kern:
Sowohl Linux als auch Unix haben ähnliche Kernel-Designs, aber der Linux-Kernel ist kleiner und weniger komplex als der Unix-Kernel.

* What is the difference between Telnet and SSH?

Telnet and SSH are both network protocols that allow for remote access and command execution on a computer, but SSH is significantly more secure. Telnet sends data in plain text, making it vulnerable to eavesdropping and hijacking, while SSH encrypts all data, including usernames and passwords, ensuring a secure connection. 

* Explain the three load averages and what do they indicate. What command can be used to view the load averages?
The three load averages in Linux represent the average number of processes waiting to run or in uninterruptible sleep (I/O wait) over the past 1, 5, and 15 minutes, respectively. These values indicate the system's overall workload and can be a sign of potential performance issues if they are high. A rule of thumb is that the load average of a server should not exceed the number of cores its processor has.

You can view the load averages using the `uptime` command. 

Can you name a lower-case letter that is not a valid option for GNU ls?
running `man ls` shows E is no option.


* What is a Linux kernel module?

The kernel is the low level code that bridges between the operating system and underlying hardware of a server. It is why we can say both RHEL and Ubuntu are “Linux” distros, but the OS is different.

* Walk me through the steps in booting into single user mode to troubleshoot a problem.

If the server does not boot correctly, one can boot into a shell using GRUB. When the server is booting up and the BIOS is still loading, press whatever key is prompted on the screen to enter the GRUB menu.

Once in the GRUB menu you can select “Advanced options” and select a kernel to boot into recovery mode. From here you can accept the prompt to open a root shell session.

Walk me through the steps you'd take to troubleshoot a 404 error on a web application you administer.

* What is ICMP protocol? Why do you need to use?
ICMP, or the Internet Control Message Protocol, is a network protocol used for error reporting and network diagnostics. It's essential for troubleshooting network connectivity issues, determining if data is reaching its destination, and identifying the causes of transmission failures. ICMP is also the foundation for tools like Ping and Traceroute.

# Medium Linux Questions:
What do the following commands do and how would you use them?

`tee`
`awk`
`tr`
`cut`
`tac`
`curl`
`wget`
`watch`
`head`
`tail`
`less`
`cat`
`touch`
`sar`
`netstat`
`tcpdump`
`lsof`

What does an & after a command do?

What does & disown after a command do?

What is a packet filter and how does it work?

What is Virtual Memory?

What is swap and what is it used for?

What is an A record, an NS record, a PTR record, a CNAME record, an MX record?

Are there any other RRs and what are they used for?

What is a Split-Horizon DNS?

What is the sticky bit?

What does the immutable bit do to a file?

What is the difference between hardlinks and symlinks? What happens when you remove the source to a symlink/hardlink?

What is an inode and what fields are stored in an inode?

How to force/trigger a file system check on next reboot?

What is SNMP and what is it used for?

What is a runlevel and how to get the current runlevel?

What is SSH port forwarding?

What is the difference between local and remote port forwarding?

What are the steps to add a user to a system without using useradd/adduser?

What is MAJOR and MINOR numbers of special files?

Describe the mknod command and when you'd use it.

Describe a scenario when you get a "filesystem is full" error, but 'df' shows there is free space.

Describe a scenario when deleting a file, but 'df' not showing the space being freed.

Describe how 'ps' works.

What happens to a child process that dies and has no parent process to wait for it and what’s bad about this?

Explain briefly each one of the process states.

How to know which process listens on a specific port?

What is a zombie process and what could be the cause of it?

You run a bash script and you want to see its output on your terminal and save it to a file at the same time. How could you do it?

Explain what echo "1" > /proc/sys/net/ipv4/ip_forward does.

Describe briefly the steps you need to take in order to create and install a valid certificate for the site https://foo.example.com/.
Can you have several HTTPS virtual hosts sharing the same IP?

What is a wildcard certificate?

Which Linux file types do you know?

What is the difference between a process and a thread? And parent and child processes after a fork system call?

What is the difference between exec and fork?

What is "nohup" used for?

What is the difference between these two commands?

myvar=hello
export myvar=hello
How many NTP servers would you configure in your local ntp.conf?

What does the column 'reach' mean in ntpq -p output?

You need to upgrade kernel at 100-1000 servers, how you would do this?

How can you get Host, Channel, ID, LUN of SCSI disk?

How can you limit process memory usage?

What is bash quick substitution/caret replace(^x^y)?

Do you know of any alternative shells? If so, have you used any?

What is a tarpipe (or, how would you go about copying everything, including hardlinks and special files, from one server to another)?

How can you tell if the httpd package was already installed?

How can you list the contents of a package?

How can you determine which package is better: openssh-server-5.3p1-118.1.el6_8.x86_64 or openssh-server-6.6p1-1.el6.x86_64 ?

Can you explain to me the difference between block based, and object based storage?

# Hard Linux Questions:

What is a tunnel and how you can bypass a http proxy?

What is the difference between IDS and IPS?

What shortcuts do you use on a regular basis?

What is the Linux Standard Base?

What is an atomic operation?

Your freshly configured http server is not running after a restart, what can you do?

What kind of keys are in ~/.ssh/authorized_keys and what it is this file used for?

I've added my public ssh key into authorized_keys but I'm still getting a password prompt, what can be wrong?

Did you ever create RPM's, DEB's or solaris pkg's?

What does :(){ :|:& };: do on your system?

How do you catch a Linux signal on a script?

Can you catch a SIGKILL?

What's happening when the Linux kernel is starting the OOM killer and how does it choose which process to kill first?

Describe the linux boot process with as much detail as possible, starting from when the system is powered on and ending when you get a prompt.

What's a chroot jail?

When trying to umount a directory it says it's busy, how to find out which PID holds the directory?

What's LD_PRELOAD and when it's used?

You ran a binary and nothing happened. How would you debug this?

What are cgroups? Can you specify a scenario where you could use them?

How can you remove/delete a file with file-name consisting of only non-printable/non-type-able characters?

How can you increase or decrease the priority of a process in Linux?