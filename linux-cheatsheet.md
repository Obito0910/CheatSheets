# 🐧 Linux Commands Cheat Sheet

> **484+ commands** · har command ki short Roman Urdu explanation + ready-to-use examples.  
> Search karne ke liye `Ctrl+F` use karo. ⚠ matlab command khatarnaak ho sakti hai.

## 📑 Fehrist (Contents)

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
Folder ki files/folders ki list dikhata hai. -l detail, -a hidden files, -h readable size.

```bash
ls
ls -la  # hidden files + permissions
ls -lh /home  # sizes KB/MB mein
```

### `cd`
Directory change karta hai. .. matlab ek level upar, ~ matlab home, - matlab pichli directory.

```bash
cd /home/user
cd ..
cd ~/Documents
cd -
```

### `pwd`
Abhi aap kis folder mein ho uska full path batata hai.

```bash
pwd
```

### `mkdir`
Naya folder banata hai. -p se nested folders ek saath ban jate hain.

```bash
mkdir newdir
mkdir -p project/src/main
mkdir -m 755 public
```

### `touch`
Khali file banata hai ya existing file ka timestamp update karta hai.

```bash
touch file.txt
touch file1.txt file2.txt
touch -t 202401010000 oldfile.txt
```

### `cp`
File/folder copy karta hai. Folder ke liye -r lagana zaroori hai.

```bash
cp file.txt backup/
cp -r directory/ backup/
cp -p file.txt preserved.txt  # permissions/time same rakhta hai
```

### `mv`
File move ya rename karta hai (dono kaam ek hi command se).

```bash
mv old.txt new.txt
mv file.txt /tmp/
mv *.txt archive/
```

### `rm`
⚠ File/folder delete karta hai. Recycle bin nahi hota, wapas nahi aata! -r folder, -f force, -i pooch kar.

```bash
rm file.txt
rm -rf directory/  # ⚠ khatarnaak, double check karo
rm -i *.txt
```

### `ln`
Link banata hai. -s symbolic (shortcut jaisa), bina -s hard link.

```bash
ln -s /usr/bin/python3 python
ln file.txt hardlink.txt
ln -sf /new/path link
```

### `cat`
File ka content screen par print karta hai ya kayi files ko jorta hai.

```bash
cat file.txt
cat file1.txt file2.txt
cat file.txt | grep pattern
```

### `less`
Bari file ko page-by-page dekhta hai. / se search, q se exit.

```bash
less file.txt
less +F /var/log/app.log  # live follow
less -N code.py  # line numbers
```

### `more`
Simple pager, less ka purana aur chota version.

```bash
more file.txt
more +10 file.txt
```

### `tree`
Folder structure ko tree ki shakal mein dikhata hai.

```bash
tree
tree -L 2  # sirf 2 level
tree -d -L 1  # sirf folders
```

### `du`
Disk usage: files/folders kitni jagah le rahe hain.

```bash
du -sh /home
du -h --max-depth=1
du -ah | sort -h
```

### `df`
Poori disk/partitions mein kitni jagah free hai.

```bash
df -h
df -h /
df -i  # inodes
```

### `stat`
File ki detail: size, permissions, owner, access/modify time.

```bash
stat file.txt
stat -c '%A %n' *
stat -f /
```

### `find`
Files ko naam, type, size, time se dhoondta hai. Bohat powerful.

```bash
find . -name '*.txt'
find /home -type f -size +100M
find . -mtime -7  # pichle 7 din
find / -perm -4000 2>/dev/null  # SUID files
```

### `locate`
Database se bohat tez file search (pehle updatedb chalao).

```bash
locate passwd
locate -i '*.pdf'
locate -c nginx
```

### `updatedb`
locate ka database refresh karta hai.

```bash
sudo updatedb
```

### `which`
Command ka executable path batata hai.

```bash
which python
which -a python3
which ls
```

### `whereis`
Command ka binary, source aur man page ka location.

```bash
whereis python
whereis -b ls
whereis -m passwd
```

### `file`
Batata hai file asal mein kis type ki hai (extension par bharosa nahi karta). CTF mein bohat kaam ka.

```bash
file document.pdf
file -i image.jpg
file -b script.sh
```

### `od`
File ka octal/hex dump dikhata hai.

```bash
od -c file.bin
od -A x -t x1z file.bin
```

### `mktemp`
Safe temporary file/folder banata hai.

```bash
mktemp
mktemp -d
```

### `basename`
Path se sirf file ka naam nikalta hai.

```bash
basename /etc/passwd
basename file.txt .txt
```

### `dirname`
Path se sirf folder wala hissa nikalta hai.

```bash
dirname /etc/passwd
```

### `dirs`
Directory stack dikhata hai (pushd/popd ke saath).

```bash
pushd /tmp
dirs -v
popd
```

### `mc`
Midnight Commander: terminal ka file manager (do panel wala).

```bash
mc
```

### `readlink`
Symbolic link asal mein kahan point karta hai.

```bash
readlink link
readlink -f link  # full resolved path
```

### `rename`
Bohat saari files ka naam ek saath badalta hai.

```bash
rename 's/.txt/.md/' *.txt
```

### `rmdir`
Sirf khali folder delete karta hai.

```bash
rmdir emptydir
```

### `shred`
⚠ File ko baar baar overwrite karke securely delete karta hai (recover nahi hoti).

```bash
shred -u -n 3 secret.txt
```

### `chattr`
File attributes set karta hai. +i matlab immutable (root bhi delete nahi kar sakta).

```bash
sudo chattr +i important.conf
sudo chattr -i important.conf
```

### `lsattr`
File attributes dekhta hai.

```bash
lsattr file.txt
```

### `cksum`
File ka CRC checksum nikalta hai integrity check ke liye.

```bash
cksum file.txt
```

### `cmp`
Do files ko byte-by-byte compare karta hai (binary ke liye bhi).

```bash
cmp file1 file2
```

### `tee`
Output screen par bhi dikhata hai aur file mein bhi save karta hai.

```bash
ls | tee out.txt
echo hi | tee -a out.txt  # append
```

### `read`
User se input leke variable mein rakhta hai (scripts mein).

```bash
read -p 'Naam? ' name
echo $name
```

### `mtools`
DOS/FAT disk images ke liye commands ka set: mcopy, mdel, mdir, mmove, mtype, mformat, mlabel, mattrib, mmd, mrd, mdu, mzip waghera.

```bash
mdir -i disk.img ::
mcopy -i disk.img file.txt ::
```

---

## Text Processing & Editing

### `grep`
Text mein pattern/word search karta hai. -i case ignore, -r recursive, -n line number, -v ulta.

```bash
grep 'pattern' file.txt
grep -r 'error' /var/log/
grep -i 'warning' *.log
grep -rn 'password' .
```

### `egrep`
Extended regex wala grep (grep -E jaisa).

```bash
egrep 'cat|dog' file.txt
```

### `fgrep`
Fixed string search, regex nahi (grep -F), tez.

```bash
fgrep 'a.b' file.txt
```

