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

### 1. Alice -> Rabbit (Python Module Hijacking)
As we ssh into the system we are user Alice and checking at the home directory we find other users like Rabbit, Hatter. 
Checking the home directory we also find a python file called `walrus_and_the_carpenter.py` 

We have to find ways to elevate our privilges to any of the users. 
Using `sudo -l` we can check the what all tasks can user alice perform

<img width="810" height="561" alt="Screenshot 2026-07-02 at 18 43 17" src="https://github.com/user-attachments/assets/969fb850-b0de-4bfe-b0e2-c644fb3e5a5a" />

User Alice can run python on that python file as Rabbit. 
Now we just need to check a way we can try injecting some code to start a new shell but Alice doesn't have access to edit the file so we can check the contents of the file
<img width="810" height="561" alt="Screenshot 2026-07-02 at 18 44 00" src="https://github.com/user-attachments/assets/e6dcebca-2417-4715-8de4-05aa0079b904" />

The script execution relies on the standard `import random` statement. Because Python searches the current working directory for imports before checking standard system libraries, we can hijack this process.
```bash
# Create a rogue random.py library in Alice's home directory
echo 'import os; os.system("/bin/bash")' > /home/alice/random.py

# Execute the script as user rabbit
sudo -u rabbit /usr/bin/python3.6 /home/alice/walrus_and_the_carpenter.py
```
This drops us into Rabbit user. 
<img width="810" height="74" alt="Screenshot 2026-07-02 at 18 46 20" src="https://github.com/user-attachments/assets/4f2a95f6-b6f7-435f-86f3-edf921d02dce" />


### 2. Rabbit -> Hatter (PATH Poisoning) 
Now let's check the directory of Rabbit to see we have anything. We find an excutable `teaParty`. This file is SetUID. 
Running `strings teaParty` isolates an unsafe execution structure:
```bash
/bin/echo -n 'Probably by ' && date --date='next hour' -R
```

Because the binary calls `date` relatively rather than by its absolute path (`/bin/date`), we can poison the environment `$PATH`
We create a `date` file in home directory of Rabbit and add the path to the `PATH` variable. 

<img width="807" height="560" alt="Screenshot 2026-07-02 at 19 14 06" src="https://github.com/user-attachments/assets/c867c2cc-063c-4643-8ad3-62ec9e88b7e3" />

This elevates our shell session to the user hatter. Inspecting `/home/hatter/password.txt` provides the permanent SSH password for hatter.

## Phase 4 - Root Privilege Escalation (The Mad Hatter's Escape)

I tried all kinds of privilege escaltion techniques evenutally linux capabilities stood out
With solid credentials for `hatter`, we can perform system capability mapping.
```bash
getcap -r / 2>/dev/null
```

<img width="807" height="560" alt="Screenshot 2026-07-02 at 19 19 04" src="https://github.com/user-attachments/assets/5765f777-efd4-47c5-8659-c26f27397c3d" />

The `cap_setuid+ep` capability means that the `perl` binary can manipulate process UIDs arbitrarily, allowing it to force a transition directly to root status (UID 0).

We leverage this by forcing a runtime process UID swap via Perl: (I found this using **GTFObins**

For some reason while I was user `Rabbit` and elevated privilegs to `Hatter` I couldn't run the command:
```bash
perl -e 'use POSIX qw(setuid); POSIX::setuid(0); exec "/bin/bash";'
```
It showed that `Permission Denied`
<img width="807" height="560" alt="Screenshot 2026-07-02 at 19 22 03" src="https://github.com/user-attachments/assets/5170bce5-272a-4688-9a91-1555d7323c02" />

Then I used credentails we found in `password.txt` and logged in as user `hatter` I could run the above command to become `root`. 

<img width="807" height="560" alt="Screenshot 2026-07-02 at 19 24 12" src="https://github.com/user-attachments/assets/4298bb85-273f-4280-851d-fa55fc5aeb4f" />

Then we just grabbed all the flags from `/home/rabbit/root.txt` and `/root/user.txt`

## Hardening Remediations
1. Absolute Binary References: Ensure compiled system programs like teaParty reference dependencies natively using absolute routes (e.g., /bin/date).

2. Secure Library Isolation: Python operations running with higher user privileges should clear or validate runtime execution pathways (PYTHONPATH) to prevent context-based hijacking.

3. Audit Linux Capabilities: Restrict dangerous operational capabilities like cap_setuid to trusted administration contexts.



