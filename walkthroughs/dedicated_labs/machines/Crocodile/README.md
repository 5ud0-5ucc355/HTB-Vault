# Crocodile (Hack The Box): Walkthrough
<img src="images/Crocodile.png" alt="Crocodile" width="300">
> Machine: Crocodile (retired)
> Target: 10.129.64.57
> Skills: service enumeration, anonymous FTP, directory enumeration, web form brute force, result verification

## 1. Reconnaissance

```bash
nmap -sV -sC 10.129.64.57 --min-rate=1000
```

- `-sV` detects service versions.
- `-sC` runs default NSE scripts, which flag common misconfigurations.
- `--min-rate=1000` speeds up the scan. On an unreliable network, lower it so no ports are missed.

| Port | Service | Version | Notes |
|---|---|---|---|
| 21/tcp | FTP | vsftpd 3.0.3 | Anonymous login allowed |
| 80/tcp | HTTP | Apache 2.4.41 (Ubuntu) | Site titled "Smash - Bootstrap Business Template" |

The `ftp-anon` script reported that anonymous login is allowed and listed two files: `allowed.userlist` and `allowed.userlist.passwd`.

## 2. Anonymous FTP

```bash
ftp 10.129.64.57
# Name: anonymous
ftp> ls
ftp> get allowed.userlist
ftp> get allowed.userlist.passwd
ftp> bye
```

Download files into an empty directory and read them before using them. A public FTP share should never hold a credential list, and a file named `.passwd` is a strong sign that something sensitive has been exposed.

## 3. Directory Enumeration

The website's home page didn't reveal anything useful on its own, so the next step was to search for hidden paths with gobuster:

```bash
gobuster dir -u http://10.129.64.57 --wordlist /usr/share/dirbuster/wordlists/directory-list-2.3-small.txt -x php,html
```

Relevant results:

| Path | Status | Meaning |
|---|---|---|
| `/login.php` | 200 | Login page |
| `/logout.php` | 302 | Redirects to `login.php` |
| `/config.php` | 200 (0 bytes) | Exists but shows no output in the browser |
| `/assets`, `/css`, `/js` | 301 | Static folders |
| `/.php`, `/.html` | 403 | Normal Apache behavior for dotfiles, not useful |

`login.php` was the entry point. Gobuster can't see inside a login form, so the next step was to test it.

## 4. Inspecting the Login Form

Open `http://10.129.64.57/login.php` and inspect the form (F12):

- **Action:** `/login.php`
- **Method:** `POST`
- **Fields:** `Username` and `Password`
- **Button:** `<button name="Submit" value="Login">`. The browser sends this with the form.
- **Failure message:** "Warning! Incorrect information."

## 5. Confirming the Failure Signal

Before running a tool, check what the server returns for a bad login:

```bash
curl -s -X POST -d "Username=test&Password=test&Submit=Login" http://10.129.64.57/login.php | grep -i "incorrect"
```

Without `Submit=Login` in the body, the server returned the login page with no failure text. That made the signal invisible to the tool. Including the button field fixed it.

## 6. Brute Force with Hydra

```bash
hydra -L allowed.userlist -P allowed.userlist.passwd 10.129.64.57 http-post-form \
  "/login.php:Username=^USER^&Password=^PASS^&Submit=Login:F=Incorrect information" \
  -t 4 -f
```

- `-L` / `-P`: username and password lists.
- `-t 4`: keeps the load low.
- `-f`: stops after the first valid pair.

Hydra reported a valid pair for the `admin` account.

## 7. Verifying the Result

```bash
curl -s -X POST -d "Username=admin&Password=<password>&Submit=Login" http://10.129.64.57/login.php | grep -i "incorrect"
```

No output means the failure text is absent, so the login is valid. Confirming in the browser also showed the login working.

**A false positive from earlier runs:** Before the `Submit` field was included, Hydra reported `aron` / `root`. The browser showed "Incorrect information" for that pair, so it was not a real login. Hydra found it because the failure text never appeared in the raw response without the button field.

## 8. Post-Login Access

After logging in, the browser landed on:

```
http://10.129.64.57/dashboard/index.php
```

The dashboard displayed the flag. Flag value omitted.

## Key Takeaways

- **Enumerate every open service.** The anonymous FTP share led directly to the credentials for the web login.
- **Read script output.** The `ftp-anon` result pointed to the next step.
- **Enumerate the web app too.** Gobuster found the login page that the rest of the attack depended on.
- **Match the browser's request.** Include every field the browser sends, including button values.
- **Verify every hit.** A tool result is a candidate until you confirm it.
- **Remediate:** disable anonymous FTP, keep credential files off public shares, and enforce account lockouts and strong passwords on the web login.
