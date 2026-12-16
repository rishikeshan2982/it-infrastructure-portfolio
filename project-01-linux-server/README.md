# project-01-linux-server

## Added swap on low-memory VMs
- **Problem:** nodes have under 1 GB RAM and about 500 MB swap; risk of dnf running out of memory.
- **Fix:** added a 2 GB swap file (/swapfile2) and made it permanent in /etc/fstab.
- **Check:** swapon --show and free -h show about 2.5 GB swap.