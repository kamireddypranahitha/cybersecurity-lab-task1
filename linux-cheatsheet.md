# Linux Cheat Sheet

Quick reference for core Linux commands used in cybersecurity lab work.

---

## File System Navigation

```bash
pwd                     # print working directory
ls                       # list files
ls -la                   # list all files, including hidden, long format
cd /path/to/dir          # change directory
cd ..                    # go up one level
cd ~                     # go to home directory
find / -name "filename"  # search for a file
```

## File & Directory Permissions

```bash
ls -l file.txt              # view permissions (e.g. -rwxr-xr-x)
chmod 755 file.sh            # rwx for owner, r-x for group/others
chmod +x script.sh           # make executable
chown user:group file.txt    # change ownership
chown -R user:group dir/     # recursive ownership change
```

**Permission digits:** `4 = read, 2 = write, 1 = execute` — sum per owner/group/other.
Example: `755` = owner rwx (7), group r-x (5), others r-x (5).

## Package Management

```bash
apt update                  # refresh package index
apt upgrade                 # upgrade installed packages
apt install <package>       # install a package
apt remove <package>        # remove a package
dpkg -l                     # list installed packages
dpkg -i package.deb         # install a local .deb file
```

## Networking Commands

```bash
ifconfig                   # show network interfaces (or `ip a` on newer systems)
ping <host>                 # test reachability
netstat -tulnp               # show listening ports and processes
traceroute <host>            # trace the network path to a host
```

## Quick Reference: Common Combos

```bash
# Check your own IP on the lab network
ip a

# Confirm the target is reachable
ping -c 4 <target-IP>

# See what ports are open locally
netstat -tulnp

# Make a script executable and run it
chmod +x myscript.sh && ./myscript.sh

# Update and install a tool in one line
apt update && apt install netcat -y
```