### `sed`
Stream editor: find-replace, line delete/print.

```bash
sed 's/old/new/g' file.txt
sed -n '10,20p' file.txt
sed -i.bak 's/old/new/g' file.txt  # file ke andar hi change + backup
```

### `awk`
Column/field based text processing language.

```bash
awk '{print $1}' file.txt
awk -F: '{print $1}' /etc/passwd
awk '/pattern/ {print $0}' file.txt
```

### `gawk`
GNU version of awk, same kaam.

```bash
gawk '{sum+=$1} END {print sum}' nums.txt
```

### `cut`
Lines se columns/characters kaat kar nikalta hai.

```bash
cut -d: -f1 /etc/passwd
cut -c1-10 file.txt
cut -f2,4 data.tsv
```

### `paste`
Do files ki lines ko side-by-side jorta hai.

```bash
paste file1.txt file2.txt
paste -d',' file1.txt file2.txt
paste -s file.txt
```

### `sort`
Lines ko sort karta hai. -n number, -r ulta, -k column.

```bash
sort file.txt
sort -n numbers.txt
sort -r -k2 data.txt
```

### `uniq`
Duplicate lines hatata/gintata hai (pehle sort karo).

```bash
sort file.txt | uniq
uniq -c file.txt  # count ke saath
```

### `tr`
Characters badalta ya delete karta hai.

```bash
tr '[:lower:]' '[:upper:]' < file.txt
tr -d '\n' < file.txt
tr -s ' ' < file.txt
```

### `head`
File ki shuru ki lines (default 10).

```bash
head file.txt
head -n 20 file.txt
head -c 100 file.txt
```

### `tail`
File ki aakhri lines. -f se live logs follow karo.

```bash
tail file.txt
tail -f /var/log/app.log
tail -n 50 file.txt
```

### `tac`
cat ka ulta: lines ko akhir se shuru tak print karta hai.

```bash
tac file.txt
```

### `wc`
Lines, words, bytes gintata hai.

```bash
wc file.txt
wc -l file.txt
wc -w *.txt
```

### `diff`
Do files ka farq dikhata hai.

```bash
diff file1.txt file2.txt
diff -u old.txt new.txt
diff -r dir1/ dir2/
```

### `sdiff`
Do files ko side-by-side compare karta hai.

```bash
sdiff file1 file2
```

### `diff3`
Teen files ka comparison/merge.

```bash
diff3 mine older yours
```

### `patch`
diff ke changes file par apply (ya revert) karta hai.

```bash
patch -p1 < update.patch
patch file.txt < diff.patch
patch -R file.txt < diff.patch
```

### `diffstat`
Patch/diff ka summary (kitni lines badli).

```bash
diff -u a b | diffstat
```

### `split`
Bari file ko chhote tukron mein todta hai.

```bash
split -l 1000 largefile.txt part_
split -b 1M file.bin part_
split -n 5 file.txt
```

### `csplit`
Pattern ke hisab se file todta hai.

```bash
csplit file.txt '/pattern/' '{*}'
```

### `join`
Do files ko common field par jorta hai (database join jaisa).

```bash
join file1.txt file2.txt
join -t: file1.txt file2.txt
```

### `comm`
Do sorted files ki common/unique lines compare karta hai.

```bash
comm file1 file2
comm -12 file1 file2  # sirf common
```

### `fmt`
Text ko given width mein reformat karta hai.

```bash
fmt -w 60 file.txt
```

### `fold`
Lambi lines ko wrap karta hai.

```bash
fold -w 80 file.txt
```

### `expand`
Tabs ko spaces mein badalta hai.

```bash
expand file.txt
```

### `unexpand`
Spaces ko tabs mein badalta hai.

```bash
unexpand -a file.txt
```

### `col`
Tabular/escape text ko filter karta hai.

```bash
man ls | col -b > ls.txt
```

### `colrm`
Columns remove karta hai.

```bash
colrm 5 10 < file.txt
```

### `column`
Text ko neat table columns mein format karta hai.

```bash
column -t file.txt
mount | column -t
```

### `rev`
Har line ko ulta karta hai. CTF mein kaam ka.

```bash
echo hello | rev
```

### `look`
Sorted file/dictionary mein prefix se word dhoondta hai.

```bash
look pass
```

### `expr`
Chhote math ya string operations.

```bash
expr 5 + 3
expr length hello
```

### `spell`
Basic spell check.

```bash
spell file.txt
```

### `aspell`
Behtar spell checker, interactive.

```bash
aspell check file.txt
```

### `ispell`
Interactive spell checker.

```bash
ispell file.txt
```

### `indent`
C code ko format karta hai.

```bash
indent -kr main.c
```

### `dos2unix`
Windows line endings (CRLF) ko Linux (LF) mein badalta hai.

```bash
dos2unix file.txt
```

### `unix2dos`
Linux line endings ko Windows format mein badalta hai.

```bash
unix2dos file.txt
```

### `vi`
Terminal text editor. i insert, Esc, :wq save+exit, :q! bina save exit.

```bash
vi file.txt
vim file.txt
```

### `ed`
Purana line editor.

```bash
ed file.txt
```

### `ex`
vi ka line-mode. Scripts mein edit ke liye.

```bash
ex -s file.txt
```

### `emacs`
Powerful editor. Ctrl-x Ctrl-s save, Ctrl-x Ctrl-c exit.

```bash
emacs file.txt
emacs -nw file.txt
```

### `nano`
Beginner friendly editor. Ctrl-O save, Ctrl-X exit. (pico/jed/joe isi tarah ke editors hain).

```bash
nano file.txt
```

---

## System Monitoring & Management

### `top`
Live process list: CPU/RAM kaun kha raha hai. q se exit.

```bash
top
top -u username
top -p 1234
```

### `htop`
top ka colourful, interactive version.

```bash
htop
```

### `ps`
Running processes ki snapshot list.

```bash
ps aux
ps aux | grep nginx
ps -ef
```

### `free`
RAM aur swap ki usage.

```bash
free
free -h
free -m
```

### `uname`
System/kernel ki info.

```bash
uname
uname -a
uname -r
```

### `uptime`
System kitni der se chal raha hai + load average.

```bash
uptime
```

### `lsof`
Open files aur network connections kaun use kar raha hai.

```bash
lsof -i :8080
lsof -u username
lsof /var/log/app.log
```

### `vmstat`
Memory, CPU, I/O ki statistics.

```bash
vmstat
vmstat 1 5
vmstat -s
```

### `iostat`
CPU aur disk I/O stats.

```bash
iostat
iostat -x 1
iostat -d 2
```

### `mpstat`
Har CPU core ki usage.

```bash
mpstat -P ALL 1
```

### `sar`
System activity ka report/history.

```bash
sar -u 1 3
```

### `dstat`
Ek jagah CPU, disk, net, memory stats.

```bash
dstat -cdngy
```

### `iotop`
Kaun si process disk I/O kha rahi hai.

```bash
sudo iotop
```

### `dmesg`
Kernel ke messages (hardware, driver errors).

