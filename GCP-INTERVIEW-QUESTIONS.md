https://github.com/chassing/linux-sysadmin-interview-questions
https://www.reddit.com/r/leetcode/comments/1fv4vko/senior_systems_development_engineer_at_google/
https://github.com/gracco/sysadmin-interview-questions


## General Questions

What did you learn yesterday/this week?

Talk about your preferred development/administration environment. (OS, Editor, Browsers, Tools etc.)

Tell me about the last major Linux project you finished.

Tell me about the biggest mistake you've made in [some recent time period] and how you would do it differently today. What did you learn from this experience?

Why we must choose you?

* What function does DNS play on a network?
The Domain Namer Server resolves  a domain name (www.google.com) to obtain an IP address. DNS is used to resolve a domain name to obtain an IP address.

* What is HTTP?
HTTP stands for Hypertext Transfer Protocol. It's a protocol that defines how information is exchanged between web servers and web browsers. Essentially, it's the foundation of the World Wide Web, enabling websites to send and receive information like web pages, images, and videos.

* What is an HTTP proxy and how does it work?
An HTTP proxy is a server that acts as an intermediary between a client (like a web browser) and a web server. It forwards HTTP requests from the client to the server and sends the server's response back to the client. This allows for various functions like content filtering, IP address masking, and caching, enhancing security and performance.

* Describe briefly how HTTPS works.
As the name suggests, hypertext transfer protocol secure (HTTPS) is a more secure version or an extension of HTTP. In HTTPS, the browser and server establish a secure, encrypted connection before transferring data. It uses encryption to protect data transmitted between a web browser and a website, making it safer for sharing sensitive information like passwords and credit card details. HTTPS is a critical component for securing websites and online transactions. HTTPS URLs begin with “https://”.


* What is SMTP? Give the basic scenario of how a mail message is delivered via SMTP.
SMTP, or Simple Mail Transfer Protocol, is the communication protocol used for sending email messages over the internet. In essence, it's the set of rules that govern how mail servers exchange email between themselves. When you send an email, your email client uses SMTP to connect to your outgoing mail server, which then uses SMTP to route the message to the recipient's mail server. 

Here's a basic scenario of how an email is delivered via SMTP:

1. Sender Initiates Connection:
The sender's email client initiates a connection to the sender's mail server using SMTP. 

2. Email Transmission:
The sender's email client sends the email message, including sender and recipient addresses, to the mail server. 

3. Mail Server Identification:
The mail server identifies the recipient's domain using the Domain Name System (DNS) to determine the recipient's mail server. 

4. Routing:
The mail server routes the email to the recipient's mail server, potentially through a chain of intermediate servers. 

5. Delivery to Recipient's Server:
The recipient's mail server receives the email. 

6. Inbox Placement:
The recipient's mail server stores the email and makes it available for the recipient to retrieve using protocols like POP or IMAP. 

What is RAID? What is RAID0, RAID1, RAID5, RAID10?

RAID, or Redundant Array of Independent Disks, is a storage technology that combines multiple physical disk drives into a single logical unit. RAID offers enhanced performance and fault tolerance by distributing data across multiple disks. RAID 0 (striping) increases read and write speeds but lacks redundancy. RAID 1 (mirroring) duplicates data, offering high data availability but reduced storage capacity. RAID 5 (striped parity) balances performance and fault tolerance. RAID 10 (stripe of mirrors) combines the benefits of RAID 1 and RAID 0 for both speed and redundancy. 

RAID Levels Explained:
### RAID 0 (Striping):
Divides data into stripes and distributes them across multiple drives, improving read and write speeds but offering no redundancy. If one drive fails, the entire data set is lost. 

### RAID 1 (Mirroring):
Creates an exact copy of the data on each drive in the array. If one drive fails, the other can take over, ensuring data availability. 

### RAID 5 (Striped Parity):
Distributes data and parity information across multiple drives, offering a balance between performance and fault tolerance. It can tolerate one drive failure.

### RAID 10 (Stripe of Mirrors):
Combines RAID 1 and RAID 0 by creating a RAID 1 array of mirrors and then striping those mirrors. This provides both speed and redundancy, allowing the system to continue functioning even if multiple drives fail. 

