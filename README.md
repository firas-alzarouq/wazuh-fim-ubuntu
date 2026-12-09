# Wazuh FIM for Ubuntu (agent.conf)

Uses `/home/*/` wildcards instead of a fixed username, so it covers every user (Wazuh does not expand `$USER`).

## Upload to Wazuh

**Dashboard (easiest):**
1. Management > Endpoint Groups > pick your group (e.g. `default`)
2. Edit group configuration (or Files > `agent.conf`)
3. Paste the XML below, Save
4. Agents in the group pick it up automatically, no restart needed

**Command line (manager):**
```bash
sudo cp agent.conf /var/ossec/etc/shared/default/agent.conf
sudo chown wazuh:wazuh /var/ossec/etc/shared/default/agent.conf
sudo /var/ossec/bin/verify-agent-conf -f /var/ossec/etc/shared/default/agent.conf
```

**Who-data on the agent (needs auditd):**
```bash
sudo apt install auditd audispd-plugins
```

## agent.conf

```xml
<agent_config>

  <syscheck>
    <disabled>no</disabled>
    <frequency>43200</frequency>
    <scan_on_start>yes</scan_on_start>
    <alert_new_files>yes</alert_new_files>

    <!-- 1. Auth and accounts -->
    <directories check_all="yes" whodata="yes">/etc/passwd,/etc/shadow,/etc/group,/etc/gshadow</directories>
    <directories check_all="yes" whodata="yes">/etc/sudoers,/etc/sudoers.d</directories>
    <directories check_all="yes" whodata="yes">/etc/pam.d,/etc/security</directories>
    <directories check_all="yes" whodata="yes">/etc/ssh</directories>
    <directories check_all="yes">/etc/login.defs,/etc/nsswitch.conf</directories>

    <!-- 2. User dotfiles and credentials (wildcard = any user) -->
    <directories check_all="yes" whodata="yes">/home/*/.ssh,/root/.ssh</directories>
    <directories check_all="yes" realtime="yes">/home/*/.bashrc,/home/*/.bash_profile,/home/*/.profile,/home/*/.bash_logout,/home/*/.zshrc</directories>
    <directories check_all="yes" realtime="yes">/root/.bashrc,/root/.profile</directories>
    <directories check_all="yes" realtime="yes">/home/*/.config/autostart,/home/*/.config/systemd/user</directories>
    <directories check_all="yes" realtime="yes">/home/*/.local/bin</directories>
    <directories check_all="yes" realtime="yes">/home/*/.aws,/home/*/.kube,/home/*/.docker/config.json</directories>
    <directories check_perm="yes" check_owner="yes" check_group="yes" check_mtime="yes" realtime="yes">/home/*/.gnupg</directories>

    <!-- 3. Persistence -->
    <directories check_all="yes" whodata="yes">/etc/crontab,/etc/cron.d,/etc/cron.hourly,/etc/cron.daily,/etc/cron.weekly,/etc/cron.monthly</directories>
    <directories check_all="yes" whodata="yes">/var/spool/cron/crontabs</directories>
    <directories check_all="yes" whodata="yes">/etc/systemd/system,/lib/systemd/system,/usr/lib/systemd/system</directories>
    <directories check_all="yes" realtime="yes">/etc/profile,/etc/profile.d,/etc/bash.bashrc,/etc/environment</directories>
    <directories check_all="yes" realtime="yes">/etc/update-motd.d</directories>
    <directories check_all="yes">/etc/apt/apt.conf.d,/etc/apt/sources.list,/etc/apt/sources.list.d,/etc/apt/trusted.gpg.d</directories>

    <!-- 4. Binaries, libraries, boot (scheduled scan) -->
    <directories check_all="yes">/usr/bin,/usr/sbin,/usr/local/bin,/usr/local/sbin</directories>
    <directories check_all="yes">/usr/lib</directories>
    <directories check_all="yes" whodata="yes">/etc/ld.so.preload,/etc/ld.so.conf,/etc/ld.so.conf.d</directories>
    <directories check_all="yes">/boot,/etc/default/grub</directories>

    <!-- 5. Network and name resolution -->
    <directories check_all="yes" realtime="yes">/etc/hosts,/etc/resolv.conf,/etc/hostname</directories>
    <directories check_all="yes" realtime="yes">/etc/netplan,/etc/network</directories>
    <directories check_all="yes" realtime="yes">/etc/iptables,/etc/ufw,/etc/nftables.conf</directories>

    <!-- 6. Logs: permissions/ownership only -->
    <directories check_all="yes" realtime="yes">/etc/rsyslog.conf,/etc/rsyslog.d,/etc/audit,/etc/logrotate.d</directories>

    <!-- 7. Web / app / service configs -->
    <directories check_all="yes" realtime="yes">/var/www,/etc/nginx,/etc/apache2</directories>
    <directories check_all="yes" realtime="yes">/etc/mysql,/etc/postgresql,/etc/docker,/etc/fail2ban</directories>

    <!-- 8. Malware drop zones -->
    <directories check_all="yes" realtime="yes" restrict="\.(sh|py|pl|php|so|elf|bin|jar|rb)$">/tmp</directories>
    <directories check_all="yes" realtime="yes">/var/tmp,/dev/shm</directories>

    <!-- Exclusions -->
    <ignore>/var/log/journal</ignore>
    <ignore>/var/cache</ignore>
    <ignore>/var/lib/apt</ignore>
    <ignore>/var/lib/dpkg</ignore>
    <ignore>/proc</ignore>
    <ignore>/sys</ignore>
    <ignore>/run</ignore>
    <ignore type="sregex">^/home/[^/]+/\.cache</ignore>
    <!-- /tmp noise -->
    <ignore type="sregex">^/tmp/systemd-private-</ignore>
    <ignore type="sregex">^/tmp/snap-private-tmp</ignore>
    <ignore type="sregex">^/tmp/\.(X11|ICE|font|XIM|Test)-unix</ignore>
    <ignore type="sregex">^/tmp/(ssh-|pulse-|tracker-|runtime-|hsperfdata_)</ignore>
    <ignore type="sregex">^/tmp/.*\.(tmp|lock|pid|sock|swp)$</ignore>

    <skip_nfs>yes</skip_nfs>
    <skip_dev>yes</skip_dev>
    <skip_proc>yes</skip_proc>
    <skip_sys>yes</skip_sys>
    <max_eps>100</max_eps>
  </syscheck>

</agent_config>
```