```bash
dmesg
dmesg | tail -20
dmesg | grep error
```

### `journalctl`
systemd ke logs dekhta hai.

```bash
journalctl -xe
journalctl -u nginx
journalctl -f
```

### `lshw`
Hardware ki poori detail.

```bash
sudo lshw -short
```

### `lsusb`
Connected USB devices ki list.

```bash
lsusb
```

### `lsblk`
Block devices (disks/partitions) ka tree.

```bash
lsblk
```

### `lspci`
PCI devices ki list (GPU, network card).

```bash
lspci
```

### `dmidecode`
BIOS/motherboard/RAM ki hardware info.

```bash
sudo dmidecode -t memory
```

### `arch`
CPU architecture batata hai (x86_64 waghera).

```bash
arch
```

### `pidof`
Process ka naam dekar uska PID nikalta hai.

```bash
pidof nginx
```

### `pstree`
Processes ko parent-child tree mein dikhata hai.

```bash
pstree -p
```

### `pmap`
Kisi process ka memory map.

```bash
pmap 1234
```

### `tload`
Terminal mein load average ka graph.

```bash
tload
```

### `procinfo`
System info /proc se.

```bash
procinfo
```

### `watch`
Command ko baar baar chala kar output refresh karta hai.

```bash
watch -n 1 df -h
watch -n 2 'ps aux | grep nginx'
watch -d free -h
```

### `time`
Command ko chalne mein kitna waqt laga.

```bash
time ls -R /
time python script.py
```

### `date`
Date/time dikhata ya format karta hai.

```bash
date
date +'%Y-%m-%d'
date -d 'tomorrow'
```

### `cal`
Terminal mein calendar.

```bash
cal
cal 2026
cal -3
```

### `logrotate`
Purani log files ko rotate/compress karta hai.

```bash
sudo logrotate -f /etc/logrotate.conf
```

### `swatch`
Log files monitor karke alert deta hai.

```bash
swatch --config-file=swatch.conf --tail-file=/var/log/syslog
```

### `w`
Kaun login hai aur kya chala raha hai.

```bash
w
```

### `shutdown`
⚠ System band ya schedule karta hai.

```bash
sudo shutdown now
sudo shutdown +10
sudo shutdown -c  # cancel
```

### `halt`
⚠ System ko halt karta hai.

```bash
sudo halt
```

### `poweroff`
⚠ System power off.

```bash
sudo poweroff
```

### `reboot`
⚠ System restart.

```bash
sudo reboot
```

### `suspend`
System ko sleep mode mein daalta hai.

```bash
systemctl suspend
```

### `exit`
Shell se bahar nikalta hai. Scripts mein exit code (exit 0 success, exit 1 error).

```bash
exit
exit 1
```

### `logout`
Login shell se logout.

```bash
logout
```

### `login`
Naya login session shuru karta hai.

```bash
login
```

### `logname`
Original login username batata hai.

```bash
logname
```

### `vlock`
Terminal lock karta hai.

```bash
vlock
```

### `rlogin`
Purana, insecure remote login. Ab ssh use karo.

```bash
rlogin host
```

### `rsh`
Purana, insecure remote shell. Ab ssh use karo.

```bash
rsh host ls
```

---

## Users & Permissions

### `whoami`
Abhi aap kaun se user ho.

```bash
whoami
```

### `id`
User ID, group ID aur groups batata hai.

```bash
id
id username
id -u
```

### `who`
Abhi kaun kaun logged in hai.

```bash
who
who -u
who -b
```

### `users`
Logged in users ke naam.

```bash
users
```

### `groups`
User kin groups mein hai.

```bash
groups
groups username
```

### `last`
Pichle logins ki history.

```bash
last
```

### `lastb`
⚠ Failed login attempts (brute-force detect karne ke liye).

```bash
sudo lastb
```

### `finger`
User ki info.

```bash
finger username
```

### `useradd`
Naya user banata hai (low-level).

```bash
sudo useradd -m newuser
sudo useradd -m -s /bin/bash user
sudo useradd -m -G sudo user
```

### `adduser`
Friendly interactive user creation (Debian/Kali).

```bash
sudo adduser newuser
sudo adduser --disabled-password user
sudo adduser --gecos '' user
```

### `userdel`
User delete karta hai. -r se home bhi delete.

```bash
sudo userdel olduser
sudo userdel -r olduser
```

### `usermod`
User ki settings badalta hai. -aG se group add karo.

```bash
sudo usermod -aG sudo username
sudo usermod -s /bin/bash username
sudo usermod -L username  # account lock
```

### `groupadd`
Naya group banata hai.

```bash
sudo groupadd developers
```

### `groupdel`
Group delete karta hai.

```bash
sudo groupdel developers
```

### `groupmod`
Group ka naam/GID badalta hai.

```bash
sudo groupmod -n newname oldname
```

### `gpasswd`
Group membership manage karta hai.

```bash
sudo gpasswd -a user group
sudo gpasswd -d user group
```

### `newgrp`
Naye group mein switch karta hai.

```bash
newgrp developers
```

### `passwd`
Password badalta hai.

```bash
passwd
sudo passwd username
passwd -S username
```

### `chage`
Password expiry policies.

```bash
sudo chage -l username
sudo chage -M 90 username
```

### `chpasswd`
Batch mein passwords set karta hai.

```bash
echo 'user:pass' | sudo chpasswd
```

### `chfn`
User ka full name/office info badalta hai.

```bash
chfn
```

### `chsh`
Default shell badalta hai.

```bash
chsh -s /bin/zsh
```

### `chown`
File ka owner badalta hai.

```bash
sudo chown user:group file.txt
sudo chown -R user:group directory/
sudo chown user file.txt
```

### `chgrp`
File ka group badalta hai.

```bash
sudo chgrp developers file.txt
sudo chgrp -R developers directory/
```

### `chmod`
Permissions badalta hai. r=4 w=2 x=1. 755 = rwxr-xr-x.

```bash
chmod 755 script.sh
chmod +x script.sh
chmod -R 644 directory/
chmod u+s file  # SUID
```

### `umask`
Nayi files ke default permissions ka mask.

```bash
umask
umask 022
umask -S
```

### `sudo`
Kisi aur user (usually root) ke taur par command chalata hai.

```bash
sudo apt update
sudo -u user command
sudo -i
sudo -l  # kya allowed hai
```

### `su`
User switch karta hai. su - se uska poora environment milta hai.

```bash
su - username
su -
su -c 'command' root
```

### `grpck`
Group file ki integrity check.

```bash
sudo grpck
```

### `pwconv`
Passwords ko /etc/shadow mein convert karta hai.

```bash
sudo pwconv
```

### `pwunconv`
Shadow passwords ko wapas passwd mein le aata hai.

```bash
sudo pwunconv
```

### `grpconv`
Group shadow file banata hai.

```bash
sudo grpconv
```

### `grpunconv`
Group shadow wapas merge karta hai.

```bash
sudo grpunconv
```

