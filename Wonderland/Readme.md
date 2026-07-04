# Wonderland - WriteUp

## Objectives
1. Find the user.txt and root.txt
2. Exploit the system to become the root

## Phase 1 :- Reconassiance and Web Enumeration

Every journey begins with scanning and knowing more about the system once we have better understanding of the system we can get into it. 
We will first start we scanning the network using `nmap` 

```bash
nmap -sV -sC -p- 10.64.134.116
```

`-sV` = shows the service version
`-sC` = runs default nmap scripts 
`-p-` = scans all the ports
<img width="1066" height="462" alt="Screenshot 2026-07-02 at 18 31 56" src="https://github.com/user-attachments/assets/8309e3a9-dcba-4ced-b722-7fe8d0c1bfec" />
As we can see there are only two open ports 
```text
22 - ssh
80 - http
```
What I usually do when I encounter such is that try to enumerate the web and find directories, some interesting files and subdomains before I even interact with the website from my browser.

So I ran `gobuster` 
```bash
gobuster dir -u http://10.64.134.116 -w /usr/share/wordlist/dirbuster/directory-list-1.0.txt
```
Depending on the output I sometimes add `-x` for extensions and finding files
<img width="1066" height="559" alt="Screenshot 2026-07-02 at 18 34 05" src="https://github.com/user-attachments/assets/d646c32d-9fa9-492b-a8d1-22278654b001" />

As we can observe that there is directory called `/r` and `img`. So the next logical sense would be enumerate those directories and I found the next directory called `/a`.
So now I am thinking that `/r/a/b/b/i/t` might we directory listing. 

But before exploring that idea lets see what the website and are there any details inside that or in source code 

## Phase 2 - Initial Access (Follow Down the rabbit hole)

There is an image in the homeage of wonderland website and I downloaded it to see if there are any hidden data inside using `steghide `
<img width="1066" height="559" alt="Screenshot 2026-07-02 at 18 38 46" src="https://github.com/user-attachments/assets/43bde73f-8c45-449c-9fcf-9f966882f922" />
Surely there was hint and our guess of the directory set just became true 

<img width="1432" height="658" alt="Screenshot 2026-07-02 at 18 40 09" src="https://github.com/user-attachments/assets/b934dcd9-4151-4670-a2b5-8bfee697fc6c" />
Checking the source code it looks like we found username and password for user `alice` 

Let's `ssh ` into it and finally we are inside the system 
<img width="1432" height="658" alt="Screenshot 2026-07-02 at 18 41 51" src="https://github.com/user-attachments/assets/95f9d0bc-eaf9-4360-8204-448415a1b50e" />

## Phase 3 - Lateral movement and Privilege Escalation


