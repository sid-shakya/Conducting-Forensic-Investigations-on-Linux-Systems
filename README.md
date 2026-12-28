# Conducting Forensic Investigations on Linux Systems

## Objective

This project showed how a digital forensics examiner investigates a Linux computer. Linux stores much of its activity in system directories, log files, and command output, so careful review of those sources can reveal what happened on a system. I explored a live Linux system and then analyzed a Linux drive image to find login attempts, software installations, USB device connections, printed files, and disk imaging activity. The work showed how an examiner rebuilds a timeline of user actions from the traces a system leaves behind.

## Skills Learned

- Navigating key Linux directories such as `/bin`, `/etc`, `/var`, and `/proc` to find evidence.
- Using shell commands such as `dmesg`, `fsck`, `history`, `ps`, and `file` to collect system information.
- Reading system logs such as `kern.log` and `auth.log` to find login activity and system events.
- Tracing login attempts by user, time, source IP address, and port.
- Identifying suspicious software from package installation records.
- Connecting USB device history and printer logs to a timeline of user activity.
- Recognizing disk imaging activity, such as a `dd` command, as a sign that evidence was copied.

## Tools Used

- **Linux shell** for running forensic commands such as `dmesg`, `fsck`, `history`, `ps`, and `file`.
- **Linux log files** (`kern.log`, `auth.log`, and the printer log) as the main evidence sources.
- **Forensic drive image viewer** for browsing the drive image and reading its records in Text View. The exact tool was not named in the lab.

## Steps

### Part 1: Explore a Live Linux System

I looked at the main Linux directories to understand how the system is organized and to find files that could be evidence.

![Ref 1: Contents of the /bin directory](images/ref1.png)

*Ref 1: Contents of the `/bin` directory, which holds core command programs.*

![Ref 2: Contents of the /etc directory](images/ref2.png)

*Ref 2: Contents of the `/etc` directory, which holds system configuration files.*

![Ref 3: Contents of the /var directory](images/ref3.png)

*Ref 3: Contents of the `/var` directory, which holds logs and changing system data.*

![Ref 4: Contents of the /proc directory](images/ref4.png)

*Ref 4: Contents of the `/proc` directory, which shows live information about running processes.*

### Part 2: Use Linux Shell Commands for Forensic Investigations

I ran shell commands to collect information about the system's state and activity.

![Ref 5: Results of the dmesg command](images/ref5.png)

*Ref 5: Kernel messages from the `dmesg` command.*

![Ref 6: Results of the fsck command](images/ref6.png)

*Ref 6: File system check results from the `fsck` command.*

![Ref 7: Results of the history command](images/ref7.png)

*Ref 7: Command history from the `history` command.*

![Ref 8: Running processes](images/ref8.png)

*Ref 8: Processes running on the system at the time of collection.*

![Ref 9: Results of the file command](images/ref9.png)

*Ref 9: File type results from the `file` command.*

### Part 3: Retrieve Log Files on a Live Linux System

I checked the system logs for records of kernel events and user logins.

![Ref 10: Records in the kern.log file](images/ref10.png)

*Ref 10: Kernel log records from `kern.log`.*

![Ref 11: Records in the auth.log file](images/ref11.png)

*Ref 11: Authentication log records from `auth.log`.*

### Part 4: Identify Login Attempts on a Linux Drive Image

I reviewed the authentication records on the drive image and found two non-root users who attempted to log in from the same source IP address. One user made 11 attempts on June 11 between 00:57 and 05:06. The other made 5 attempts on the same day between 05:07 and 05:39. The second user's most recent successful login was at 05:23:03 on June 11.

### Part 5: Identify Software Installations on a Linux Drive Image

I reviewed the packages installed with `apt-get` and checked each one for suspicious activity. Most were normal tools, but `logkeys` stood out because it is a keylogger, which records what a user types.

### Part 6: Identify External Drive Attachments on a Linux Drive Image

I found when a USB storage device was connected to the system and recorded its serial number. The device was connected on June 10 at 10:24:12.

![Ref 12: Printer log showing recently printed files](images/ref12.png)

*Ref 12: Printer log showing files recently sent to the printer.*

![Ref 13: dd command record in Text View](images/ref13.png)

*Ref 13: Record of the `dd` command, which shows a disk image was made.*