### `newaliases`
Mail aliases ka database rebuild karta hai.

```bash
sudo newaliases
```

---

## Networking

### `ping`
Check karta hai ke host reachable hai ya nahi.

```bash
ping google.com
ping -c 4 google.com
ping -i 2 google.com
```

### `ip`
Modern network tool: IP, routes, interfaces.

```bash
ip addr show
ip route show
sudo ip link set eth0 up
```

### `ifconfig`
Network interfaces ki config (purana, ip use karo).

```bash
ifconfig
ifconfig eth0
sudo ifconfig eth0 up
```

### `ifup`
Interface on karta hai.

```bash
sudo ifup eth0
```

### `ifdown`
Interface off karta hai.

```bash
sudo ifdown eth0
```

### `iwconfig`
Wireless interface ki config.

```bash
iwconfig
```

### `nmcli`
NetworkManager ka command-line tool.

```bash
nmcli device status
nmcli dev wifi list
```

### `ethtool`
Network card ki settings/speed.

```bash
sudo ethtool eth0
```

### `hostname`
System ka hostname dikhata/set karta hai.

```bash
hostname
sudo hostname newname
hostname -f
```

### `hostnamectl`
Hostname ko permanently manage karta hai.

```bash
hostnamectl
sudo hostnamectl set-hostname kali
```

### `netstat`
Network connections aur ports (purana, ss use karo).

```bash
netstat -tulpn
netstat -an | grep LISTEN
netstat -rn
```

### `ss`
netstat ka modern tez replacement.

```bash
ss -tulpn
ss -an | grep LISTEN
ss -tn state established
```

### `route`
Routing table dekhta/badalta hai.

```bash
route -n
sudo route add default gw 192.168.1.1
route del default
```

### `arp`
ARP table (IP se MAC mapping).

```bash
arp -a
arp -d 192.168.1.1
arp -s 192.168.1.1 aa:bb:cc:dd:ee:ff
```

### `arpwatch`
ARP activity monitor karta hai (network change detect).

```bash
sudo arpwatch -i eth0
```

### `traceroute`
Packet ka raasta (hops) dikhata hai.

```bash
traceroute google.com
traceroute -n google.com
traceroute -m 20 google.com
```

### `tracepath`
traceroute jaisa, root ke bina.

```bash
tracepath google.com
```

### `nslookup`
DNS lookup (simple).

```bash
nslookup google.com
nslookup -type=MX example.com
nslookup google.com 8.8.8.8
```

### `dig`
DNS lookup (detailed, pro tool).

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
Domain ki registration info.

```bash
whois example.com
```

### `nmap`
Port scanner / network discovery. ⚠ Sirf authorized targets par chalao.

```bash
nmap localhost
nmap -sn 192.168.1.0/24  # live hosts
nmap -p 80,443 example.com
nmap -sV -sC target  # version + default scripts
```

### `nc`
Netcat: TCP/UDP connections, listener, file transfer. (netcat bhi isi ka naam hai).

```bash
nc -l -p 8080  # listener
nc example.com 80
nc -zv example.com 80  # port check
```

### `telnet`
Raw TCP connection kholta hai (service testing).

```bash
telnet mail.example.com 25
telnet localhost 80
```

### `tcpdump`
Network packets capture karta hai.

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
Network traffic ke monthly/daily stats.

```bash
vnstat -d
```

### `ssh`
Remote machine par secure login.

```bash
ssh user@server.com
ssh -p 2222 user@server.com
ssh -i key.pem user@server.com
ssh -L 8080:localhost:80 user@server  # port forward
```

### `scp`
SSH ke zariye files copy karta hai.

```bash
scp file.txt user@server:/tmp/
scp -r directory/ user@server:/home/
scp -P 2222 file.txt user@server:/tmp/
```

### `ftp`
FTP server se connect (insecure).

```bash
ftp server.com
```

### `ncftp`
Behtar FTP client.

```bash
ncftp server.com
```

### `tftp`
Simple/trivial file transfer (UDP).

```bash
tftp 192.168.1.1
```

### `wget`
Internet se file download.

```bash
wget https://example.com/file.zip
wget -O output.zip https://example.com/file.zip
wget -r -np https://example.com/
```

### `curl`
URLs se data lena/bhejna. APIs aur web testing ke liye best.

```bash
curl https://example.com
curl -O https://example.com/file.zip
curl -X POST https://api.example.com/data
curl -I https://example.com  # sirf headers
```

### `iptables`
⚠ Linux firewall rules. Galat rule se aap khud lock ho sakte ho.

```bash
sudo iptables -L -n -v
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -F  # ⚠ sab rules saaf
```

### `iptables-save`
Firewall rules ko backup/dump karta hai.

```bash
sudo iptables-save > rules.v4
```

### `smbclient`
Windows/Samba shares se connect.

```bash
smbclient -L //server -N
smbclient //server/share -U user
```

### `smbstatus`
Active Samba connections.

```bash
sudo smbstatus
```

### `smbd`
Samba server daemon.

```bash
sudo systemctl status smbd
```

### `testparm`
Samba config ki syntax check.

```bash
testparm
```

### `apachectl`
Apache web server control.

```bash
sudo apachectl start
sudo apachectl configtest
```

### `httpd`
Apache server binary.

```bash
sudo httpd -t
```

### `mailq`
Mail queue dekhta hai.

```bash
mailq
```

### `wall`
Sab logged-in users ko message bhejta hai.

```bash
wall 'Server restart hoga'
```

### `write`
Kisi ek user ko message bhejta hai.

```bash
write username
```

### `mesg`
Messages receive karna allow/deny.

```bash
mesg n
```

### `talk`
Users ke beech real-time terminal chat.

```bash
talk user
```

### `minicom`
Serial port terminal.

```bash
sudo minicom -s
```

### `cu`
Remote system/serial se connect.

```bash
cu -l /dev/ttyUSB0
```

### `tty`
Current terminal device ka naam.

```bash
tty
```

### `lpr`
File print karta hai.

```bash
lpr file.txt
```

### `lpq`
Print queue dekhta hai.

```bash
lpq
```

### `lprm`
Print job cancel.

```bash
lprm 12
```

---

## Disk & File System

### `mount`
Filesystem/partition ko folder par attach karta hai.

```bash
sudo mount /dev/sdb1 /mnt
sudo mount -t ext4 /dev/sdb1 /mnt
mount | grep /dev
```

### `umount`
Mounted filesystem ko safely detach karta hai.

```bash
sudo umount /mnt
sudo umount /dev/sdb1
sudo umount -l /mnt
```

### `fdisk`
⚠ Partition table manage karta hai.

```bash
sudo fdisk -l
sudo fdisk /dev/sdb
sudo fdisk -l /dev/sda
```

### `cfdisk`
fdisk ka menu-based friendly version.

```bash
sudo cfdisk /dev/sdb
```

### `sfdisk`
Scriptable partitioning, partition table backup/restore.

```bash
sudo sfdisk -d /dev/sda > table.txt
```

### `parted`
⚠ Modern partitioning tool (GPT support).

