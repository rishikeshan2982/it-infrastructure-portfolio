# Project 1: Linux Server Administration

## Goal
Set up and secure a small web server on Oracle Linux (Oracle Cloud), and document how to run and troubleshoot it.

## Environment
- node2 (945 MiB RAM): web server
- node1 (498 MiB RAM): backup destination for Project 3

## Status
- [x] Extra swap on both nodes
- [x] Admin user with SSH key login
- [ ] Firewall rules
- [ ] Nginx website
- [ ] Troubleshooting examples

## Setup notes

### Added swap on low-memory VMs
- **Problem:** both nodes have under 1 GB RAM and about 500 MB swap; risk of dnf running out of memory.
- **Fix:** added a 2 GB swap file (/swapfile2) and made it permanent in /etc/fstab.
- **Check:** `swapon --show` and `free -h` show about 2.5 GB swap.
- **Warnings:** `findmnt --verify` gave warnings on node1 about swap files and the repeated `none` target. These are expected for swap files; there were no errors.

### SSH access by name
- Connected to node1 and node2 from my laptop using names instead of IP addresses.
- Set up SSH in both directions between node1 and node2, also by name.
- **Check:** `ssh node2` from node1, and `ssh node1` from node2.

On both nodes, root login is disabled in sshd_config (my change). Password login is disabled in sshd_config.d/50-cloud-init.conf. Only SSH keys work.
