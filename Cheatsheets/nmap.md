# 🔍 Nmap Cheatsheet

## Basic Scans
```bash
nmap <target>                    # Basic scan
nmap -sV <target>                # Version detection
nmap -sC <target>                # Default scripts
nmap -A <target>                 # OS + version + scripts + traceroute
nmap -p- <target>                # All 65535 ports
nmap -p 80,443,8080 <target>     # Specific ports
```

## Stealth & Speed
```bash
nmap -sS <target>                # SYN scan (stealth)
nmap -sU <target>                # UDP scan
nmap -T4 <target>                # Fast timing (T0-T5)
nmap -Pn <target>                # Skip host discovery
nmap -f <target>                 # Fragment packets (evade IDS)
```

## Output
```bash
nmap -oN output.txt <target>     # Normal output
nmap -oX output.xml <target>     # XML output
nmap -oG output.gnmap <target>   # Grepable output
nmap -oA output <target>         # All formats
```

## NSE Scripts
```bash
nmap --script vuln <target>              # Vuln scan
nmap --script http-enum <target>         # Web enumeration
nmap --script smb-enum-shares <target>   # SMB shares
nmap --script ftp-anon <target>          # FTP anonymous
nmap --script ssh-brute <target>         # SSH brute force
```

## Useful Combos
```bash
# Full recon
nmap -sC -sV -p- -oA full_scan <target>

# Quick top ports
nmap -sC -sV --top-ports 1000 <target>

# Subnet sweep
nmap -sn 192.168.1.0/24
```