```bash
sudo parted /dev/sda print
sudo parted -l
```

### `mkfs`
⚠ Partition ko format karke filesystem banata hai (data udh jata hai!).

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs -t ext4 /dev/sdb1
sudo mkfs.vfat /dev/sdb1
```

### `mke2fs`
ext2/3/4 filesystem banata hai.

```bash
sudo mke2fs -t ext4 /dev/sdb1
```

### `fsck`
Filesystem check aur repair. Unmounted partition par chalao.

```bash
sudo fsck /dev/sda1
sudo fsck -y /dev/sda1
sudo fsck -n /dev/sda1  # sirf check
```

### `e2fsck`
ext filesystem ka checker.

```bash
sudo e2fsck -f /dev/sdb1
```

### `tune2fs`
ext filesystem ki settings tune karta hai.

```bash
sudo tune2fs -l /dev/sda1
```

### `dumpe2fs`
ext filesystem ki deep info.

```bash
sudo dumpe2fs -h /dev/sda1
```

### `hdparm`
Disk ki settings/speed test.

```bash
sudo hdparm -Tt /dev/sda
```

### `blkid`
Partitions ke UUID aur type.

```bash
blkid
blkid /dev/sda1
sudo blkid -o list
```

### `dd`
⚠ Low-level copy/convert. Disk image banane, USB flash karne mein. Galat of= se disk udh sakti hai!

```bash
dd if=/dev/sda of=backup.img
dd if=/dev/zero of=file.bin bs=1M count=100
dd if=file.iso of=/dev/sdb  # ⚠ target dobara check karo
```

### `mkswap`
Swap area banata hai.

```bash
sudo mkswap /dev/sdb2
sudo mkswap /swapfile
```

### `swapon`
Swap on karta hai.

```bash
sudo swapon /dev/sdb2
sudo swapon -a
swapon --show
```

### `swapoff`
Swap off karta hai.

```bash
sudo swapoff -a
```

### `losetup`
File ko loop device bana kar mount karne deta hai.

```bash
sudo losetup -fP disk.img
```

### `mkisofs`
ISO image banata hai.

```bash
mkisofs -o out.iso folder/
```

### `eject`
CD/removable media eject.

```bash
eject /dev/cdrom
```

### `mdadm`
Software RAID manage karta hai.

```bash
sudo mdadm --detail /dev/md0
```

### `sync`
Memory buffers ko disk par flush karta hai.

```bash
sync
```

### `badblocks`
Disk ke bad sectors scan.

```bash
sudo badblocks -v /dev/sdb
```

---

## Compression & Archiving

### `tar`
Files ko ek archive mein jorta hai (compress optionally). c create, x extract, t list, z gzip, f file.

```bash
tar -czf archive.tar.gz directory/
tar -xzf archive.tar.gz
tar -tf archive.tar.gz
tar -xzf a.tar.gz -C /tmp
```

### `gzip`
File ko compress karta hai (.gz).

```bash
gzip file.txt
gzip -9 largefile.txt
gzip -d file.txt.gz
```

### `gunzip`
.gz ko decompress karta hai.

```bash
gunzip file.txt.gz
gunzip -c file.txt.gz
```

### `zip`
.zip archive banata hai.

```bash
zip archive.zip file.txt
zip -r archive.zip directory/
zip -e archive.zip file.txt  # password
```

### `unzip`
.zip extract karta hai.

```bash
unzip archive.zip
unzip -l archive.zip
unzip -d output/ archive.zip
unzip -P pass archive.zip
```

### `bzip2`
bzip2 compression (.bz2).

```bash
bzip2 file.txt
bzip2 -d file.txt.bz2
```

### `bunzip2`
.bz2 decompress.

```bash
bunzip2 file.txt.bz2
bunzip2 -k file.txt.bz2
```

### `bzip2recover`
Corrupt bzip2 file ke bachay hue blocks nikalta hai.

```bash
bzip2recover broken.bz2
```

### `compress`
Purana .Z compression.

```bash
compress file.txt
```

### `uncompress`
.Z decompress.

```bash
uncompress file.txt.Z
```

### `cpio`
Archive tool (tar jaisa).

```bash
find . -name '*.txt' | cpio -o > archive.cpio
cpio -i < archive.cpio
cpio -tv < archive.cpio
```

### `ar`
Static libraries (.a) ke archives.

```bash
ar t libx.a
```

### `rar`
RAR archive banata hai.

```bash
rar a archive.rar folder/
```

### `unrar`
RAR extract karta hai.

```bash
unrar x archive.rar
```

### `zcat`
Compressed .gz file bina extract kiye print.

```bash
zcat file.gz
```

### `zless`
Compressed file ko less mein dekho.

```bash
zless file.gz
```

### `zdiff`
Compressed files compare.

```bash
zdiff a.gz b.gz
```

### `zgrep`
Compressed files ke andar search.

```bash
zgrep 'error' log.gz
```

### `zipinfo`
Zip ke andar ki files ki detail.

```bash
zipinfo archive.zip
```

### `bzcat`
.bz2 ko print karta hai.

```bash
bzcat file.bz2
```

### `bzgrep`
.bz2 ke andar search.

```bash
bzgrep pattern file.bz2
```

### `bzless`
.bz2 ko less mein dekho.

```bash
bzless file.bz2
```

### `bzdiff`
.bz2 files compare.

```bash
bzdiff a.bz2 b.bz2
```

### `bzmore`
.bz2 ko more mein dekho.

```bash
bzmore file.bz2
```

### `bzcmp`
.bz2 byte compare.

```bash
bzcmp a.bz2 b.bz2
```

---

## Process Management

### `kill`
Process ko signal bhejta hai (PID se). -9 force kill.

```bash
kill 1234
kill -9 1234
kill -HUP 1234
```

### `pkill`
Naam se process kill.

```bash
pkill nginx
pkill -f 'python script.py'
pkill -u username
```

### `killall`
Naam se saari matching processes kill.

```bash
killall firefox
killall -9 processname
killall -u username
```

### `pgrep`
Naam se process ke PID dhoondta hai.

```bash
pgrep nginx
pgrep -u username
pgrep -f 'python script'
```

### `nice`
Nayi process ko priority ke saath chalata hai (-20 high, 19 low).

```bash
nice -n 10 command
nice -n 19 longtask.sh
```

### `renice`
Chalti process ki priority badalta hai.

```bash
renice +5 1234
renice -n 10 -p 1234
```

### `jobs`
Current shell ke background jobs.

```bash
jobs
jobs -l
jobs -p
```

### `fg`
Background job ko foreground mein lata hai.

```bash
fg
fg %1
```

### `bg`
Stopped job ko background mein chalata hai (Ctrl+Z ke baad).

```bash
bg
bg %1
```

### `nohup`
Terminal band hone ke baad bhi process chalti rehti hai.

```bash
nohup command &
nohup python script.py > output.log 2>&1 &
```

### `disown`
Job ko shell se alag kar deta hai.

```bash
disown %1
```

### `screen`
Terminal sessions jo detach/reattach ho sakte hain.

```bash
screen -S mysession
screen -r mysession  # Ctrl+A phir D = detach
```

### `tmux`
Modern terminal multiplexer: panes aur sessions.

```bash
tmux new -s mysession
tmux attach -t mysession  # Ctrl+B phir D = detach
```

### `strace`
Process ke system calls trace karta hai. Reverse engineering mein bohat useful.

```bash
strace ./a.out
strace -p 1234
strace -e openat ./a.out
```

### `ltrace`
Library function calls trace karta hai. (strcmp wale CTF crackmes ke liye best).

```bash
ltrace ./a.out
```

### `skill`
Signal bhejna / process control (purana).

```bash
skill -STOP -u user
```

### `psnice`
Process priority dikhata/badalta hai.

```bash
psnice 1234
```

### `at`
Command ko ek baar kisi waqt par schedule.

```bash
echo 'ls -l' | at 15:00
at -f script.sh 15:00
```

### `atq`
Scheduled at jobs ki list.

```bash
atq
```

### `atrm`
Scheduled at job hatata hai.

```bash
atrm 3
```

### `atd`
at jobs chalane wala daemon.

```bash
sudo systemctl status atd
```

### `batch`
System idle hone par job chalata hai.

```bash
echo 'script.sh' | batch
```

### `chrt`
Real-time scheduling policy/priority.

```bash
chrt -p 1234
```

### `setsid`
Nayi session mein process chalata hai (terminal se alag).

```bash
setsid ./script.sh
```

---

## System Configuration

### `crontab`
Recurring jobs schedule karta hai. Format: min hour day month weekday.

```bash
crontab -e
crontab -l
crontab -r
*/5 * * * * /path/script.sh  # har 5 min
```

### `cron`
Cron service jo scheduled jobs chalati hai.

```bash
sudo systemctl status cron
```

### `systemctl`
systemd services control. start/stop/enable/status.

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl status nginx
sudo systemctl enable nginx  # boot par auto-start
```