### RAID 50 (Nested RAID 5/0):
Combines RAID 5's distributed parity with RAID 0's striping. It requires a minimum of six drives, offering improved write performance, increased data protection, and faster rebuilds compared to RAID 5. 

* What is a level 0 backup? What is an incremental backup?
A level 0 incremental backup, which copies all blocks in the data file, is used as a starting point for an incremental backup strategy.

* Describe the general file system hierarchy of a Linux system.
you can find some information via https://www.geeksforgeeks.org/linux-file-hierarchy-structure/

* Which are the differences between public and private SSH keys?
RSA (Rivest–Shamir–Adleman)  ist ein asymmetrisches Verschlüsselungsverfahren, das Public-Key-Kryptographie verwendet. Es basiert auf der mathematischen Tatsache, dass die Multiplikation zweier großer Primzahlen leicht ist, aber die Faktorisierung des Produkts dieser Primzahlen sehr schwierig. RSA wird verwendet, um Nachrichten zu verschlüsseln und digitale Signaturen zu erstellen. 
Wie RSA funktioniert:

1. Schlüsselgenerierung:

RSA erfordert ein Schlüsselpaar, bestehend aus einem öffentlichen und einem privaten Schlüssel.

2. Verschlüsselung:
Der öffentliche Schlüssel wird verwendet, um die Nachricht zu verschlüsseln.

3. Entschlüsselung:
Der private Schlüssel wird verwendet, um die verschlüsselte Nachricht zu entschlüsseln.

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

Use 'man+ COMMAND' to find the description and Synopsis of the command.

`tee`: 

tee – duplicate standard input

SYNOPSIS
     `tee [-ai] [file ...]`

`awk`:

allows scanning of input (file or STDIN) for patterns. Useful for things like retrieving the nth column from a CSV file.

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

* What does an & after a command do?
If a command is terminated by the control operator &, the shell executes the command in the background in a subshell. [...] The shell does not wait for the command to finish, and the return status is 0 (true). [...]

It is listed with jobs and can be accessed using %n (where n is the job number).

It can be turned into a foreground job using fg, in which case it continues as if you would not have used & on it (and if it was stopped due to trying to read from standard input, it now can proceed to read from the terminal).

If the shell received a SIGHUP, it also sends a SIGHUP to the process. Depending on the shell and possibly on options set for the shell, when terminating the shell it will also send a SIGHUP to the process.


* What does & disown after a command do?
Now disown removes the job from the shell's job list, so all the subpoints above don't apply any more (including the process being sent a SIGHUP by the shell). 

* What is a packet filter and how does it work?

A packet filter is a network security tool, often part of a firewall, that inspects the header of each data packet and uses that information to decide whether to allow or block the packet from passing through. It operates at the network layer (Layer 3) of the OSI model. Packet filters examine elements like source and destination IP addresses, port numbers, and protocols to determine if a packet matches a predefined set of rules.

How it works:
1. Packet Reception:
The packet filter receives a data packet from the network.

2. Header Inspection:
It examines the packet's header, extracting information such as source and destination IP addresses, port numbers, and the transport protocol (TCP, UDP, ICMP).

3. Rule Matching:
The packet filter compares the extracted information against a set of pre-defined rules.

4. Decision Making:
Based on the rule matching, the filter makes a decision:
Accept (allow): If the packet matches an allowed rule, it's permitted to pass through. 
Drop (block): If the packet matches a blocked rule, it's rejected and discarded.

5. Packet Forwarding/Discarding:
The filter either forwards the accepted packet to its destination or discards the blocked packet. 
What Is a Packet Filtering Firewall? - Palo Alto Networks
A packet filtering firewall is a network security device that filters incoming and outgoing network packets based on a predefined ...

paloaltonetworks.co.uk
What is packet filtering? – TechTarget Definition
Packet filtering is the process of passing or blocking data packets at a network interface by a firewall based on source and desti...

