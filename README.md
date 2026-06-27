# RHCSA 9 VirtualBox Practice Lab

This Vagrant environment creates four RHEL 9-style machines:

| VM | IP | Hostname | Purpose |
| --- | --- | --- | --- |
| repo | 192.168.55.149 | repo.lab.example.com | Local package repository host |
| servera | 192.168.55.150 | servera.lab.example.com | Exam target server |
| serverb | 192.168.55.151 | serverb.lab.example.com | Exam target server |
| workstation | 192.168.55.152 | workstation.lab.example.com | GUI workstation for terminal access |

`servera` also has the aliases `server1` and `server1.lab.example.com`.
`serverb` also has the aliases `server2` and `server2.lab.example.com`.

## Box Selection

The default box is `generic/rhel9`.

If you use another local or private RHEL 9 box, set it before running Vagrant:

```powershell
$env:RHEL9_BOX = "your/rhel9-box"
vagrant up
```

You can also override a single VM:

```powershell
$env:WORKSTATION_BOX = "your/rhel9-gui-box"
vagrant up workstation
```

## Start The Lab

To start the entire lab in the correct order (`repo` starts first automatically, followed by the servers and workstation):

```powershell
vagrant up
```

> [!IMPORTANT]
> The `repo` VM hosts the local package repository used by `workstation` to install packages (like `gnome-terminal`). If you start VMs individually (e.g. `vagrant up workstation`), you **must** ensure that the `repo` VM is already running (`vagrant up repo`) beforehand, otherwise package installation on `workstation` will fail.

The workstation VM is configured with VirtualBox GUI enabled. From that machine, use a terminal to access:

```bash
ssh vagrant@servera
ssh vagrant@serverb
ssh vagrant@repo
```

## Repo URLs

If the repo VM has RHEL 9 repository content populated under `/var/www/html`, the expected URLs are:

```text
http://repo.lab.example.com/BaseOS
http://repo.lab.example.com/AppStream
```

The lab creates those directories and starts `httpd` on the repo machine, but it does not create repository files on `servera` or `serverb`.

## What Is Intentionally Not Automated

The target servers are left for RHCSA practice. The provisioning does not:

- enable root SSH login
- set or reset the root password
- enable SSH password authentication
- create DNF repo files on `servera` or `serverb`
- format disks
- create filesystems
- add `/etc/fstab` entries
- configure LVM, Stratis, or swap
- open application firewall services on `servera` or `serverb`
- configure SELinux modes or booleans
- create exam users, groups, permissions, ACLs, cron jobs, or systemd units

Extra disks are attached to `servera` and `serverb`, but they are intentionally left raw.

## Useful Commands

```powershell
vagrant status
vagrant ssh workstation
vagrant ssh servera
vagrant ssh serverb
vagrant ssh repo
vagrant halt
vagrant destroy -f
```

`vagrant destroy -f` removes the VMs. It does not automatically remove the `.vdi` data disk files created in this directory.
