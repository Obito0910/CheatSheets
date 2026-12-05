# 🐧 Linux Commands Cheat Sheet

> **484+ commands** · each command explained in plain English with ready-to-use examples.  
> Press `Ctrl+F` to search. ⚠ marks commands that can be dangerous.

## 📑 Contents

- [Files & Directories](#files-directories) (39)
- [Text Processing & Editing](#text-processing-editing) (45)
- [System Monitoring & Management](#system-monitoring-management) (45)
- [Users & Permissions](#users-permissions) (34)
- [Networking](#networking) (53)
- [Disk & File System](#disk-file-system) (24)
- [Compression & Archiving](#compression-archiving) (25)
- [Process Management](#process-management) (24)
- [System Configuration](#system-configuration) (43)
- [Package Management](#package-management) (12)
- [Scripting & Programming](#scripting-programming) (31)
- [Backup & Checksums](#backup-checksums) (10)
- [Help & Misc Utilities](#help-misc-utilities) (86)
- [Bonus: CTF / Security One-Liners](#bonus-ctf-security-one-liners) (13)

---

## Files & Directories

### `ls`
Lists files and folders in a directory. -l for details, -a for hidden files, -h for human-readable sizes.

```bash
ls
ls -la  # hidden files + permissions
ls -lh /home  # sizes in KB/MB
```

### `cd`
Changes the current directory. .. goes up one level, ~ is home, - is the previous directory.

```bash
cd /home/user
cd ..
cd ~/Documents
cd -
```

### `pwd`
Prints the full path of the directory you are currently in.

```bash
pwd
```

### `mkdir`
Creates a new directory. -p creates nested directories in one go.

```bash
mkdir newdir
mkdir -p project/src/main
mkdir -m 755 public
```

### `touch`
Creates an empty file, or updates the timestamp of an existing one.

```bash
touch file.txt
touch file1.txt file2.txt
touch -t 202401010000 oldfile.txt
```

### `cp`
Copies files or directories. Use -r for directories.

```bash
cp file.txt backup/
cp -r directory/ backup/
cp -p file.txt preserved.txt  # keep permissions/timestamps
```

### `mv`
Moves or renames files (both jobs use the same command).

```bash
mv old.txt new.txt
mv file.txt /tmp/
mv *.txt archive/
```

### `rm`
⚠ Deletes files or directories. There is no recycle bin, so it cannot be undone. -r recursive, -f force, -i ask first.

```bash
rm file.txt
rm -rf directory/  # ⚠ dangerous, double-check the path
rm -i *.txt
```

### `ln`
Creates links. -s makes a symbolic link (like a shortcut); without -s it makes a hard link.

```bash
ln -s /usr/bin/python3 python
ln file.txt hardlink.txt
ln -sf /new/path link
```

### `cat`
Prints a file's contents to the screen, or concatenates several files.

```bash
cat file.txt
cat file1.txt file2.txt
cat file.txt | grep pattern
```

### `less`
Views a large file page by page. Press / to search and q to quit.

```bash
less file.txt
less +F /var/log/app.log  # follow live
less -N code.py  # line numbers
```

### `more`
A simple pager, the older and smaller sibling of less.

```bash
more file.txt
more +10 file.txt
```

### `tree`
Shows the directory structure as a tree.

```bash
tree
tree -L 2  # 2 levels only
tree -d -L 1  # directories only
```

### `du`
Disk usage: how much space files and folders take.

```bash
du -sh /home
du -h --max-depth=1
du -ah | sort -h
```

### `df`
Shows free and used space on each mounted filesystem.

```bash
df -h
df -h /
df -i  # inodes
```

### `stat`
Shows detailed file info: size, permissions, owner, access/modify times.

```bash
stat file.txt
stat -c '%A %n' *
stat -f /
```

### `find`
Searches for files by name, type, size, time, permissions and more. Very powerful.

```bash
find . -name '*.txt'
find /home -type f -size +100M
find . -mtime -7  # modified in last 7 days
find / -perm -4000 2>/dev/null  # SUID files
```

### `locate`
Very fast file search using a prebuilt database (run updatedb first).

```bash
locate passwd
locate -i '*.pdf'
locate -c nginx
```

### `updatedb`
Refreshes the database used by locate.

```bash
sudo updatedb
```

### `which`
Shows the path of the executable that would run for a command.

```bash
which python
which -a python3
which ls
```

### `whereis`
Locates the binary, source and man page of a command.

```bash
whereis python
whereis -b ls
whereis -m passwd
```

### `file`
Identifies what type a file really is, without trusting its extension. Very useful in CTFs.

```bash
file document.pdf
file -i image.jpg
file -b script.sh
```

### `od`
Dumps a file in octal or hex.

```bash
od -c file.bin
od -A x -t x1z file.bin
```

### `mktemp`
Creates a safe temporary file or directory.

```bash
mktemp
mktemp -d
```

### `basename`
Strips the directory part and returns just the file name.

```bash
basename /etc/passwd
basename file.txt .txt
```

### `dirname`
Returns only the directory part of a path.

```bash
dirname /etc/passwd
```

### `dirs`
Shows the directory stack (used with pushd/popd).

```bash
pushd /tmp
dirs -v
popd
```

### `mc`
Midnight Commander, a two-panel terminal file manager.

```bash
mc
```

### `readlink`
Shows where a symbolic link points.

```bash
readlink link
readlink -f link  # fully resolved path
```

### `rename`
Renames many files at once using a pattern.

```bash
rename 's/.txt/.md/' *.txt
```

### `rmdir`
Removes empty directories only.

```bash
rmdir emptydir
```

### `shred`
⚠ Securely deletes a file by overwriting it several times, so it cannot be recovered.

```bash
shred -u -n 3 secret.txt
```

### `chattr`
Changes file attributes. +i makes a file immutable (even root cannot delete it).

```bash
sudo chattr +i important.conf
sudo chattr -i important.conf
```

### `lsattr`
Lists file attributes.

```bash
lsattr file.txt
```

### `cksum`
Prints a CRC checksum, used for integrity checks.

```bash
cksum file.txt
```

### `cmp`
Compares two files byte by byte (works for binary files too).

```bash
cmp file1 file2
```

### `tee`
Writes output to the screen and to a file at the same time.

```bash
ls | tee out.txt
echo hi | tee -a out.txt  # append
```

### `read`
Reads user input into a variable (used in scripts).

```bash
read -p 'Name? ' name
echo $name
```

### `mtools`
A set of tools for DOS/FAT disk images: mcopy, mdel, mdir, mmove, mtype, mformat, mlabel, mattrib, mmd, mrd, mdu, mzip and more.

```bash
mdir -i disk.img ::
mcopy -i disk.img file.txt ::
```

---

## Text Processing & Editing

### `grep`
Searches text for a pattern. -i ignore case, -r recursive, -n line numbers, -v invert match.

```bash
grep 'pattern' file.txt
grep -r 'error' /var/log/
grep -i 'warning' *.log
grep -rn 'password' .
```

### `egrep`
grep with extended regular expressions (same as grep -E).

```bash
egrep 'cat|dog' file.txt
```

### `fgrep`
Searches for fixed strings, not regex (same as grep -F). Fast.

```bash
fgrep 'a.b' file.txt
```

### `sed`
Stream editor: find and replace, delete or print lines.

```bash
sed 's/old/new/g' file.txt
sed -n '10,20p' file.txt
sed -i.bak 's/old/new/g' file.txt  # edit in place + backup
```

### `awk`
A language for column/field based text processing.

```bash
awk '{print $1}' file.txt
awk -F: '{print $1}' /etc/passwd
awk '/pattern/ {print $0}' file.txt
```

### `gawk`
The GNU version of awk, same usage.

```bash
gawk '{sum+=$1} END {print sum}' nums.txt
```

### `cut`
Extracts columns or characters from each line.

```bash
cut -d: -f1 /etc/passwd
cut -c1-10 file.txt
cut -f2,4 data.tsv
```

### `paste`
Joins lines of several files side by side.

```bash
paste file1.txt file2.txt
paste -d',' file1.txt file2.txt
paste -s file.txt
```

### `sort`
Sorts lines. -n numeric, -r reverse, -k sort by column.

```bash
sort file.txt
sort -n numbers.txt
sort -r -k2 data.txt
```

### `uniq`
Removes or counts duplicate adjacent lines (sort first).

```bash
sort file.txt | uniq
uniq -c file.txt  # with counts
```

### `tr`
Translates or deletes characters.

```bash
tr '[:lower:]' '[:upper:]' < file.txt
tr -d '\n' < file.txt
tr -s ' ' < file.txt
```

### `head`
Shows the first lines of a file (10 by default).

```bash
head file.txt
head -n 20 file.txt
head -c 100 file.txt
```

### `tail`
Shows the last lines of a file. -f follows a live log.

```bash
tail file.txt
tail -f /var/log/app.log
tail -n 50 file.txt
```

### `tac`
The reverse of cat: prints lines from last to first.

```bash
tac file.txt
```

### `wc`
Counts lines, words and bytes.

```bash
wc file.txt
wc -l file.txt
wc -w *.txt
```

### `diff`
Shows the differences between two files.

```bash
diff file1.txt file2.txt
diff -u old.txt new.txt
diff -r dir1/ dir2/
```

### `sdiff`
Compares two files side by side.

```bash
sdiff file1 file2
```

### `diff3`
Compares or merges three files.

```bash
diff3 mine older yours
```

### `patch`
Applies (or reverts) the changes from a diff file.

```bash
patch -p1 < update.patch
patch file.txt < diff.patch
patch -R file.txt < diff.patch
```

### `diffstat`
Summarizes a patch or diff (how many lines changed).

```bash
diff -u a b | diffstat
```

### `split`
Splits a large file into smaller pieces.

```bash
split -l 1000 largefile.txt part_
split -b 1M file.bin part_
split -n 5 file.txt
```

### `csplit`
Splits a file at lines matching a pattern.

```bash
csplit file.txt '/pattern/' '{*}'
```

### `join`
Joins two files on a common field (like a database join).

```bash
join file1.txt file2.txt
join -t: file1.txt file2.txt
```

### `comm`
Compares two sorted files: unique and common lines.

```bash
comm file1 file2
comm -12 file1 file2  # common lines only
```

### `fmt`
Reformats text to a given width.

```bash
fmt -w 60 file.txt
```

### `fold`
Wraps long lines at a given width.

```bash
fold -w 80 file.txt
```

### `expand`
Converts tabs to spaces.

```bash
expand file.txt
```

### `unexpand`
Converts spaces to tabs.

```bash
unexpand -a file.txt
```

### `col`
Filters text for tabular output and strips escape sequences.

```bash
man ls | col -b > ls.txt
```

### `colrm`
Removes columns from text.

```bash
colrm 5 10 < file.txt
```

### `column`
Formats text into neat table columns.

```bash
column -t file.txt
mount | column -t
```

### `rev`
Reverses each line. Handy for CTFs.

```bash
echo hello | rev
```

### `look`
Finds words that start with a prefix in a sorted file or dictionary.

```bash
look pass
```

### `expr`
Does small math or string operations.

```bash
expr 5 + 3
expr length hello
```

### `spell`
Basic spell checker.

```bash
spell file.txt
```

### `aspell`
A better, interactive spell checker.

```bash
aspell check file.txt
```

### `ispell`
Interactive spell checker.

```bash
ispell file.txt
```

### `indent`
Formats C source code.

```bash
indent -kr main.c
```

### `dos2unix`
Converts Windows line endings (CRLF) to Linux (LF).

```bash
dos2unix file.txt
```

### `unix2dos`
Converts Linux line endings to Windows format.

```bash
unix2dos file.txt
```

### `vi`
Terminal text editor. i to insert, Esc then :wq to save and quit, :q! to quit without saving.

```bash
vi file.txt
vim file.txt
```

### `ed`
The classic line editor.

```bash
ed file.txt
```

### `ex`
Line mode of vi, handy for scripted edits.

```bash
ex -s file.txt
```

### `emacs`
A powerful extensible editor. Ctrl-x Ctrl-s saves, Ctrl-x Ctrl-c exits.

```bash
emacs file.txt
emacs -nw file.txt
```

### `nano`
Beginner-friendly editor. Ctrl-O saves, Ctrl-X exits. (pico, jed and joe are similar editors.)

```bash
nano file.txt
```

---

## System Monitoring & Management

### `top`
Live process list showing what is using CPU and RAM. Press q to quit.

```bash
top
top -u username
top -p 1234
```

### `htop`
A colourful, interactive version of top.

```bash
htop
```

### `ps`
Prints a snapshot of running processes.

```bash
ps aux
ps aux | grep nginx
ps -ef
```

### `free`
Shows RAM and swap usage.

```bash
free
free -h
free -m
```

### `uname`
Shows system and kernel information.

```bash
uname
uname -a
uname -r
```

### `uptime`
Shows how long the system has been running, plus load average.

```bash
uptime
```

### `lsof`
Lists open files and network connections, and which process owns them.

```bash
lsof -i :8080
lsof -u username
lsof /var/log/app.log
```

### `vmstat`
Reports memory, CPU and I/O statistics.

```bash
vmstat
vmstat 1 5
vmstat -s
```

### `iostat`
Reports CPU and disk I/O statistics.

```bash
iostat
iostat -x 1
iostat -d 2
```

### `mpstat`
Shows usage for each CPU core.

```bash
mpstat -P ALL 1
```

### `sar`
Collects and reports system activity history.

```bash
sar -u 1 3
```

### `dstat`
CPU, disk, network and memory stats in one view.

```bash
dstat -cdngy
```

### `iotop`
Shows which processes are using the most disk I/O.

```bash
sudo iotop
```

### `dmesg`
Prints kernel messages (hardware and driver events, errors).

```bash
dmesg
dmesg | tail -20
dmesg | grep error
```

### `journalctl`
Reads systemd logs.

```bash
journalctl -xe
journalctl -u nginx
journalctl -f
```

### `lshw`
Detailed hardware information.

```bash
sudo lshw -short
```

### `lsusb`
Lists connected USB devices.

```bash
lsusb
```

### `lsblk`
Lists block devices (disks and partitions) as a tree.

```bash
lsblk
```

### `lspci`
Lists PCI devices (GPU, network card, etc.).

```bash
lspci
```

### `dmidecode`
Reads BIOS, motherboard and RAM hardware information.

```bash
sudo dmidecode -t memory
```

### `arch`
Prints the CPU architecture (x86_64 etc.).

```bash
arch
```

### `pidof`
Finds the PID of a process by name.

```bash
pidof nginx
```

### `pstree`
Shows processes as a parent-child tree.

```bash
pstree -p
```

### `pmap`
Shows the memory map of a process.

```bash
pmap 1234
```

### `tload`
Draws a load average graph in the terminal.

```bash
tload
```

### `procinfo`
Shows system information read from /proc.

```bash
procinfo
```

### `watch`
Runs a command repeatedly and refreshes its output.

```bash
watch -n 1 df -h
watch -n 2 'ps aux | grep nginx'
watch -d free -h
```

### `time`
Measures how long a command takes to run.

```bash
time ls -R /
time python script.py
```

### `date`
Shows or formats the date and time.

```bash
date
date +'%Y-%m-%d'
date -d 'tomorrow'
```

### `cal`
Shows a calendar in the terminal.

```bash
cal
cal 2026
cal -3
```

### `logrotate`
Rotates and compresses old log files.

```bash
sudo logrotate -f /etc/logrotate.conf
```

### `swatch`
Watches log files and sends alerts on matching events.

```bash
swatch --config-file=swatch.conf --tail-file=/var/log/syslog
```

### `w`
Shows who is logged in and what they are doing.

```bash
w
```

### `shutdown`
⚠ Shuts the system down now or at a scheduled time.

```bash
sudo shutdown now
sudo shutdown +10
sudo shutdown -c  # cancel
```

### `halt`
⚠ Halts the system.

```bash
sudo halt
```

### `poweroff`
⚠ Powers the system off.

```bash
sudo poweroff
```

### `reboot`
⚠ Restarts the system.

```bash
sudo reboot
```

### `suspend`
Puts the system to sleep.

```bash
systemctl suspend
```

### `exit`
Exits the shell. In scripts it sets an exit code (0 = success, non-zero = error).

```bash
exit
exit 1
```

### `logout`
Logs out of a login shell.

```bash
logout
```

### `login`
Starts a new login session.

```bash
login
```

### `logname`
Prints the original login name.

```bash
logname
```

### `vlock`
Locks the terminal.

```bash
vlock
```

### `rlogin`
Old, insecure remote login. Use ssh instead.

```bash
rlogin host
```

### `rsh`
Old, insecure remote shell. Use ssh instead.

```bash
rsh host ls
```

---

## Users & Permissions

### `whoami`
Prints the user you are currently logged in as.

```bash
whoami
```

### `id`
Shows user ID, group ID and group memberships.

```bash
id
id username
id -u
```

### `who`
Shows who is currently logged in.

```bash
who
who -u
who -b
```

### `users`
Prints the names of logged-in users.

```bash
users
```

### `groups`
Shows which groups a user belongs to.

```bash
groups
groups username
```

### `last`
Shows the history of past logins.

```bash
last
```

### `lastb`
⚠ Shows failed login attempts (useful for spotting brute force).

```bash
sudo lastb
```

### `finger`
Shows information about a user.

```bash
finger username
```

### `useradd`
Creates a new user (low-level tool).

```bash
sudo useradd -m newuser
sudo useradd -m -s /bin/bash user
sudo useradd -m -G sudo user
```

### `adduser`
Friendly, interactive user creation (Debian/Ubuntu/Kali).

```bash
sudo adduser newuser
sudo adduser --disabled-password user
sudo adduser --gecos '' user
```

### `userdel`
Deletes a user. -r also removes the home directory.

```bash
sudo userdel olduser
sudo userdel -r olduser
```

### `usermod`
Modifies a user account. -aG adds the user to a group.

```bash
sudo usermod -aG sudo username
sudo usermod -s /bin/bash username
sudo usermod -L username  # lock account
```

### `groupadd`
Creates a new group.

```bash
sudo groupadd developers
```

### `groupdel`
Deletes a group.

```bash
sudo groupdel developers
```

### `groupmod`
Changes a group's name or GID.

```bash
sudo groupmod -n newname oldname
```

### `gpasswd`
Manages group membership.

```bash
sudo gpasswd -a user group
sudo gpasswd -d user group
```

### `newgrp`
Switches your current group.

```bash
newgrp developers
```

### `passwd`
Changes a password.

```bash
passwd
sudo passwd username
passwd -S username
```

### `chage`
Manages password expiry policies.

```bash
sudo chage -l username
sudo chage -M 90 username
```

### `chpasswd`
Sets many passwords in batch mode.

```bash
echo 'user:pass' | sudo chpasswd
```

### `chfn`
Changes a user's full name and contact info.

```bash
chfn
```

### `chsh`
Changes the default login shell.

```bash
chsh -s /bin/zsh
```

### `chown`
Changes the owner of a file.

```bash
sudo chown user:group file.txt
sudo chown -R user:group directory/
sudo chown user file.txt
```

### `chgrp`
Changes the group of a file.

```bash
sudo chgrp developers file.txt
sudo chgrp -R developers directory/
```

### `chmod`
Changes permissions. r=4 w=2 x=1, so 755 = rwxr-xr-x.

```bash
chmod 755 script.sh
chmod +x script.sh
chmod -R 644 directory/
chmod u+s file  # set SUID
```

### `umask`
Sets the default permission mask for new files.

```bash
umask
umask 022
umask -S
```

### `sudo`
Runs a command as another user (usually root).

```bash
sudo apt update
sudo -u user command
sudo -i
sudo -l  # list what you may run
```

### `su`
Switches user. su - loads that user's full environment.

```bash
su - username
su -
su -c 'command' root
```

### `grpck`
Checks the integrity of the group files.

```bash
sudo grpck
```

### `pwconv`
Converts passwords to use /etc/shadow.

```bash
sudo pwconv
```

### `pwunconv`
Moves shadow passwords back into /etc/passwd.

```bash
sudo pwunconv
```

### `grpconv`
Creates the group shadow file.

```bash
sudo grpconv
```

### `grpunconv`
Merges the group shadow file back.

```bash
sudo grpunconv
```

### `newaliases`
Rebuilds the mail aliases database.

```bash
sudo newaliases
```

---

## Networking

### `ping`
Checks whether a host is reachable.

```bash
ping google.com
ping -c 4 google.com
ping -i 2 google.com
```

### `ip`
Modern tool for IP addresses, routes and interfaces.

```bash
ip addr show
ip route show
sudo ip link set eth0 up
```

### `ifconfig`
Configures network interfaces (old, prefer ip).

```bash
ifconfig
ifconfig eth0
sudo ifconfig eth0 up
```

### `ifup`
Brings a network interface up.

```bash
sudo ifup eth0
```

### `ifdown`
Brings a network interface down.

```bash
sudo ifdown eth0
```

### `iwconfig`
Configures wireless interfaces.

```bash
iwconfig
```

### `nmcli`
Command-line tool for NetworkManager.

```bash
nmcli device status
nmcli dev wifi list
```

### `ethtool`
Shows or changes network card settings and speed.

```bash
sudo ethtool eth0
```

### `hostname`
Shows or sets the system hostname.

```bash
hostname
sudo hostname newname
hostname -f
```

### `hostnamectl`
Manages the hostname permanently.

```bash
hostnamectl
sudo hostnamectl set-hostname kali
```

### `netstat`
Shows network connections and ports (old, prefer ss).

```bash
netstat -tulpn
netstat -an | grep LISTEN
netstat -rn
```

### `ss`
Modern, faster replacement for netstat.

```bash
ss -tulpn
ss -an | grep LISTEN
ss -tn state established
```

### `route`
Shows or changes the routing table.

```bash
route -n
sudo route add default gw 192.168.1.1
route del default
```

### `arp`
Shows the ARP table (IP to MAC mapping).

```bash
arp -a
arp -d 192.168.1.1
arp -s 192.168.1.1 aa:bb:cc:dd:ee:ff
```

### `arpwatch`
Monitors ARP activity to detect network changes.

```bash
sudo arpwatch -i eth0
```

### `traceroute`
Shows the path (hops) packets take to a destination.

```bash
traceroute google.com
traceroute -n google.com
traceroute -m 20 google.com
```

### `tracepath`
Like traceroute, but works without root.

```bash
tracepath google.com
```

### `nslookup`
Simple DNS lookup.

```bash
nslookup google.com
nslookup -type=MX example.com
nslookup google.com 8.8.8.8
```

### `dig`
Detailed DNS lookup, the professional tool.

```bash
dig example.com
dig example.com MX
dig @8.8.8.8 example.com
dig +short example.com
```

### `host`
Simple DNS lookup.

```bash
host example.com
```

### `whois`
Shows domain registration information.

```bash
whois example.com
```

### `nmap`
Port scanner and network discovery tool. ⚠ Only scan targets you are authorized to test.

```bash
nmap localhost
nmap -sn 192.168.1.0/24  # find live hosts
nmap -p 80,443 example.com
nmap -sV -sC target  # versions + default scripts
```

### `nc`
Netcat: TCP/UDP connections, listeners and file transfer. (netcat is the same tool.)

```bash
nc -l -p 8080  # listener
nc example.com 80
nc -zv example.com 80  # port check
```

### `telnet`
Opens a raw TCP connection (useful for testing services).

```bash
telnet mail.example.com 25
telnet localhost 80
```

### `tcpdump`
Captures network packets.

```bash
sudo tcpdump -i eth0
sudo tcpdump port 80
sudo tcpdump -n host 192.168.1.1
sudo tcpdump -w out.pcap
```

### `iftop`
Live bandwidth usage per connection.

```bash
sudo iftop
```

### `vnstat`
Daily and monthly network traffic statistics.

```bash
vnstat -d
```

### `ssh`
Secure login to a remote machine.

```bash
ssh user@server.com
ssh -p 2222 user@server.com
ssh -i key.pem user@server.com
ssh -L 8080:localhost:80 user@server  # port forward
```

### `scp`
Copies files over SSH.

```bash
scp file.txt user@server:/tmp/
scp -r directory/ user@server:/home/
scp -P 2222 file.txt user@server:/tmp/
```

### `ftp`
Connects to an FTP server (insecure).

```bash
ftp server.com
```

### `ncftp`
A better FTP client.

```bash
ncftp server.com
```

### `tftp`
Trivial file transfer over UDP.

```bash
tftp 192.168.1.1
```

### `wget`
Downloads files from the internet.

```bash
wget https://example.com/file.zip
wget -O output.zip https://example.com/file.zip
wget -r -np https://example.com/
```

### `curl`
Sends and receives data via URLs. Best for APIs and web testing.

```bash
curl https://example.com
curl -O https://example.com/file.zip
curl -X POST https://api.example.com/data
curl -I https://example.com  # headers only
```

### `iptables`
⚠ Linux firewall rules. A wrong rule can lock you out.

```bash
sudo iptables -L -n -v
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -F  # ⚠ flushes all rules
```

### `iptables-save`
Dumps firewall rules for backup.

```bash
sudo iptables-save > rules.v4
```

### `smbclient`
Connects to Windows/Samba shares.

```bash
smbclient -L //server -N
smbclient //server/share -U user
```

### `smbstatus`
Shows active Samba connections.

```bash
sudo smbstatus
```

### `smbd`
The Samba server daemon.

```bash
sudo systemctl status smbd
```

### `testparm`
Checks the syntax of the Samba config.

```bash
testparm
```

### `apachectl`
Controls the Apache web server.

```bash
sudo apachectl start
sudo apachectl configtest
```

### `httpd`
The Apache server binary.

```bash
sudo httpd -t
```

### `mailq`
Shows the mail queue.

```bash
mailq
```

### `wall`
Sends a message to all logged-in users.

```bash
wall 'Server restarting soon'
```

### `write`
Sends a message to a single user.

```bash
write username
```

### `mesg`
Allows or denies incoming messages.

```bash
mesg n
```

### `talk`
Real-time terminal chat between users.

```bash
talk user
```

### `minicom`
Serial port terminal program.

```bash
sudo minicom -s
```

### `cu`
Connects to a remote system or serial line.

```bash
cu -l /dev/ttyUSB0
```

### `tty`
Prints the name of the current terminal device.

```bash
tty
```

### `lpr`
Prints a file.

```bash
lpr file.txt
```

### `lpq`
Shows the print queue.

```bash
lpq
```

### `lprm`
Cancels a print job.

```bash
lprm 12
```

---

## Disk & File System

### `mount`
Attaches a filesystem or partition to a directory.

```bash
sudo mount /dev/sdb1 /mnt
sudo mount -t ext4 /dev/sdb1 /mnt
mount | grep /dev
```

### `umount`
Safely detaches a mounted filesystem.

```bash
sudo umount /mnt
sudo umount /dev/sdb1
sudo umount -l /mnt
```

### `fdisk`
⚠ Manages the partition table.

```bash
sudo fdisk -l
sudo fdisk /dev/sdb
sudo fdisk -l /dev/sda
```

### `cfdisk`
A friendly menu-based version of fdisk.

```bash
sudo cfdisk /dev/sdb
```

### `sfdisk`
Scriptable partitioning, partition table backup/restore.

```bash
sudo sfdisk -d /dev/sda > table.txt
```

### `parted`
⚠ Modern partitioning tool (supports GPT).

```bash
sudo parted /dev/sda print
sudo parted -l
```

### `mkfs`
⚠ Formats a partition with a filesystem. All data on it is lost!

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs -t ext4 /dev/sdb1
sudo mkfs.vfat /dev/sdb1
```

### `mke2fs`
Creates an ext2/3/4 filesystem.

```bash
sudo mke2fs -t ext4 /dev/sdb1
```

### `fsck`
Checks and repairs a filesystem. Run it on unmounted partitions.

```bash
sudo fsck /dev/sda1
sudo fsck -y /dev/sda1
sudo fsck -n /dev/sda1  # check only
```

### `e2fsck`
Checker for ext filesystems.

```bash
sudo e2fsck -f /dev/sdb1
```

### `tune2fs`
Tunes ext filesystem settings.

```bash
sudo tune2fs -l /dev/sda1
```

### `dumpe2fs`
Shows detailed ext filesystem information.

```bash
sudo dumpe2fs -h /dev/sda1
```

### `hdparm`
Disk settings and speed tests.

```bash
sudo hdparm -Tt /dev/sda
```

### `blkid`
Shows UUIDs and filesystem types of partitions.

```bash
blkid
blkid /dev/sda1
sudo blkid -o list
```

### `dd`
⚠ Low-level copy and convert. Used for disk images and flashing USBs. A wrong of= can destroy a disk!

```bash
dd if=/dev/sda of=backup.img
dd if=/dev/zero of=file.bin bs=1M count=100
dd if=file.iso of=/dev/sdb  # ⚠ re-check the target device
```

### `mkswap`
Sets up a swap area.

```bash
sudo mkswap /dev/sdb2
sudo mkswap /swapfile
```

### `swapon`
Enables swap.

```bash
sudo swapon /dev/sdb2
sudo swapon -a
swapon --show
```

### `swapoff`
Disables swap.

```bash
sudo swapoff -a
```

### `losetup`
Attaches a file as a loop device so it can be mounted.

```bash
sudo losetup -fP disk.img
```

### `mkisofs`
Creates an ISO image.

```bash
mkisofs -o out.iso folder/
```

### `eject`
Ejects a CD or removable media.

```bash
eject /dev/cdrom
```

### `mdadm`
Manages software RAID.

```bash
sudo mdadm --detail /dev/md0
```

### `sync`
Flushes memory buffers to disk.

```bash
sync
```

### `badblocks`
Scans a disk for bad sectors.

```bash
sudo badblocks -v /dev/sdb
```

---

## Compression & Archiving

### `tar`
Bundles files into one archive, optionally compressed. c create, x extract, t list, z gzip, f file.

```bash
tar -czf archive.tar.gz directory/
tar -xzf archive.tar.gz
tar -tf archive.tar.gz
tar -xzf a.tar.gz -C /tmp
```

### `gzip`
Compresses a file (.gz).

```bash
gzip file.txt
gzip -9 largefile.txt
gzip -d file.txt.gz
```

### `gunzip`
Decompresses .gz files.

```bash
gunzip file.txt.gz
gunzip -c file.txt.gz
```

### `zip`
Creates .zip archives.

```bash
zip archive.zip file.txt
zip -r archive.zip directory/
zip -e archive.zip file.txt  # password protect
```

### `unzip`
Extracts .zip archives.

```bash
unzip archive.zip
unzip -l archive.zip
unzip -d output/ archive.zip
unzip -P pass archive.zip
```

### `bzip2`
Compresses with bzip2 (.bz2).

```bash
bzip2 file.txt
bzip2 -d file.txt.bz2
```

### `bunzip2`
Decompresses .bz2 files.

```bash
bunzip2 file.txt.bz2
bunzip2 -k file.txt.bz2
```

### `bzip2recover`
Recovers blocks from a damaged bzip2 file.

```bash
bzip2recover broken.bz2
```

### `compress`
Old .Z compression.

```bash
compress file.txt
```

### `uncompress`
Decompresses .Z files.

```bash
uncompress file.txt.Z
```

### `cpio`
Archive tool, similar to tar.

```bash
find . -name '*.txt' | cpio -o > archive.cpio
cpio -i < archive.cpio
cpio -tv < archive.cpio
```

### `ar`
Creates and manages static library (.a) archives.

```bash
ar t libx.a
```

### `rar`
Creates RAR archives.

```bash
rar a archive.rar folder/
```

### `unrar`
Extracts RAR archives.

```bash
unrar x archive.rar
```

### `zcat`
Prints a .gz file without extracting it.

```bash
zcat file.gz
```

### `zless`
Views a compressed file with less.

```bash
zless file.gz
```

### `zdiff`
Compares compressed files.

```bash
zdiff a.gz b.gz
```

### `zgrep`
Searches inside compressed files.

```bash
zgrep 'error' log.gz
```

### `zipinfo`
Shows details of the files inside a zip.

```bash
zipinfo archive.zip
```

### `bzcat`
Prints a .bz2 file without extracting it.

```bash
bzcat file.bz2
```

### `bzgrep`
Searches inside .bz2 files.

```bash
bzgrep pattern file.bz2
```

### `bzless`
Views a .bz2 file with less.

```bash
bzless file.bz2
```

### `bzdiff`
Compares .bz2 files.

```bash
bzdiff a.bz2 b.bz2
```

### `bzmore`
Views a .bz2 file with more.

```bash
bzmore file.bz2
```

### `bzcmp`
Byte-compares .bz2 files.

```bash
bzcmp a.bz2 b.bz2
```

---

## Process Management

### `kill`
Sends a signal to a process by PID. -9 forces it to die.

```bash
kill 1234
kill -9 1234
kill -HUP 1234
```

### `pkill`
Kills processes by name.

```bash
pkill nginx
pkill -f 'python script.py'
pkill -u username
```

### `killall`
Kills all processes matching a name.

```bash
killall firefox
killall -9 processname
killall -u username
```

### `pgrep`
Finds process IDs by name.

```bash
pgrep nginx
pgrep -u username
pgrep -f 'python script'
```

### `nice`
Starts a process with a given priority (-20 highest, 19 lowest).

```bash
nice -n 10 command
nice -n 19 longtask.sh
```

### `renice`
Changes the priority of a running process.

```bash
renice +5 1234
renice -n 10 -p 1234
```

### `jobs`
Lists background jobs of the current shell.

```bash
jobs
jobs -l
jobs -p
```

### `fg`
Brings a background job to the foreground.

```bash
fg
fg %1
```

### `bg`
Resumes a stopped job in the background (after Ctrl+Z).

```bash
bg
bg %1
```

### `nohup`
Keeps a process running after the terminal closes.

```bash
nohup command &
nohup python script.py > output.log 2>&1 &
```

### `disown`
Detaches a job from the shell.

```bash
disown %1
```

### `screen`
Terminal sessions you can detach and reattach.

```bash
screen -S mysession
screen -r mysession  # Ctrl+A then D to detach
```

### `tmux`
Modern terminal multiplexer with panes and sessions.

```bash
tmux new -s mysession
tmux attach -t mysession  # Ctrl+B then D to detach
```

### `strace`
Traces the system calls of a process. Very useful in reverse engineering.

```bash
strace ./a.out
strace -p 1234
strace -e openat ./a.out
```

### `ltrace`
Traces library calls. Great for crackmes that use strcmp.

```bash
ltrace ./a.out
```

### `skill`
Sends signals or controls processes (old tool).

```bash
skill -STOP -u user
```

### `psnice`
Shows or changes process priority.

```bash
psnice 1234
```

### `at`
Schedules a command to run once at a given time.

```bash
echo 'ls -l' | at 15:00
at -f script.sh 15:00
```

### `atq`
Lists scheduled at jobs.

```bash
atq
```

### `atrm`
Removes a scheduled at job.

```bash
atrm 3
```

### `atd`
The daemon that runs at jobs.

```bash
sudo systemctl status atd
```

### `batch`
Runs a job when the system load is low.

```bash
echo 'script.sh' | batch
```

### `chrt`
Sets real-time scheduling policy and priority.

```bash
chrt -p 1234
```

### `setsid`
Runs a process in a new session, detached from the terminal.

```bash
setsid ./script.sh
```

---

## System Configuration

### `crontab`
Schedules recurring jobs. Format: minute hour day month weekday.

```bash
crontab -e
crontab -l
crontab -r
*/5 * * * * /path/script.sh  # every 5 minutes
```

### `cron`
The service that runs scheduled jobs.

```bash
sudo systemctl status cron
```

### `systemctl`
Controls systemd services: start, stop, enable, status.

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl status nginx
sudo systemctl enable nginx  # start at boot
```

### `service`
Starts and stops services (old style).

```bash
sudo service nginx start
sudo service nginx restart
sudo service nginx status
```

### `chkconfig`
Manages service startup levels (older Red Hat).

```bash
chkconfig --list
```

### `update-rc.d`
Configures boot services on Debian.

```bash
sudo update-rc.d ssh defaults
```

### `timedatectl`
Manages date, time, timezone and NTP.

```bash
timedatectl
sudo timedatectl set-timezone Asia/Karachi
```

### `hwclock`
Reads or sets the hardware clock.

```bash
sudo hwclock --systohc
```

### `clock`
Old name for hwclock.

```bash
sudo clock -r
```

### `rdate`
Syncs the time from a remote server.

```bash
sudo rdate -s time.nist.gov
```

### `zdump`
Prints timezone information.

```bash
zdump Asia/Karachi
```

### `locale`
Shows language and locale settings.

```bash
locale
locale -a
```

### `localectl`
Manages locale and keyboard layout.

```bash
localectl status
```

### `loadkeys`
Loads a keyboard layout.

```bash
sudo loadkeys us
```

### `stty`
Changes terminal settings.

```bash
stty -a
stty -echo  # hide typed input
```

### `ulimit`
Sets process resource limits (open files, stack size).

```bash
ulimit -a
ulimit -n 4096
ulimit -c unlimited  # enable core dumps
```

### `alias`
Creates a shortcut name for a command.

```bash
alias ll='ls -alF'
alias grep='grep --color=auto'
alias ..='cd ..'
```

### `unalias`
Removes an alias.

```bash
unalias ll
unalias -a
```

### `export`
Sets an environment variable so child processes can see it.

```bash
export PATH=$PATH:/usr/local/bin
export VAR=value
export -p
```

### `set`
Sets shell options and variables. set -x traces commands, set -e stops on error.

```bash
set -x
set +x
set -e
```

### `unset`
Removes a variable or function.

```bash
unset VAR
unset -f function_name
```

### `env`
Prints the environment, or runs a command with a custom one.

```bash
env
env | grep PATH
env VAR=value command
```

### `sysctl`
Changes kernel parameters at runtime.

```bash
sysctl -a
sudo sysctl -w net.ipv4.ip_forward=1
```

### `lsmod`
Lists loaded kernel modules.

```bash
lsmod
```

### `modprobe`
Loads or unloads kernel modules, handling dependencies.

```bash
sudo modprobe module
sudo modprobe -r module
```

### `insmod`
Inserts a kernel module directly.

```bash
sudo insmod module.ko
```

### `rmmod`
Removes a kernel module.

```bash
sudo rmmod module
```

### `depmod`
Builds the kernel module dependency map.

```bash
sudo depmod -a
```

### `modinfo`
Shows details about a kernel module.

```bash
modinfo module
```

### `chroot`
Runs a process with a different root directory (sandbox-like).

```bash
sudo chroot /newroot /bin/bash
```

### `dircolors`
Customizes the colours used by ls.

```bash
dircolors -p
```

### `quota`
Shows a user's disk quota.

```bash
quota -u user
```

### `edquota`
Edits a user's quota.

```bash
sudo edquota user
```

### `quotaon`
Enables disk quotas.

```bash
sudo quotaon -v /home
```

### `quotaoff`
Disables disk quotas.

```bash
sudo quotaoff -v /home
```

### `quotacheck`
Scans and updates quota files.

```bash
sudo quotacheck -cug /home
```

### `repquota`
Prints a quota report.

```bash
sudo repquota -a
```

### `setserial`
Configures serial ports.

```bash
setserial -g /dev/ttyS0
```

### `setleds`
Controls keyboard LEDs.

```bash
setleds +num
```

### `showkey`
Shows keyboard keycodes.

```bash
sudo showkey
```

### `ntsysv`
Text menu for services (Red Hat).

```bash
sudo ntsysv
```

### `apmd`
Power management daemon.

```bash
apmd
```

### `fbset`
Shows or sets framebuffer resolution.

```bash
fbset
```

---

## Package Management

### `apt`
Main package manager on Debian, Ubuntu and Kali.

```bash
sudo apt update
sudo apt install nginx
sudo apt remove nginx
sudo apt upgrade
apt search keyword
```

### `apt-get`
The older, script-friendly version of apt.

```bash
sudo apt-get update
sudo apt-get install nginx
sudo apt-get remove nginx
```

### `aptitude`
Interactive frontend for apt.

```bash
sudo aptitude install nginx
sudo aptitude update
sudo aptitude search nginx
```

### `dpkg`
Installs and queries .deb packages directly.

```bash
sudo dpkg -i package.deb
dpkg -l | grep nginx
sudo dpkg -r package
```

### `yum`
Older Red Hat/CentOS package manager.

```bash
sudo yum install nginx
sudo yum update
sudo yum remove nginx
```

### `dnf`
Modern replacement for yum (Fedora/RHEL).

```bash
sudo dnf install nginx
sudo dnf update
sudo dnf remove nginx
```

### `rpm`
Installs and queries .rpm packages.

```bash
rpm -ivh package.rpm
rpm -qa | grep nginx
rpm -qi package
```

### `pacman`
Package manager for Arch Linux.

```bash
sudo pacman -S nginx
sudo pacman -Syu
sudo pacman -R nginx
```

### `zypper`
Package manager for openSUSE.

```bash
sudo zypper install nginx
```

### `emerge`
Package manager for Gentoo.

```bash
sudo emerge nginx
```

### `snap`
Manages Snap packages (Ubuntu).

```bash
sudo snap install code
snap list
sudo snap remove code
```

### `flatpak`
Manages sandboxed Flatpak apps.

```bash
flatpak install flathub org.app.Name
flatpak list
```

---

## Scripting & Programming

### `bash`
The Bash shell: runs scripts.

```bash
bash script.sh
bash -x script.sh  # debug trace
bash -c 'echo hello'
```

### `sh`
The POSIX shell.

```bash
sh script.sh
sh -x script.sh
sh -c 'command'
```

### `python`
The Python interpreter.

```bash
python3 script.py
python3 -m http.server 8000  # quick web server
python3 -c 'print("hello")'
```

### `perl`
Perl scripting.

```bash
perl -e 'print "hi\n"'
perl script.pl
```

### `gcc`
The C compiler.

```bash
gcc -o program program.c
gcc -Wall -o program program.c
gcc -O2 -o program program.c
gcc -g -o program program.c  # debug symbols for gdb
```

### `g++`
The C++ compiler.

```bash
g++ -o prog prog.cpp
g++ -std=c++17 -o prog prog.cpp
```

### `cc`
The C compiler (alias of gcc).

```bash
cc -o prog prog.c
```

### `cpp`
The C preprocessor.

```bash
cpp file.c
```

### `make`
Builds a project from a Makefile.

```bash
make
make clean
make install
```

### `cmake`
Generates build files.

```bash
cmake ..
cmake --build .
```

### `autoconf`
Generates a configure script.

```bash
autoconf
```

### `automake`
Generates Makefile.in files.

```bash
automake --add-missing
```

### `aclocal`
Generates aclocal.m4.

```bash
aclocal
```

### `autoheader`
Generates a config header template.

```bash
autoheader
```

### `autoreconf`
Re-runs all the autotools.

```bash
autoreconf -i
```

### `autoupdate`
Updates old autoconf files.

```bash
autoupdate
```

### `bison`
Parser generator.

```bash
bison -d parser.y
```

### `gdb`
The debugger: step through programs and inspect memory (a must for PWN/RE).

```bash
gdb ./a.out
gdb -q ./a.out  # inside: break main, run, next, x/20x $sp, info registers
```

### `ldd`
Shows the shared libraries a binary depends on.

```bash
ldd /bin/ls
```

### `objdump`
Disassembles binaries.

```bash
objdump -d a.out
objdump -M intel -d a.out
objdump -s -j .data a.out
```

### `nm`
Lists symbols (function names) in a binary.

```bash
nm a.out
nm -D lib.so
```

### `readelf`
Shows ELF headers and sections.

```bash
readelf -h a.out
readelf -S a.out
readelf -s a.out
```

### `strings`
Extracts readable text from binaries. Usually the first step in a CTF.

```bash
strings a.out
strings -n 8 file.bin
strings file | grep -i flag
```

### `addr2line`
Maps an address to a source file and line.

```bash
addr2line -e a.out 0x401136
```

### `ranlib`
Builds the index of a static library.

```bash
ranlib libx.a
```

### `ctags`
Generates tags for navigating source code.

```bash
ctags -R .
```

### `cscope`
Browses and searches source code.

```bash
cscope -R
```

### `git`
Version control.

```bash
git clone https://github.com/user/repo.git
git status
git add .
git commit -m 'msg'
git push
git log --oneline
```

### `svn`
Subversion version control.

```bash
svn checkout URL
svn commit -m 'msg'
```

### `cvs`
Old version control system.

```bash
cvs checkout project
```

### `expect`
Automates interactive programs by answering prompts.

```bash
expect script.exp
```

---

## Backup & Checksums

### `md5sum`
Computes or verifies MD5 hashes.

```bash
md5sum file.txt
md5sum -c sums.md5
```

### `sha256sum`
Computes SHA-256 hashes (stronger than MD5). Not in the source sheet but very useful.

```bash
sha256sum file.txt
```

### `sum`
Old simple checksum.

```bash
sum file.txt
```

### `hash`
Shows or clears the shell's remembered command paths.

```bash
hash
hash -r
```

### `uuencode`
Encodes binary data as text.

```bash
uuencode file.bin file.bin > file.uu
```

### `uudecode`
Decodes uuencoded files.

```bash
uudecode file.uu
```

### `gzexe`
Compresses an executable into a self-extracting one.

```bash
gzexe script.sh
```

### `dump`
⚠ Backs up a filesystem.

```bash
sudo dump -0u -f backup.dump /dev/sda1
```

### `restore`
Restores from a dump backup.

```bash
sudo restore -rf backup.dump
```

### `rmt`
Remote tape server used for backups.

```bash
/usr/sbin/rmt
```

---

## Help & Misc Utilities

### `man`
Manual pages: full help for any command.

```bash
man ls
man -k keyword
man 5 passwd
```

### `info`
GNU info documentation.

```bash
info bash
```

### `whatis`
One-line description of a command.

```bash
whatis ls
whatis -w 'passwd*'
```

### `apropos`
Finds commands by keyword.

```bash
apropos 'copy file'
apropos -e keyword
```

### `echo`
Prints text.

```bash
echo 'Hello World'
echo $PATH
echo -e 'Line1\nLine2'
```

### `printf`
Formatted output with more control than echo.

```bash
printf '%s\n' 'Hello'
printf 'Name: %s\nAge: %d\n' 'John' 25
```

### `history`
Lists previously typed commands.

```bash
history
history | grep 'ls'
history -c
```

### `fc`
Edits and re-runs a previous command.

```bash
fc
fc -l
```

### `xargs`
Builds command arguments from input and runs the command.

```bash
find . -name '*.txt' | xargs rm
echo 'file1 file2' | xargs ls
find . -type f | xargs grep 'pattern'
```

### `yes`
Prints 'y' (or given text) over and over.

```bash
yes | command
yes n | command
```

### `sleep`
Pauses for a while.

```bash
sleep 5
sleep 1m
sleep 2h
```

### `seq`
Generates a sequence of numbers.

```bash
seq 1 10
seq 0 5 100
```

### `bc`
Command-line calculator.

```bash
echo '2^10' | bc
echo 'scale=2; 10/3' | bc
```

### `dc`
Reverse-polish calculator.

```bash
echo '5 3 + p' | dc
```

### `factor`
Prints the prime factors of a number.

```bash
factor 360
```

### `units`
Converts between units.

```bash
units '10 km' 'miles'
```

### `clear`
Clears the screen.

```bash
clear
```

### `reset`
Resets a garbled terminal.

```bash
reset
```

### `script`
Records a terminal session to a file.

```bash
script session.log
```

### `scriptreplay`
Replays a recorded session.

```bash
scriptreplay timing.log session.log
```

### `xdg-open`
Opens a file or URL in the default app.

```bash
xdg-open file.pdf
```

### `hexdump`
Shows a hex view of a file.

```bash
hexdump -C file.bin
hexdump -C file.bin | head
```

### `iconv`
Converts text encodings.

```bash
iconv -f utf-8 -t ascii//TRANSLIT file.txt
```

### `getent`
Reads entries from system databases (users, groups, hosts).

```bash
getent passwd
getent group sudo
```

### `ipcs`
Shows shared memory, queues and semaphores.

```bash
ipcs -a
```

### `ipcrm`
Removes IPC objects.

```bash
ipcrm -m 123
```

### `exec`
Replaces the current shell with a command.

```bash
exec bash
exec > out.log
```

### `case`
Multi-way condition in Bash scripts.

```bash
case $x in a) echo A;; *) echo other;; esac
```

### `install`
Copies files and sets permissions in one step.

```bash
install -m 755 script /usr/local/bin/
```

### `gs`
Ghostscript: converts and compresses PDF/PS files.

```bash
gs -sDEVICE=png16m -o out.png in.pdf
```

### `import`
ImageMagick: captures a screenshot.

```bash
import screenshot.png
```

### `hostid`
Prints the numeric host ID.

```bash
hostid
```

### `domainname`
Shows or sets the NIS domain name.

```bash
domainname
```

### `pinky`
Lightweight version of finger.

```bash
pinky
```

### `banner`
Prints large text banners.

```bash
banner hello
```

### `biff`
Turns mail notification on or off.

```bash
biff y
```

### `accton`
Turns process accounting on or off.

```bash
sudo accton /var/log/pacct
```

### `acpi`
Shows battery and power information.

```bash
acpi -b
```

### `acpid`
The ACPI events daemon.

```bash
sudo systemctl status acpid
```

### `amixer`
Controls audio volume.

```bash
amixer set Master 50%
```

### `aplay`
Plays audio files.

```bash
aplay sound.wav
```

### `aplaymidi`
Plays MIDI files.

```bash
aplaymidi -p 14 song.mid
```

### `aumix`
Old audio mixer.

```bash
aumix -v 50
```

### `agetty`
Alternative getty: terminal login prompt.

```bash
agetty tty1
```

### `getty`
Terminal login prompt service.

```bash
getty tty1
```

### `mingetty`
Minimal getty.

```bash
mingetty tty1
```

### `chvt`
Switches virtual terminal.

```bash
sudo chvt 2
```

### `cupsd`
The CUPS printing daemon.

```bash
sudo systemctl status cups
```

### `dir`
Directory listing similar to ls.

```bash
dir
```

### `disable`
Disables a Bash builtin.

```bash
enable -n echo
```

### `dosfsck`
Checks a FAT filesystem.

```bash
sudo dosfsck /dev/sdb1
```

### `fc-cache`
Rebuilds the font cache.

```bash
fc-cache -fv
```

### `fc-list`
Lists installed fonts.

```bash
fc-list
```

### `lilo`
Old Linux bootloader.

```bash
sudo lilo
```

### `mkbootdisk`
Creates a boot disk.

```bash
mkbootdisk --device /dev/fd0
```

### `mkinitrd`
Creates an initrd image (old).

```bash
mkinitrd
```

### `mkdosfs`
Creates a FAT filesystem (like mkfs.vfat).

```bash
sudo mkdosfs /dev/sdb1
```

### `fsck.ext2`
Checks an ext2 filesystem.

```bash
sudo fsck.ext2 /dev/sdb1
```

### `fsck.minix`
Checks a Minix filesystem.

```bash
sudo fsck.minix /dev/sdb1
```

### `mkfs.ext2`
Creates an ext2 filesystem.

```bash
sudo mkfs.ext2 /dev/sdb1
```

### `mkfs.minix`
Creates a Minix filesystem.

```bash
sudo mkfs.minix /dev/sdb1
```

### `mkfs.msdos`
Creates a FAT filesystem.

```bash
sudo mkfs.msdos /dev/sdb1
```

### `fdformat`
Formats a floppy disk (legacy).

```bash
fdformat /dev/fd0
```

### `lndir`
Creates symlinks to a whole directory tree.

```bash
lndir /src /dst
```

### `symlinks`
Scans and fixes symbolic links.

```bash
symlinks -r .
```

### `resize`
Sets the terminal size.

```bash
resize
```

### `setconsole`
Changes the console device.

```bash
setconsole /dev/tty2
```

### `sndconfig`
Sound card configuration (old).

```bash
sndconfig
```

### `uuname`
Lists UUCP system names.

```bash
uuname
```

### `uuto`
Sends a file via UUCP.

```bash
uuto file user
```

### `uupick`
Receives files sent via UUCP.

```bash
uupick
```

### `uucico`
UUCP transfer daemon.

```bash
uucico
```

### `uulog`
Shows UUCP logs.

```bash
uulog
```

### `dip`
Dial-up IP connection tool.

```bash
dip
```

### `sliplogin`
SLIP login tool.

```bash
sliplogin
```

### `ytalk`
Multi-user terminal chat.

```bash
ytalk user
```

### `pppstats`
Shows PPP interface statistics.

```bash
pppstats
```

### `rwho`
Lists users logged in on the local network.

```bash
rwho
```

### `ftpshut`
Schedules an FTP server shutdown.

```bash
ftpshut now
```

### `ftpwho`
Shows connected FTP users.

```bash
ftpwho
```

### `ftpcount`
Counts active FTP sessions.

```bash
ftpcount
```

### `mtoolstest`
Tests the mtools configuration.

```bash
mtoolstest
```

### `jed`
The jed text editor.

```bash
jed file.txt
```

### `joe`
The joe text editor.

```bash
joe file.txt
```

### `pico`
The pico editor (similar to nano).

```bash
pico file.txt
```

### `mmd`
Creates a directory inside a DOS image (mtools).

```bash
mmd -i disk.img ::dir
```

---

## Bonus: CTF / Security One-Liners

### `First look at an unknown file`
Run these three on every challenge file first.

```bash
file chall
strings -n 8 chall | grep -i flag
xxd chall | head
```

### `Binary protections / ELF info`
Check a binary's protections and sections.

```bash
readelf -h chall
objdump -M intel -d chall | less
checksec --file=chall
```

### `Trace library and system calls`
See strcmp arguments in crackmes.

```bash
ltrace ./chall
strace ./chall
```

### `Quick web server for file transfer`
Instant HTTP server to move files around.

```bash
python3 -m http.server 8000
```

### `Listener (authorized labs/CTF only)`
Netcat listener for lab and CTF use.

```bash
nc -lvnp 4444
```

### `Base64 encode/decode`
The most common CTF encoding.

```bash
echo 'text' | base64
echo 'dGV4dAo=' | base64 -d
```

### `Hex to text`
Convert a hex string to bytes.

```bash
echo '666c6167' | xxd -r -p
```

### `Recursive search for a flag`
Search a whole directory for the flag format.

```bash
grep -rn 'flag{' .
grep -rE 'TAS\{.*\}' .
```

### `Find SUID binaries`
A privilege escalation starting point.

```bash
find / -perm -4000 -type f 2>/dev/null
```

### `Listening ports`
See which services are running locally.

```bash
ss -tulpn
```

### `Extract embedded files`
Find files hidden inside an image or blob.

```bash
binwalk -e file.png
foremost file.bin
```

### `Hash a file`
File integrity and identification.

```bash
sha256sum file
md5sum file
```

### `Count repeated lines`
Most frequent lines first.

```bash
sort file | uniq -c | sort -rn | head
```
