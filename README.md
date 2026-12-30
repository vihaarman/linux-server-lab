# Linux server lab

I added an Ubuntu server to a virtual network in GNS3, a tool for building virtual networks with real operating systems. The server is behind pfSense, which is the router and firewall. At first the server wasn't online. This page shows how I looked for the causes and how I set up the server.

- **Tools:** GNS3 2.2.59, pfSense 2.7.2, Ubuntu Server 24.04
- **When:** October 2026, study project

## The network

Network 3 is new and only for the server. That way the firewall can control the traffic between the server and the rest. Networks 1 and 2 come from an earlier lab. I later reused them in my [small company network lab](https://github.com/vihaarman/small-company-network-lab).

In the drawing, *Netwerk* is Dutch for network. WAN/Internet is GNS3's NAT node, which connects the lab to the real internet.

![The lab in GNS3: pfSense connects three networks to the internet. The Ubuntu server is alone in network 3](images/gns3-topology.png)

An interface is a network port. DHCP is the service that hands out IP addresses automatically.

| Interface | IP address |
|---|---|
| pfSense, internet side (WAN) | 192.168.42.202 (DHCP) |
| pfSense, network 3 side (OPT1) | 192.168.3.1 (fixed) |
| Ubuntu server | 192.168.3.100 (DHCP) |

## Getting the server online

I ran into three problems, one after the other.

### 1. The server had no IP address

- **What I saw:** `ip a` showed that the network card was connected, but had no IPv4 address.
- **What I checked:** the server's network settings. The server asks for an address automatically (`dhcp4: true`), so these settings were fine.
- **Cause:** pfSense's OPT1 interface had no address, and DHCP was off there.
- **Fix:** in the pfSense console (a text menu), I gave OPT1 the address 192.168.3.1/24. I also turned on DHCP, for 192.168.3.100 to 192.168.3.200. The server then got 192.168.3.100.

### 2. The server had an address, but no internet

- **What I saw:** `ping 8.8.8.8`, an address on the internet, got no replies.
- **Cause:** pfSense blocks traffic from a new network until there is a firewall rule for it.
- **Fix:** on pfSense's admin page, I added a rule to OPT1. The rule lets network 3 reach any destination.

The same ping before and after the rule (shortened):

```console
$ ping -c 4 8.8.8.8
4 packets transmitted, 0 received, 100% packet loss, time 3096ms

$ ping -c 4 8.8.8.8
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
```

[Screenshot: ping before and after the rule](images/ping-before-and-after-rule.png)

### 3. The server couldn't look up names

- **What I saw:** `ping 8.8.8.8` worked, but `ping google.com` didn't. So the connection was fine, but the server couldn't turn the name into an address. That is the job of DNS.
- **What I checked:** `resolvectl status` showed that the server asks pfSense (192.168.3.1) for names. That is correct.
- **Cause:** not found. The next ping worked, and I hadn't changed anything in between. pfSense's list of saved changes (Config History) shows no DNS change that day. Maybe pfSense needed a moment after my changes, but I can't prove that.
- **Next time:** I would look up the name in pfSense itself (Diagnostics > DNS Lookup). That shows whether pfSense can find the name.

The commands in order (shortened):

```console
$ ping -c 4 google.com
ping: google.com: Temporary failure in name resolution

$ resolvectl status
Current DNS Server: 192.168.3.1

$ ping -c 4 google.com
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
```

[Screenshot: DNS check](images/dns-check.png)

## Setting up the server

- **Updates:** I installed 298 updates with `apt`, and 202 of them were security updates. There was also a new kernel, the core of Linux. After a restart, `uname -r` showed the new one (6.8.0-146).
- **Boot loader:** the update asked where to install GRUB, the program that starts Ubuntu. I chose the whole disk (`/dev/vda`). The update screen advises against a partition, which is only a part of the disk.
- **File permissions:** Netplan, the tool for Ubuntu's network settings, warned that other users could read its file. I fixed that with `sudo chmod 600 /etc/netplan/01-netcfg.yaml`. Now only root (the administrator) can read and change it.
- **Time zone:** I changed it from UTC to Europe/Amsterdam with `timedatectl`.
- **Logs, memory and disk:** I went through logs in `/var/log` with `less`, `tail` and `grep`. I checked the memory with `free -h` and the disk space with `df -h`.
- **SSH (remote login):** the status says "inactive", but I could log in. Ubuntu 24.04 listens on port 22 with `ssh.socket` and starts SSH when someone connects. I checked the port with `ss -tln | grep :22`.

The SSH status (shortened):

```console
$ systemctl status ssh
     Active: inactive (dead)
TriggeredBy: ● ssh.socket
```

[Screenshot: SSH status](images/ssh-socket.png)

## What I learned

- **Find out who has to answer.** The server asked for an address, but pfSense had to give one.
- **A new network needs more than a cable.** In pfSense it needed an address, DHCP and a firewall rule.
- **"Inactive" isn't always a fault.** Ubuntu 24.04 only starts SSH when someone connects.
- **Write down every step.** For the DNS problem I had to look up afterwards what I had changed.

## Not done or not tested

- **Strict firewall rules:** my rule allows every destination. That includes networks 1 and 2, and pfSense's own admin page. A real network should block those first and then allow the internet.
- **Fixed address:** the server gets its address from DHCP, so the address can change. A real server needs a fixed address, so that others can always find it.
- **SSH from another computer:** I only logged in from the server itself.
- **SSH keys:** not set up. They are a safer way to log in than a password.
- **Installation:** pfSense and Ubuntu were ready-made images. I didn't install them from scratch.
- **pfSense version:** the lab ran 2.7.2, an old version that is no longer supported. A real network needs the latest stable version.

## Documentation

- [GNS3: the NAT node](https://docs.gns3.com/docs/using-gns3/advanced/the-nat-node/)
- [Netgate: an extra network in pfSense, open or isolated](https://docs.netgate.com/pfsense/en/latest/solutions/netgate-4100/opt-lan.html)
- [Netgate: finding DNS problems](https://docs.netgate.com/pfsense/en/latest/troubleshooting/dns.html)
- [Netgate: Config History](https://docs.netgate.com/pfsense/en/latest/backup/restore.html)
- [Netgate: pfSense versions and support](https://docs.netgate.com/pfsense/en/latest/releases/versions.html)
- [Netplan: file permissions](https://netplan.readthedocs.io/en/stable/security/)
- [Ubuntu: SSH starts when someone connects](https://discourse.ubuntu.com/t/sshd-now-uses-socket-based-activation-ubuntu-22-10-and-later/30189)
- [Ubuntu: OpenSSH server and SSH keys](https://ubuntu.com/server/docs/how-to/security/openssh-server/)
- [Microsoft: why SSH keys are safer than passwords](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/create-ssh-keys-detailed)
