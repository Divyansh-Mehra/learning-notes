# learning-notes
daily log of what i'm learning while building towards a cloud infrastructure role
## Format 
- **Date**: one or two sentences on what learned

- ## Log
- **2026-09-09**: started the plan, setting up github and cursor
- **2026-09-10**: learned about pwd,cd,ls,touch,file,cat,less,history,cp(copy),help,man
- **2026-09-11**: set up linkedin and x will start uploading progress there too , also learned about mv(move) and mkdir(make directory)
- **2026-09-12**: learned about rm(remove),find,whatis,alias,exit
- **2026-09-13**: learned about stdout (standard out) didnt do much today.
- **2026-09-14**: learned about stdin, stdrr, pipe and tee, env(enviorment)
- **2026-09-15**: learned about cut and paste commands
- **2026-09-16**: learned about the head command and did 3 levels of bandit over the wire wargames to test my linux skills till now
- **2026-09-17**: did 2 levels of overthewire on the 5th level now
- **2026-09-18**: only did 1 level of overthewire
- **2026-09-19**: learned about sort, join and split command and revisited previous overthewire levels and revised previous commands.
- **2026-09-22**: learned about the tr(translate) command
- **2026-09-23**: learned about the uniq(unique), wc, nl and grep commands
- **2026-09-24**: did one level of over the wire
- **2026-09-25**: learned about regex(regular expression) and text editors
- **2026-09-26**: built a project for a --------hackathon----------
- **2026-09-27**: revised previous commands on linux
- **2026-09-28**: did 1 level of overthewire
- **2026-09-29**: revised and did another level of overthewire
- **2026-10-1** : revised and researched projects on hackathons
- **2026-10-3** : did one level of overthwire
- **2026-10-6** : learned a bit about vim
- **2026-10-7** : learned more on vim and did one overthewire level
- **2026-10-8** : did one level of overthewire
- **2026-10-9** : learned about vim search patterns
- **2026-10-10**: did one level of overthewire
- **2026-10-11**: revised previous commands
- **2026-10-12**: did one level of overthewire
- **2026-10-21**: basically revised everything ive done till now
- **2026-10-22** - **2026-11-3**: till now learned tail and vim (opening files, search with / ? n N), and reached level 12 on overthewire using find, grep, sort | uniq -u, strings, base64 -d and tr (ROT13)
- **2026-11-4**: started on a project
- **2026-11-6**: created my linux-networking-lab repo, set up Git and GitHub CLI, troubleshot VirtualBox Secure Boot issues, switched to KVM, and started downloading Ubuntu Server ISO.
- **2026-11-07**: built an ubuntu server VM with KVM and virt-manager, connected to it from my laptop using ssh. learned adduser, usermod -aG, id, su, and the difference between a sudo user and a normal user (least privilege)
- **2026-11-10**: generated an ed25519 SSH key pair, installed the public key on my VM, and disabled password login so the server is key-only. learned that sshd reads config files in alphabetical order (first value wins), and to run pwd before git add
- **2026-11-11**: configured a UFW firewall on my Ubuntu VM: default deny incoming, allowed only SSH (22) and HTTP (80), and learned why rule order matters (enable it before allowing SSH and you lock yourself out).
- **2026-11-12**: installed Nginx on my Ubuntu VM and served my own static site from /var/www/labsite. learned how sites-available and sites-enabled work (symlinks switch sites on and off), to run nginx -t before reloading, and that reload applies config without dropping connections.
- **2026-11-14**: wrote my first Bash monitoring script: it reports CPU, memory and disk usage and prints a warning when disk goes above a threshold. learned df, free, top, awk, how variables and if-statements work in Bash, and why a script needs chmod +x.
- **2026-11-16**: added email alerts to my monitoring script: it now sends a mail through Gmail's SMTP server using msmtp when disk usage crosses a threshold. learned how SMTP works, why you use app passwords for scripts, chmod 600 for secrets, and keeping credentials out of the repo.
- **2026-11-17**: ran my monitoring script as a systemd service and scheduled it with cron every 5 minutes. learned that systemd runs and supervises the program while cron only decides when, how oneshot services work, and how to read logs with journalctl
- **2026-11-19**: mapped how a browser request reaches Nginx: DNS (name to IP), TCP (3-way handshake), TLS (encryption), HTTP (the page). watched each layer live with curl -v, dig and tcpdump, then drew it as a Mermaid diagram in my repo. learned why hitting an IP skips DNS and why my plain-HTTP server has no TLS step yet.
- **2026-11-22** : finished my linux-networking-lab: documented 30+ commands with when-to-use context and wrote the README. 8 of 8 deliverables done: Ubuntu VM on KVM, Nginx static site, key-only SSH, UFW firewall, monitoring script with email alerts, systemd service with cron, command docs, and a network diagram.
- 2026-11-23: added HTTPS to my Nginx server with a self-signed certificate: generated a key and cert with openssl, opened port 443 in UFW, and verified the TLS handshake with curl -v. the TLS layer in my network diagram is now real.
2026-11-25: finished and polished my linux-networking-lab: 8 of 8 deliverables done. an Ubuntu VM on KVM running Nginx with HTTPS, key-only SSH, a UFW firewall, a monitoring script with email alerts run by systemd and cron, 30+ documented commands, and a network diagram of DNS, TCP, TLS and HTTP

I'll be taking a short break from posting and project work to focus on my end-semester examinations. I'll be back with new updates once they're done.