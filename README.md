Raspberry Pi Honeypot Lab (Cowrie SSH Honeypot)
================================================

A home cybersecurity lab that runs a Cowrie SSH honeypot on a Raspberry Pi 4, isolated on its own subnet behind a GL.iNet travel router. The honeypot pretends to be a real Linux database server, lets "attackers" log in, records every password and command they use, and serves planted bait files.

Author: Favour Eboh, Cybersecurity Post-Graduate student, Loyalist College


What this project shows
-----------------------

* Network segmentation: lab devices live on a separate subnet (192.168.8.0/24) away from personal devices
* Host hardening: scanned the Pi with Nmap and shut down an unneeded service (rpcbind, port 111)
* Deception technology: deployed and customised a Cowrie SSH and Telnet honeypot
* Anti-fingerprinting: replaced Cowrie's well known defaults (hostname "svr04", user "phil") so attackers can't spot the honeypot easily
* Bait files: planted fake credentials and confirmed the attacker's access was logged
* Log analysis: traced the full attack timeline (source IP, client, login, every command) in the Cowrie logs
* Secure remote access: used Tailscale (private VPN mesh) so trusted testers could attack the honeypot from other networks and countries without exposing anything to the public internet
* Red team feedback loop: a real outside tester found four ways to spot the honeypot; I fixed two and documented the other two as known Cowrie limitations


Lab architecture
----------------

```
Internet
   |
Home Wi-Fi router (personal network)
   |   (GL.iNet in Repeater mode)
GL.iNet GL-SFT1200 "Opal" travel router  ->  lab subnet 192.168.8.0/24
   |-- Raspberry Pi 4 (Ethernet, LAN port)   192.168.8.x
   |      |-- Real SSH (admin access)        port 22
   |      |-- Cowrie honeypot (fake SSH)     port 2222
   |-- Attacker laptop (lab Wi-Fi)           192.168.8.x
```


Hardware and software
---------------------

* Raspberry Pi 4 Model B, 4 GB (CanaKit with case, fan, heatsinks, official 5V 3A USB-C power supply)
* 32 GB microSD card
* GL.iNet GL-SFT1200 (Opal) travel router
* Ethernet cable, monitor with micro HDMI to HDMI cable, keyboard
* Raspberry Pi OS 64-bit (Debian based)
* Cowrie 3.x, Python 3 virtual environment
* Nmap, Wireshark
* Windows PowerShell (built-in OpenSSH client) on the attacker laptop


Step 1: Flash the Raspberry Pi OS
---------------------------------

1. Install Raspberry Pi Imager on a PC (raspberrypi.com/software).
2. Choose: Device "Raspberry Pi 4", OS "Raspberry Pi OS (64-bit)", Storage = the microSD card. Double check you picked the SD card, because it gets wiped.
3. In customisation settings:
   * Hostname: your own (example: FavourPi). Letters, numbers and hyphens only.
   * Username: your own, NOT "pi". Use a strong password and save it in a password manager.
   * Time zone: America/Toronto, keyboard: us
   * Wi-Fi: your home network (not a campus network that needs a login page)
   * Enable SSH (password authentication is fine while it stays on your home lab network)
   * Leave Raspberry Pi Connect off
4. Write the image, put the card in the Pi.

Safe power-up order: SD card in, HDMI and keyboard in, power plugged in LAST.

Safe shutdown:

```
sudo shutdown now
```

Wait until the green light stops blinking, then unplug. (The red light and the fan stay on until unplugged. That is normal.)


Step 2: Update the Pi
---------------------

```
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```

Find the Pi's IP address:

```
hostname -I
```

Connect from a laptop on the same network (PowerShell, no admin needed):

```
ssh yourusername@PI_IP
```


Step 3: Set up the isolated lab network (GL.iNet)
-------------------------------------------------

1. Power on the GL.iNet. Connect the laptop to its Wi-Fi using the details on the sticker.
2. Open 192.168.8.1 in a browser.
3. Set country to Canada and time zone to America/Toronto. Create a strong admin password (different from the Wi-Fi password).
4. Set the router's own Wi-Fi name and password.
5. Network mode: Repeater. Scan, pick your home Wi-Fi, enter its password, connect.
6. Accept the time zone sync. Skip the VPN prompt for now.
7. Update the firmware. Do NOT unplug during the update. Light meanings on the Opal: solid blue = booting, slow flashing blue = searching, fast flashing blue = upgrading, solid white = working.
   Note: in this build the firmware update reset the router to factory settings, so all settings had to be entered again. Tick "Keep settings" if your firmware offers it.