### `service`
Services start/stop (purana style).

```bash
sudo service nginx start
sudo service nginx restart
sudo service nginx status
```

### `chkconfig`
Services ka startup level (RedHat purana).

```bash
chkconfig --list
```

### `update-rc.d`
Debian mein boot services configure.

```bash
sudo update-rc.d ssh defaults
```

### `timedatectl`
Date/time/timezone/NTP manage.

```bash
timedatectl
sudo timedatectl set-timezone Asia/Karachi
```

### `hwclock`
Hardware clock sync/set.

```bash
sudo hwclock --systohc
```

### `clock`
hwclock ka purana naam.

```bash
sudo clock -r
```

### `rdate`
Remote server se time sync.

```bash
sudo rdate -s time.nist.gov
```

### `zdump`
Timezone info dikhata hai.

```bash
zdump Asia/Karachi
```

### `locale`
Language/locale settings dikhata hai.

```bash
locale
locale -a
```

### `localectl`
Locale aur keyboard layout manage.

```bash
localectl status
```

### `loadkeys`
Keyboard layout load.

```bash
sudo loadkeys us
```

### `stty`
Terminal ki settings.

```bash
stty -a
stty -echo  # password input chhupana
```

### `ulimit`
Process resource limits (open files, stack).

```bash
ulimit -a
ulimit -n 4096
ulimit -c unlimited  # core dumps on
```

### `alias`
Command ka shortcut naam banata hai.

```bash
alias ll='ls -alF'
alias grep='grep --color=auto'
alias ..='cd ..'
```

### `unalias`
Alias hatata hai.

```bash
unalias ll
unalias -a
```

### `export`
Environment variable set karta hai taake child processes use kar saken.

```bash
export PATH=$PATH:/usr/local/bin
export VAR=value
export -p
```

### `set`
Shell options/variables. set -x debug trace, set -e error par ruk jao.

```bash
set -x
set +x
set -e
```

### `unset`
Variable ya function hatata hai.

```bash
unset VAR
unset -f function_name
```

### `env`
Environment variables dikhata ya custom env mein command chalata hai.

```bash
env
env | grep PATH
env VAR=value command
```

### `sysctl`
Kernel parameters runtime par badalta hai.

```bash
sysctl -a
sudo sysctl -w net.ipv4.ip_forward=1
```

### `lsmod`
Loaded kernel modules ki list.

```bash
lsmod
```

### `modprobe`
Kernel module load/unload (dependencies ke saath).

```bash
sudo modprobe module
sudo modprobe -r module
```

### `insmod`
Module seedha insert karta hai.

```bash
sudo insmod module.ko
```

### `rmmod`
Module remove karta hai.

```bash
sudo rmmod module
```

### `depmod`
Module dependencies ka map banata hai.

```bash
sudo depmod -a
```

### `modinfo`
Kernel module ki detail.

```bash
modinfo module
```

### `chroot`
Process ke liye naya root directory set karta hai (sandbox jaisa).

```bash
sudo chroot /newroot /bin/bash
```

### `dircolors`
ls ke colors customize.

```bash
dircolors -p
```

### `quota`
User ka disk quota dekhta hai.

```bash
quota -u user
```

### `edquota`
User quota edit.

```bash
sudo edquota user
```

### `quotaon`
Quota enable.

```bash
sudo quotaon -v /home
```

### `quotaoff`
Quota disable.

```bash
sudo quotaoff -v /home
```

### `quotacheck`
Quota files scan/update.

```bash
sudo quotacheck -cug /home
```

### `repquota`
Quota ki report.

```bash
sudo repquota -a
```

### `setserial`
Serial port config.

```bash
setserial -g /dev/ttyS0
```

### `setleds`
Keyboard LEDs control.

```bash
setleds +num
```

### `showkey`
Keyboard keycodes dikhata hai.

```bash
sudo showkey
```

### `ntsysv`
Services ka text menu (RedHat).

```bash
sudo ntsysv
```

### `apmd`
Power management daemon.

```bash
apmd
```

### `fbset`
Framebuffer resolution.

```bash
fbset
```

---

## Package Management

### `apt`
Debian/Ubuntu/Kali ka main package manager.

```bash
sudo apt update
sudo apt install nginx
sudo apt remove nginx
sudo apt upgrade
apt search keyword
```

### `apt-get`
apt ka purana/scripts wala version.

```bash
sudo apt-get update
sudo apt-get install nginx
sudo apt-get remove nginx
```

### `aptitude`
apt ka interactive frontend.

```bash
sudo aptitude install nginx
sudo aptitude update
sudo aptitude search nginx
```

### `dpkg`
.deb packages direct install/query.

```bash
sudo dpkg -i package.deb
dpkg -l | grep nginx
sudo dpkg -r package
```

### `yum`
RedHat/CentOS ka purana manager.

```bash
sudo yum install nginx
sudo yum update
sudo yum remove nginx
```

### `dnf`
yum ka modern replacement (Fedora/RHEL).

```bash
sudo dnf install nginx
sudo dnf update
sudo dnf remove nginx
```

