**WARNING: This is WIP**

## General information

* Server shortname: `k`
* Server internal hostname: `toshiba`
* Public Address: http://f.archlinuxvn.org/
* Services: Mirror, web services (archlinuxvn.org, theslinux.com, viettug.org, some legacy archives and personal sites)
* Web server: nginx, static files

## Firewall specification

### Outgoing connections

- [ ] Connecting to ArchLinux to check mirror's ranking (score), provide http://f.archlinuxvn.org/config/status.json
- [ ] Connecting to ArchLinux/BlackArch/ArchArm/SlitTaz tier-2 mirrors (via `rsync`)
- [ ] ntpd servers
- [ ] Dnscrypt-proxy servers (a lot)
- [ ] Telegram API connections (for bots)
- [ ] Connecting to normal ArchLinux mirrors (self-update with `pacman`)
- [ ] Cloudflare API server (dynamic dns)
- [ ] Inter/Local connections
- [ ] Something missing, FIXME

### Incoming connections

- [ ] inter/local connections (e.g, dns)
- [ ] http connection (from the world)
- [ ] ssh connections (from the world/any from bastion)

### Sudo settings

- [ ] All sudo commands have `NOPASSWD` tag
- [ ] Backup script need root file system access, currently via `pi` user
- [ ] Admin can switch to mirror's users via `sudo su - <user>`
- [ ] We also provide some system specific task to Admin thanks to sudo

### Management software

- [ ] ufw, easy to maintain and avoid conflicts with Docker (potential)
- [ ] iptables: FIXME

## Other information

- [ ] Timezone, fixed in `UTC`. Application can choose its timezone to display (e.g., `UTC+7`)
- [ ] Ansible script: We will develop some simple Ansible scripts for server tuning
- [ ] Something that I missing. FIXME
- [ ] All cronjob settings are given in `/etc/cron.d/mine`. Some quick cronjob setting should be migrated to that file in long term.