8. Turn off remote cloud management (GoodCloud) if it is on.
9. Plug the Pi into a LAN port (not WAN) with an Ethernet cable.
10. On the Pi, turn off Wi-Fi (Wi-Fi icon, top right, "Turn Off Wireless LAN") so it only uses the lab router.
11. Check: `hostname -I` should now show only a 192.168.8.x address, and `ping google.com` should get replies (stop with Ctrl+C). "DUP!" replies are normal with a repeater setup.


Step 4: Scan and harden the Pi
------------------------------

```
sudo apt install nmap -y
nmap localhost
sudo nmap -sV localhost
```

Result in this build: port 22 (SSH, OpenSSH 10.0p2) and port 111 (rpcbind). rpcbind was not needed, so it was masked:

```
sudo systemctl mask --now rpcbind.service rpcbind.socket
nmap localhost
```

After hardening, only port 22 was open.

Only scan devices you own or have permission to scan.


Step 5: Install Cowrie
----------------------

Install the dependencies:

```
sudo apt install -y git python3-venv python3-dev libssl-dev libffi-dev build-essential authbind
```

Download Cowrie and build its Python environment:

```
cd ~
git clone https://github.com/cowrie/cowrie
cd cowrie
python3 -m venv cowrie-env
source cowrie-env/bin/activate
pip install --upgrade pip
pip install -e .
```

(Note the single dot at the end of the last command.)

Start it and check it:

```
cowrie start
cowrie status
```

Cowrie listens on port 2222 by default, so the real SSH on port 22 is untouched.

Every time you open a new terminal, get back into Cowrie with:

```
cd ~/cowrie
source cowrie-env/bin/activate
```


Step 6: Attack it (test)
------------------------

From the attacker laptop, connected to the GL.iNet Wi-Fi:

```
ssh -p 2222 root@PI_IP
```

Type `yes` to the fingerprint question, then any password (example: password123). Type the password quickly, because Cowrie closes unauthenticated sessions after 120 seconds and idle sessions after about 5 minutes.

Act like an attacker:

```
whoami
ls
cat /etc/passwd
```

Check the log on the Pi:

```
tail -n 20 var/log/cowrie/cowrie.log
```

The log shows the attacker's IP, their SSH client (here: SSH-2.0-OpenSSH_for_Windows_9.5), the client fingerprint, "login attempt [root/...] succeeded", and every command (CMD: ...).


Step 7: Remove Cowrie's default fingerprints
--------------------------------------------

Cowrie is open source, so its defaults are public. A default hostname of "svr04" and a user called "phil" tell experienced attackers they are in a honeypot.

1. Create the operator config file:

```
nano etc/cowrie.cfg
```

```
[honeypot]
hostname = blv-fin-sql02
contents_path = /home/youruser/cowrie/honeyfs
```

The hostname follows a realistic company naming pattern: location (blv = Belleville), department (fin = finance), role (sql), server number. Finance and healthcare are among the most targeted sectors.

2. Replace the fake user list. In Cowrie 3.x there is no editable honeyfs folder by default, so create one:

```
mkdir -p honeyfs/etc
nano honeyfs/etc/passwd
```

```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/bin/sh
www-data:x:33:33:www-data:/var/www:/bin/sh
sshd:x:101:65534::/var/run/sshd:/usr/sbin/nologin
jsmith:x:1000:1000:John Smith,,,:/home/jsmith:/bin/bash
```

Save in nano: Ctrl+O, Enter, Ctrl+X.

3. Restart and verify:

```
cowrie restart
```

Attacking again now shows the prompt `root@blv-fin-sql02` and the user `jsmith` instead of `phil`.


Step 8: Plant a bait file
-------------------------