What is Virtual Memory?
Virtual memory is a memory management technique where the operating system uses secondary storage (like a hard drive or SSD) to extend the available RAM, allowing programs to run even if they require more memory than is physically available. It effectively creates a "virtual" memory space larger than the physical RAM, enabling multitasking and running larger programs. 

* What is swap and what is it used for?

In Linux, swap is a space on a hard drive or a special file used to extend virtual memory when physical RAM is full. It acts as an extension to RAM, allowing the system to hold inactive memory pages on disk when RAM is exhausted. This helps prevent system crashes or slowdowns when memory pressure is high. 

Swapping:
When RAM is full, the system moves inactive memory pages (which are not currently in use) to the swap space on the hard drive. This frees up RAM for active processes. 

* What is an A record, an NS record, a PTR record, a CNAME record, an MX record?

A Record (Address Record):
An A record is a fundamental DNS record that associates a domain name (like "example.com") with an IPv4 address (e.g., 192.168.1.1). This allows browsers and other applications to find the server hosting the domain.

NS Record (Nameserver Record):
An NS record lists the nameservers that are authoritative for a specific domain. These nameservers hold the DNS records for that domain, including A records and other types.

PTR Record (Pointer Record):
PTR records are the reverse of A records. While A records map a domain to an IP address, PTR records map an IP address back to a domain name. This is used for reverse DNS lookups, often for anti-spam purposes.

CNAME Record (Canonical Name Record):
A CNAME record creates an alias, or a shortcut, for a domain or subdomain. For example, a CNAME could point "www.example.com" to "example.com". 

MX Record (Mail Exchange Record):
An MX record specifies which mail servers are responsible for handling email for a domain. This information is used to route incoming emails to the correct mail server. 

* Are there any other RRs and what are they used for?

HINFO (Host Information): Provides information about the type of computer and operating system a host uses.

IPSECKEY: Used to store IPsec key materials.

KEY: A generic key record, used for various purposes. 

What is a Split-Horizon DNS?
Split-Horizon DNS is a technique where different DNS zone data is returned depending on the source IP address of the query. This allows for different DNS resolutions for internal and external users of the same domain, often used to hide internal resources from external access. 
Here's a more detailed explanation:

Purpose:

Split-Horizon DNS provides distinct DNS responses to different network users, enabling security and privacy. 
Internal vs. External:
Internal network users might receive records pointing to private IP addresses, while external users (like those on the public internet) receive records pointing to external, public IP addresses. 

* What is the sticky bit?
The sticky bit is a special permission flag in Unix-like systems that, when applied to a directory, restricts file deletion or renaming within that directory to the file's owner, the directory's owner, or the root user. It essentially prevents anyone else from deleting files they don't own, even if they have write permissions to the directory. 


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

* What is a wildcard certificate?

A wildcard certificate is an SSL/TLS certificate that can secure a main domain and an unlimited number of its subdomains using a single certificate. This means you can protect multiple subdomains like www.example.com, blog.example.com, and shop.example.com with just one certificate instead of needing separate certificates for each. 

Which Linux file types do you know?
Linux files are categorized into three main types: regular files, directories, and special files. Regular files are the most common, containing text, data, or executable instructions. Directories are file types used to store other files and directories, organizing the file system hierarchically. Special files represent hardware devices or other system resources. 
Here's a more detailed look:

_Regular Files:_
These are the standard files you're most likely to encounter, containing data, documents, scripts, or executable programs. They are represented by a "-" in the long listing format (ls -l). 

Long List Format `-`

_Directories:_
While also considered a file type, directories are used to organize other files and directories within the file system. They are represented by a "d" in the long listing format. 

Long List Format `d`

_Special Files:_
This category includes device files, symbolic links, pipes, and sockets. 
Device Files: These represent hardware devices, such as hard drives, keyboards, or printers, allowing the system to interact with them. 
Block Device Files: Handle data in blocks, like hard drives. 
Character Device Files: Handle data one character at a time, like keyboards and mice. 

Long List Format `-`

Block file(`b`)
Character device file(`c`)
Named pipe file or just a pipe file(`p`)
Symbolic link file(`l`)
Socket file(`s`)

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