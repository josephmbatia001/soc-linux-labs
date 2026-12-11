# Linux SOC Lab - Joseph Mbatia
Kali Linux on VirtualBox | Dec 2026 | 9 Lessons

## Lesson 1 - Terminal & Navigation
pwd, ls, ls -l, ls -la, cd, cd .., cd ~, clear
Conclusion: I can move around Linux without a mouse.

## Lesson 2 - Files & Folders
touch, mkdir, cp, mv, rm, rm -r, cat
Conclusion: I can create, copy, move and delete files.

## Lesson 3 - Text, Search & Help
cat, less, head, tail, grep, find, man, --help
grep -i "failed" file
Conclusion: I can search logs like a SOC analyst.

## Lesson 4 - Users & Groups
whoami = joseph, id = uid=1000(joseph) groups sudo, who
who = joseph seat0 2026-12-10 06:14 - only me logged in
Conclusion: Normal user with sudo power.

## Lesson 5 - Installing & Updating
sudo apt update, sudo apt install <name>, which <name>
which python3
Conclusion: I can install tools.

## Lesson 6 - Permissions
ls -l = -rw-r--r--
chmod 600 = only me, chmod 777 = dangerous, chmod 644 = safe
Proof: chmod 600 test.txt -> -rw------- 1 joseph joseph
![chmod proof](chmod-600.jpg)
Conclusion: I can protect files.

## Lesson 7 - Processes & Ports
ss -tlnp = LISTEN 0.0.0.0:8000 python3 pid=16117
kill 16117 = closed, ss -tlnp = empty = safe
![port proof](port-8000.jpg)
Conclusion: I can open/close ports.

## Lesson 8 - Logs
ls -l /var/log/ - alternatives.log, boot.log, etc.
journalctl --list-boots = boots Dec 01-10
journalctl -p err = vmwgfx = VirtualBox graphics, not hacker
journalctl | grep -i "failed" = 1 FAILED LOGIN Dec 01 tty1 = I typed password wrong
![logs](var-log.jpg)
![boots](journalctl-boots.jpg)
Conclusion: I can tell system noise from real attack.

## Lesson 9 - Network
ip a = lo 127.0.0.1/8, eth0 10.0.2.15/24 VirtualBox NAT
ping -c 4 8.8.8.8 = 4 received, 0% loss, avg 21ms
nslookup google.com = 172.217.170.142 via 192.168.0.1
nmap not installed, ss -tlnp = empty = safe
![network](nslookup.jpg)
Conclusion: I can find IP, DNS, check open doors.

## Final SOC Skills
1. Navigate and manage files
2. Protect files with permissions
3. See processes and kill bad ones
4. See open ports and close them
5. Read logs and find failed logins
6. Find IP, test network, use DNS

## Certifications
- Cisco Learn-A-Thon 2025 - Cisco Networking Academy