A fake file needs two parts: its contents (in honeyfs) and its listing (in the pickle file, Cowrie's saved list of fake files and folders).

1. Write the contents (fake details only, never real ones):

```
mkdir -p honeyfs/root
nano honeyfs/root/db_credentials.txt
```

```
# blv-fin-sql02 service accounts
db_admin : Fin@nce2026!
backup_svc : Bkp#Blv0219
reporting_ro : Rpt2026$view
```

2. Make your own copy of the file system listing (so a Cowrie update can't overwrite it) and add the file:

```
source cowrie-env/bin/activate
find ~/cowrie -name "*.pickle"
cp src/cowrie/data/fs.pickle custom.pickle
fsctl custom.pickle
```

Inside fsctl:

```
touch /root/db_credentials.txt 120
exit
```

3. Point Cowrie at the custom listing. Add to the bottom of etc/cowrie.cfg:

```
[shell]
filesystem = /home/youruser/cowrie/custom.pickle
```

4. Restart:

```
cowrie restart
```


Step 9: Verify detection
------------------------

Attacker side:

```
ls
cat db_credentials.txt
```

The attacker sees the planted credentials.

Defender side (on the Pi):

```
grep "CMD" var/log/cowrie/cowrie.log | tail -n 10
```

The log records `CMD: ls` and `CMD: cat db_credentials.txt` with the attacker's IP and an exact timestamp. Cowrie also saves a full session recording (TTY log) under var/lib/cowrie/tty/.



Step 10: Add more bait and hide a file
--------------------------------------

Three more realistic bait files (all fake):

* /var/backups/fin_db_backup.sql : a fake MySQL dump with made-up client rows
* /root/app_config.env : a fake config with a decoy database password, Stripe key and AWS key
* /home/jsmith/.ssh/id_rsa : a fake private key (random looking text, no giveaway words)

Pattern for each: write the contents under honeyfs, then list the file in the pickle:

```
nano ~/cowrie/honeyfs/root/app_config.env
fsctl custom.pickle
```

```
touch /root/app_config.env 260
exit
```

To hide a file from a plain `ls`, put it in a dotfolder (here /root/.cache). Move the contents under honeyfs/root/.cache/ and list the new path in the pickle. Attackers who run `ls -la` still find it. Restart with `cowrie restart` after every change.


Step 11: Safe remote testing with Tailscale
-------------------------------------------

Goal: let trusted people attack the honeypot from anywhere without opening any port to the internet.

1. Install Tailscale on the Pi and sign in:

```
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

2. In the Tailscale admin console, share the Pi with the tester by email invite (Machines, Share). The tester installs Tailscale and accepts. In the sharing page, "Revoke access" means the invite was accepted, and "Revoke invite" means it is still pending.
3. The tester connects to the fake server:

```
ssh -p 2222 root@PI_TAILSCALE_IP
```

4. Monitor live from a phone or tablet (Termius over Tailscale to the real SSH on port 22):

```
tail -f ~/cowrie/var/log/cowrie/cowrie.log
grep CMD ~/cowrie/var/log/cowrie/cowrie.log
```

Each tester shows up in the log as their own Tailscale address. Note that Cowrie also logs the setup script that Termius sends when it connects, so test from a plain terminal for clean logs.


Step 12: Red team test and feedback
-----------------------------------

An outside tester attacked the honeypot over Tailscale. The log recorded three sessions:

* Recon: whoami, id, uname -a, hostname, cat /etc/passwd, ls -la on /root and /home, history
* Looting: opened the bait credentials file and the planted note
* Honeypot checks: looked in /home/phil and its bash history, tried a wget to the cloud metadata address 169.254.169.254, and a curl to example.com
* Privilege escalation: su to jsmith with a guessed password, then sudo -l

His review of how he could tell it was fake:

| Tell | Fix |
|------|-----|
| passwd lists /home/jsmith but only Cowrie's default /home/phil existed | Added /home/jsmith, removed phil. Fixed. |
| uname reports an x86 Debian kernel but the hardware is an ARM Raspberry Pi | Fixed. Set hardware_platform, kernel_version and kernel_build_string in cowrie.cfg to match a Raspberry Pi 4. |
| su to another user never asked for a password | Known Cowrie limitation. Its su command is built in and has no setting to change it. |
| wget failed on DNS while curl reached the internet | Known Cowrie limitation. The two commands use separate code and there is no setting to align them. |

The uname fix, in cowrie.cfg under [shell]:

```
arch = linux-arm64-lsb
hardware_platform = aarch64
kernel_version = 6.12.47+rpt-rpi-v8
kernel_build_string = #1 SMP PREEMPT Debian 1:6.12.47-1+rpt1 (2025-09-16)
```

I also replaced a bait SSH key that contained the words "fake key for honeypot only" with random looking text.


Step 13: Lock down the real SSH (key-only login)
------------------------------------------------

Sharing the Pi over Tailscale means testers can reach the real SSH on port 22 as well as the honeypot on port 2222. A password alone should not protect that, so I switched it to key-only login.

1. On the laptop, create a key pair (a passphrase is recommended):

```
ssh-keygen -t ed25519
```

2. Copy the public key to the Pi (PowerShell):

```
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh youruser@PI_IP "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

3. Test that the key works, refusing passwords:

```
ssh -o PasswordAuthentication=no youruser@PI_IP
```

4. Keep one logged in session open as a safety net, then turn passwords off:

```
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/00-keyonly.conf
sudo sshd -t
sudo sshd -T | grep -i -e passwordauthentication -e kbdinteractive
sudo systemctl reload ssh
```

5. Prove passwords are refused (expected: Permission denied (publickey)):

```
ssh -o PubkeyAuthentication=no youruser@PI_IP
```

The honeypot on port 2222 is unaffected and still accepts any password. A phone or tablet SSH client needs its own key added to authorized_keys.


Results
-------

* Honeypot accepted logins and presented a convincing fake server (blv-fin-sql02)
* Every login, command and file access was logged with source IP, SSH client version and timestamp
* Default Cowrie fingerprints removed and a real tester's feedback used to fix more
* Four bait files planted, one hidden in a dotfolder, with access confirmed in the logs
* Remote testing worked over Tailscale across countries with no public exposure
* Real SSH locked down to key-only login after sharing the Pi, with a refused password attempt as proof
* Lab traffic isolated from the personal network


Screenshots
-----------

IP addresses and timestamps are blurred.

Attacker session in the Cowrie log: recon, looting, metadata probe, su attempt

![Attacker session](screenshots/attacker-session.png)

Bait files: `ls -la` and `cat app_config.env` on the fake server

![Bait files](screenshots/bait-files.png)

Cowrie config: hostname, honeyfs and custom pickle settings

![Cowrie config](screenshots/cowrie-config.png)


Lessons learned
---------------

* Newer Cowrie versions bundle their fake files in code; customising them means creating a honeyfs folder and a custom pickle, then pointing cowrie.cfg at both.
* Defaults are a fingerprint. If a tool is open source, attackers know its defaults.
* The contents and the file listing are separate: a bait file needs both, or it either does not show up or shows up empty.
* A realistic honeypot has to be consistent everywhere: passwd entries need matching home folders, uname needs to match the claimed hardware, and tools like wget and curl need to agree on the network.
* Sharing a Tailscale machine gives the tester network access to every port on it, including the real SSH on port 22. Switch real SSH to key-only login before inviting anyone, or restrict access with a Tailscale ACL.
* Different log viewers add noise: a client like Termius injects its own setup script into the honeypot log.
* Firmware updates can wipe router settings; document configuration before updating.
* Keep the real admin SSH (port 22) and the fake one (port 2222) clearly separate.


Next steps
----------

* Work around the remaining Cowrie limitations (su without a password, wget versus curl) or test another honeypot
* Add a key for the phone or tablet so live log monitoring works with key-only login
* Add Suricata IDS to alert on the same attacks Cowrie records
* Add Pi-hole for DNS filtering across the lab network
* Ship Cowrie's JSON logs to a dashboard (Grafana) for attack statistics
* Plant Canarytokens (canarytokens.org) as bait so any real use of the fake keys sends an alert


Safety and ethics
-----------------

* The honeypot runs only on an isolated home lab network, never on campus or work networks without permission.
* Testers were invited personally and connected over a private Tailscale network; nothing was exposed to the public internet.
* All bait data is fake. No real credentials or personal data are used.
* Only scan and attack devices you own or have permission to test.


Resume bullet
-------------

Built and operated a Cowrie SSH honeypot on a Raspberry Pi 4 behind a segmented lab network; hardened the host with Nmap, removed default honeypot fingerprints, planted bait files, and used Tailscale to run a remote red team test. Analysed the logs to reconstruct the attacker's recon, credential looting and privilege escalation attempts, then fixed the weaknesses the tester found and locked the host's real SSH to key-only login.
