# Network Interfaces and Configuration Enumeration

Mapping a host's network position is a privilege-escalation and pivoting step as much as a recon one: a second interface is a route into another subnet, internal-only services are lateral-movement targets, and interface/DNS config files often leak credentials. This note is the command reference; the escalation angle is below.

## Network Interfaces and Configuration

- View Active Network Interfaces:  

```bash
ifconfig
```

- View All Network Interfaces (Including Inactive):

```bash
ifconfig -a
```

- View Interface Details (Using ip Command):

```bash
ip a
```

```bash
ip addr
```

### Configuration Files

- Debian-based systems:

```bash
cat /etc/network/interfaces
```

- Red Hat-based systems:

```bash
cat /etc/sysconfig/network-scripts/ifcfg-enp0s3
```

- General network settings:

```bash
cat /etc/sysconfig/network
```

- DNS Information:

```bash
cat /etc/resolv.conf
```

- Routing Table:

```bash
route
```

```bash
route -n
```

```bash
/sbin/route -ne
```

### Trace Routes to a Destination

- Using traceroute:

```bash
traceroute 192.168.1.7
```

- Using tracepath (if traceroute is unavailable):

```bash
tracepath 192.168.1.7
```

### ARP Table (Address Resolution Protocol)

```bash
arp -a
```

```bash
arp -e
```

```bash
ip neigh
```

- Network Manager Tool:

```bash
nmtui
```


## Active Connections and Communication

- List Open Sockets:

```bash
lsof -i
```

```bash
lsof -n -i
```

- Shows all open sockets and network connections on port 80:

```bash
lsof -i :80
```

```bash
lsof -n -i :80
```

- Check Port and Protocol Information:

```bash
grep 80 /etc/services
```

- List All Network Connections (Using netstat):

```bash
netstat -antup
```

```bash
netstat -antpx
```

```bash
netstat -tulpn
```

```bash
netstat -ano
```

```bash
netstat -nltup
```

- Check Listening Ports:

```bash
netstat -an | grep -i listen
```

```bash
netstat -nltup | grep -i listen
```

- Using ss (Modern Alternative to netstat):

```bash
ss -nltup
```

## System and User Activity

- List Services and Startup Programs:

```bash
chkconfig --list
```

```bash
chkconfig --list | grep 3:on
```

## Why this matters for privilege escalation

- **A second interface** (`ip a` showing more than `lo` + one NIC) is a pivot into a network segment your attacker box cannot reach directly — tunnel through it (Tunneling and Port Forwarding, SSH Tunneling).
- **Internal-only listeners** (`ss -nltup` on `127.0.0.1`) are services not exposed externally — often databases or admin panels running as root, and a local privilege-escalation surface ([Linux Applications and Services Enumeration](Linux-Applications-and-Services-Enumeration.md)).
- **Config files leak secrets** — `/etc/network/interfaces`, NetworkManager connection files, and `wpa_supplicant.conf` can hold PSKs, proxy creds, and VPN passwords ([Configuration Files](Password-Mining/Configuration-Files.md)).

Prefer the modern `ip`/`ss` tools; the legacy `ifconfig`/`netstat`/`route` may be absent on minimal hosts:

```bash
ip -brief addr        # concise interface list
ss -tulpn             # listening sockets with owning process (needs privilege for PID)
ip route              # routing table (reveals reachable networks)
```

## Detection and defenses

- **Detection:** repeated interface/route enumeration is low-signal but shows in shell history/auditd; internal service exposure is the real risk.
- **Defenses:** bind sensitive services to `127.0.0.1`, segment networks, and keep credentials out of interface config files.
## Related
- [Linux System & Kernel Enumeration Commands](Linux-System-&-Kernel-Enumeration-Commands.md) — broader local enumeration
- [Linux Applications and Services Enumeration](Linux-Applications-and-Services-Enumeration.md) — enumerate listening services
- Tunneling and Port Forwarding — pivot using discovered interfaces
- SSH Tunneling — pivot to internal subnets