### `rpm`
.rpm packages install/query.

```bash
rpm -ivh package.rpm
rpm -qa | grep nginx
rpm -qi package
```

### `pacman`
Arch Linux ka package manager.

```bash
sudo pacman -S nginx
sudo pacman -Syu
sudo pacman -R nginx
```

### `zypper`
openSUSE ka manager.

```bash
sudo zypper install nginx
```

### `emerge`
Gentoo ka manager.

```bash
sudo emerge nginx
```

### `snap`
Snap packages (Ubuntu).

```bash
sudo snap install code
snap list
sudo snap remove code
```

### `flatpak`
Flatpak sandboxed apps.

```bash
flatpak install flathub org.app.Name
flatpak list
```

---

## Scripting & Programming

### `bash`
Bash shell: scripts chalata hai.

```bash
bash script.sh
bash -x script.sh  # debug
bash -c 'echo hello'
```

### `sh`
POSIX shell.

```bash
sh script.sh
sh -x script.sh
sh -c 'command'
```

### `python`
Python interpreter.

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
C compiler.

```bash
gcc -o program program.c
gcc -Wall -o program program.c
gcc -O2 -o program program.c
gcc -g -o program program.c  # gdb ke liye debug symbols
```

### `g++`
C++ compiler.

```bash
g++ -o prog prog.cpp
g++ -std=c++17 -o prog prog.cpp
```

### `cc`
C compiler (gcc ka alias).

```bash
cc -o prog prog.c
```

### `cpp`
C preprocessor.

```bash
cpp file.c
```

### `make`
Makefile se build karta hai.

```bash
make
make clean
make install
```

### `cmake`
Build files generate karta hai.

```bash
cmake ..
cmake --build .
```

### `autoconf`
configure script banata hai.

```bash
autoconf
```

### `automake`
Makefile.in generate.

```bash
automake --add-missing
```

### `aclocal`
aclocal.m4 banata hai.

```bash
aclocal
```

### `autoheader`
config header template banata hai.

```bash
autoheader
```

### `autoreconf`
Sab autotools dobara chalata hai.

```bash
autoreconf -i
```

### `autoupdate`
Purane autoconf files update.

```bash
autoupdate
```

### `bison`
Parser generator.

```bash
bison -d parser.y
```

### `gdb`
Debugger: programs ko step by step chalao, memory dekho (PWN/RE ke liye must).

```bash
gdb ./a.out
gdb -q ./a.out  # (andar: break main, run, next, x/20x $sp, info registers)
```

### `ldd`
Binary ki shared libraries dikhata hai.

```bash
ldd /bin/ls
```

### `objdump`
Binary ko disassemble karta hai.

```bash
objdump -d a.out
objdump -M intel -d a.out
objdump -s -j .data a.out
```

### `nm`
Binary ke symbols/function names.

```bash
nm a.out
nm -D lib.so
```

### `readelf`
ELF binary ke headers/sections.

```bash
readelf -h a.out
readelf -S a.out
readelf -s a.out
```

### `strings`
Binary mein se readable text nikalta hai. CTF ka pehla step.

```bash
strings a.out
strings -n 8 file.bin
strings file | grep -i flag
```

### `addr2line`
Address se source file/line batata hai.

```bash
addr2line -e a.out 0x401136
```

### `ranlib`
Static library ka index banata hai.

```bash
ranlib libx.a
```

### `ctags`
Source code ke tags banata hai.

```bash
ctags -R .
```

### `cscope`
Source code browse/search.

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
Purana version control.

```bash
cvs checkout project
```

### `expect`
Interactive programs ko automate (prompts ka jawab).

```bash
expect script.exp
```

---

## Backup & Checksums

### `md5sum`
File ka MD5 hash nikalta/verify karta hai.

```bash
md5sum file.txt
md5sum -c sums.md5
```

### `sha256sum`
SHA-256 hash (md5 se behtar). (Doc mein nahi par bohat kaam ka).

```bash
sha256sum file.txt
```

### `sum`
Purana simple checksum.

```bash
sum file.txt
```

### `hash`
Shell ka remembered command paths.

```bash
hash
hash -r
```

### `uuencode`
Binary ko text mein encode karta hai.

```bash
uuencode file.bin file.bin > file.uu
```

### `uudecode`
uuencoded file decode.

```bash
uudecode file.uu
```

### `gzexe`
Executable ko compress karta hai (self-extracting).

```bash
gzexe script.sh
```

### `dump`
⚠ Filesystem ka backup.

```bash
sudo dump -0u -f backup.dump /dev/sda1
```

### `restore`
dump ke backup se restore.

```bash
sudo restore -rf backup.dump
```

### `rmt`
Remote tape server (backup).

```bash
/usr/sbin/rmt
```

---

## Help & Misc Utilities

### `man`
Manual pages. Kisi bhi command ki poori help.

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
Command ka ek line ka description.

```bash
whatis ls
whatis -w 'passwd*'
```

### `apropos`
Keyword se commands dhoondta hai.

```bash
apropos 'copy file'
apropos -e keyword
```

### `echo`
Text print karta hai.

```bash
echo 'Hello World'
echo $PATH
echo -e 'Line1\nLine2'
```

### `printf`
Formatted output (echo se zyada control).

```bash
printf '%s\n' 'Hello'
printf 'Name: %s\nAge: %d\n' 'John' 25
```

### `history`
Purani commands ki list.

```bash
history
history | grep 'ls'
history -c
```

### `fc`
Pichli command edit karke dobara chalata hai.

```bash
fc
fc -l
```

### `xargs`
Input ko arguments bana kar command chalata hai.

```bash
find . -name '*.txt' | xargs rm
echo 'file1 file2' | xargs ls
find . -type f | xargs grep 'pattern'
```

### `yes`
Baar baar 'y' (ya diya hua text) print karta hai.

```bash
yes | command
yes n | command
```

### `sleep`
Kuch der ruk jao.

```bash
sleep 5
sleep 1m
sleep 2h
```

### `seq`
Numbers ki sequence banata hai.

```bash
seq 1 10
seq 0 5 100
```

### `bc`
Calculator.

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
Number ke prime factors.

```bash
factor 360
```

### `units`
Units convert karta hai.

```bash
units '10 km' 'miles'
```

### `clear`
Screen saaf karta hai.

```bash
clear
```

### `reset`
Kharab terminal ko reset karta hai.

```bash
reset
```

### `script`
Terminal session ko record karta hai.

```bash
script session.log
```

### `scriptreplay`
Recorded session dobara play.

```bash
scriptreplay timing.log session.log
```

### `xdg-open`
File/URL ko default app mein kholta hai.

```bash
xdg-open file.pdf
```

### `hexdump`
Binary ka hex view.

```bash
hexdump -C file.bin
hexdump -C file.bin | head
```

### `iconv`
Text encoding convert karta hai.

```bash
iconv -f utf-8 -t ascii//TRANSLIT file.txt
```

### `getent`
Users/groups/hosts databases se entries.

```bash
getent passwd
getent group sudo
```

### `ipcs`
Shared memory/queues/semaphores dikhata hai.

```bash
ipcs -a
```

### `ipcrm`
IPC objects remove karta hai.

```bash
ipcrm -m 123
```

### `exec`
Current shell ko kisi command se replace karta hai.

```bash
exec bash
exec > out.log
```

### `case`
Bash script mein multi-condition check.

```bash
case $x in a) echo A;; *) echo other;; esac
```

### `install`
File copy + permissions set ek saath.

```bash
install -m 755 script /usr/local/bin/
```

### `gs`
Ghostscript: PDF/PS convert aur compress.

```bash
gs -sDEVICE=png16m -o out.png in.pdf
```

### `import`
ImageMagick: screenshot capture.

```bash
import screenshot.png
```

### `hostid`
System ka numeric host ID.

```bash
hostid
```

### `domainname`
NIS domain name.

```bash
domainname
```

### `pinky`
User info (finger ka halka version).

```bash
pinky
```

### `banner`
Bara text banner banata hai.

```bash
banner hello
```

### `biff`
Mail notification on/off.

```bash
biff y
```

### `accton`
Process accounting on/off.

```bash
sudo accton /var/log/pacct
```

### `acpi`
Battery/power info.

```bash
acpi -b
```

### `acpid`
ACPI events daemon.

```bash
sudo systemctl status acpid
```

### `amixer`
Audio volume control.

```bash
amixer set Master 50%
```

### `aplay`
Audio files play.

```bash
aplay sound.wav
```

### `aplaymidi`
MIDI files play.

```bash
aplaymidi -p 14 song.mid
```

### `aumix`
Audio mixer (purana).

```bash
aumix -v 50
```

### `agetty`
Terminal/login prompt (alternative getty).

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
Virtual terminal switch.

```bash
sudo chvt 2
```

### `cupsd`
CUPS printing daemon.

```bash
sudo systemctl status cups
```

### `dir`
ls jaisa directory listing.

```bash
dir
```

### `disable`
Bash builtin ko disable karta hai.

```bash
enable -n echo
```

### `dosfsck`
FAT filesystem check.

```bash
sudo dosfsck /dev/sdb1
```

### `fc-cache`
Font cache rebuild.

```bash
fc-cache -fv
```

### `fc-list`
Installed fonts ki list.

```bash
fc-list
```

### `lilo`
Purana bootloader.

```bash
sudo lilo
```

### `mkbootdisk`
Bootable disk banata hai.

```bash
mkbootdisk --device /dev/fd0
```

### `mkinitrd`
Initrd image banata hai (purana).

```bash
mkinitrd
```

### `mkdosfs`
FAT filesystem banata hai (mkfs.vfat jaisa).

```bash
sudo mkdosfs /dev/sdb1
```

### `fsck.ext2`
ext2 filesystem check.

```bash
sudo fsck.ext2 /dev/sdb1
```

### `fsck.minix`
Minix filesystem check.

```bash
sudo fsck.minix /dev/sdb1
```

### `mkfs.ext2`
ext2 filesystem banata hai.

```bash
sudo mkfs.ext2 /dev/sdb1
```

### `mkfs.minix`
Minix filesystem banata hai.

```bash
sudo mkfs.minix /dev/sdb1
```

### `mkfs.msdos`
FAT filesystem banata hai.

```bash
sudo mkfs.msdos /dev/sdb1
```

### `fdformat`
Floppy format (purana).

```bash
fdformat /dev/fd0
```

### `lndir`
Directory tree ke symlinks banata hai.

```bash
lndir /src /dst
```

### `symlinks`
Symbolic links scan/fix karta hai.

```bash
symlinks -r .
```

### `resize`
Terminal ka size set karta hai.

```bash
resize
```

### `setconsole`
Console device badalta hai.

```bash
setconsole /dev/tty2
```

### `sndconfig`
Sound card config (purana).

```bash
sndconfig
```

### `uuname`
UUCP naam.

```bash
uuname
```

### `uuto`
UUCP se file bhejna.

```bash
uuto file user
```

### `uupick`
UUCP se file receive.

```bash
uupick
```

### `uucico`
UUCP transfer daemon.

```bash
uucico
```

### `uulog`
UUCP logs.

```bash
uulog
```

### `dip`
Dial-up IP.

```bash
dip
```

### `sliplogin`
SLIP login.

```bash
sliplogin
```

### `ytalk`
Multi-user talk.

```bash
ytalk user
```

### `pppstats`
PPP stats.

```bash
pppstats
```

### `rwho`
Network users list (rwho).

```bash
rwho
```

### `ftpshut`
FTP server schedule shutdown.

```bash
ftpshut now
```

### `ftpwho`
FTP users dikhata hai.

```bash
ftpwho
```

### `ftpcount`
FTP connections count.

```bash
ftpcount
```

### `mtoolstest`
mtools config test.

```bash
mtoolstest
```

### `jed`
Editor (jed).

```bash
jed file.txt
```

### `joe`
Editor (joe).

```bash
joe file.txt
```

### `pico`
Editor (pico, nano jaisa).

```bash
pico file.txt
```

### `mmd`
DOS image mein directory banata hai (mtools).

```bash
mmd -i disk.img ::dir
```

---

## Bonus: CTF / Security One-Liners

### `Pehla look on unknown file`
Har challenge file par yeh teen commands sabse pehle.

```bash
file chall
strings -n 8 chall | grep -i flag
xxd chall | head
```

### `Binary checksec/ELF info`
Binary ki protections aur sections.

```bash
readelf -h chall
objdump -M intel -d chall | less
checksec --file=chall
```

### `Library calls trace`
Crackme mein strcmp argument dekhne ke liye.

```bash
ltrace ./chall
strace ./chall
```

### `Web server quick share`
Files transfer ke liye turant HTTP server.

```bash
python3 -m http.server 8000
```

### `Reverse shell listener`
Authorized lab/CTF mein listener.

```bash
nc -lvnp 4444
```

### `Base64 encode/decode`
CTF mein sabse common encoding.

```bash
echo 'text' | base64
echo 'dGV4dAo=' | base64 -d
```

### `Hex se text`
Hex ko bytes mein convert.

```bash
echo '666c6167' | xxd -r -p
```

### `Recursive search for flag`
Poori directory mein flag format dhoondo.

```bash
grep -rn 'flag{' .
grep -rE 'TAS\{.*\}' .
```

### `SUID binaries dhoondo`
Privilege escalation ke liye.

```bash
find / -perm -4000 -type f 2>/dev/null
```

### `Open ports local`
Kaun si services chal rahi hain.

```bash
ss -tulpn
```

### `Embedded files nikalo`
Image/file ke andar chhupi files.

```bash
binwalk -e file.png
foremost file.bin
```

### `Hash nikalo`
File integrity/identification.

```bash
sha256sum file
md5sum file
```

### `Ek hi line mein count`
Sabse zyada repeat hone wali lines.

```bash
sort file | uniq -c | sort -rn | head
```
