# Nmap Primer: Beginner to Advanced

Dec 4, 2026 · @Travis

Nmap is a free, open-source network mapper. It finds which hosts are up, which ports they expose, what software listens there, and what OS they run. The current release is Nmap 7.993 (2026-10-23), which ships with 620 NSE scripts. No command-line options were added in 7.99 through 7.993. The one flag change is that `--release-memory` is now a no-op ([changelog](https://nmap.org/changelog)).

**Authorization first.** Scan only networks you own or have written permission to test. Scans against third-party hosts can breach acceptable-use policies and laws such as the CFAA. Inside an enterprise, get change approval before you run aggressive or evasion scans. Tell the SOC first so the scan does not trigger an incident.

**How to read this primer.** Every option is covered once, at the tier where you first need it:

- **Beginner:** targets, the default scan, basic host discovery, port selection, basic output.
- **Intermediate:** every scan type, service and OS detection, NSE basics, timing templates, all output formats.
- **Advanced:** fine-grained performance tuning, firewall/IDS evasion, advanced NSE, IPv6, and miscellaneous options.

Examples use `scanme.nmap.org` (the project's sanctioned test host) or RFC 1918 ranges like `10.0.0.0/24`. Most options below need root/Administrator (raw sockets): run with `sudo` on Linux and macOS. The table at the end lists every flag.

## Beginner: first scans

A bare `nmap <target>` covers the basics. It pings the host, then scans the 1,000 most common TCP ports and lists open ones. Run as root, it uses a SYN scan (`-sS`); without root it falls back to a connect scan (`-sT`).

```
sudo nmap scanme.nmap.org
```

### Command anatomy

`nmap [scan types] [options] {targets}`. Options can go in any order, and targets usually come last.

### Target specification

Any argument that is not an option is a target. A target can be a hostname, an IP, a CIDR block, or an octet range.

| Syntax / flag | What it does | Example |
| --- | --- | --- |
| hostname / IP | Scans one host | `nmap 10.0.0.5` |
| CIDR | Scans a whole block | `nmap 10.0.0.0/24` |
| Octet ranges | Ranges or lists per octet | `nmap 10.0.0-3.1-254` or `nmap 10.0.0.1,5,9` |
| `-iL <file>` | Reads targets from a file, one per line or space-separated (`-` = stdin) | `nmap -iL scope.txt` |
| `-iR <n>` | Picks n random internet hosts (0 = endless). Do not use it on networks you are not authorized to scan. | `nmap -iR 10 -sn` (lab/research only) |
| `--exclude <list>` | Skips hosts or ranges | `nmap 10.0.0.0/24 --exclude 10.0.0.1,10.0.0.254` |
| `--excludefile <file>` | Skips the hosts listed in a file | `nmap -iL scope.txt --excludefile do-not-scan.txt` |

### Basic host discovery

Before it scans ports, Nmap checks which hosts are up. These four options cover most beginner needs.

| Flag | What it does | Example |
| --- | --- | --- |
| `-sn` | Ping sweep only: lists live hosts, no port scan | `sudo nmap -sn 10.0.0.0/24` |
| `-Pn` | Skips discovery and treats every host as up. Use it when ICMP is blocked and hosts look "down" | `nmap -Pn 10.0.0.5` |
| `-sL` | List scan: prints the targets (and reverse DNS) without sending any packets to them | `nmap -sL 10.0.0.0/28` |
| `-n` / `-R` | `-n` turns off reverse DNS (faster). `-R` resolves every target, even down ones | `nmap -n 10.0.0.0/24` |

### Port selection

| Flag | What it does | Example |
| --- | --- | --- |
| `-p <ports>` | Ports or ranges to scan. Prefix with `T:`, `U:` or `S:` per protocol; a name works too | `nmap -p 22,80,443,8000-8100 host` · `nmap -p U:53,T:22 -sU -sS host` · `nmap -p http* host` |
| `-p-` | All 65,535 TCP ports (1–65535) | `nmap -p- host` |
| `-F` | Fast mode: top 100 ports instead of 1,000 | `nmap -F 10.0.0.0/24` |
| `--top-ports <n>` | Scans the n most common ports | `nmap --top-ports 20 host` |
| `--exclude-ports <ports>` | Leaves ports out of the scan | `nmap -p- --exclude-ports 9100 host` |
| `-r` | Scans ports in order instead of randomizing them | `nmap -r -p 1-1024 host` |

### Basic output and help

| Flag | What it does | Example |
| --- | --- | --- |
| `-v` / `-vv` | More detail; shows open ports as they are found | `nmap -v host` |
| `--open` | Shows only open (or possibly open) ports | `nmap --open 10.0.0.0/24` |
| `--reason` | Shows why each port got its state, such as `syn-ack` or `reset` | `nmap --reason host` |
| `-oN <file>` | Saves the normal text output to a file | `nmap -oN scan.txt host` |
| `-V` | Prints the Nmap version | `nmap -V` |
| `-h` | Prints the options summary | `nmap -h` |

### Starter commands

1. Find live hosts on your subnet: `sudo nmap -sn 192.168.1.0/24`
2. Quick look at one host: `sudo nmap -F -v 192.168.1.10`
3. Full TCP port sweep of one host: `sudo nmap -p- --open 192.168.1.10`
4. Host that ignores pings: `sudo nmap -Pn -p 80,443 192.168.1.10`

## Intermediate: choosing the right scan

At this tier you choose the probe, identify the software behind each port, and save results in a form tools can parse. The usual pattern: discover hosts, run a SYN scan, then version-detect only the open ports.

### Host discovery probes

By default, a privileged scan sends ICMP echo, TCP SYN to 443, TCP ACK to 80, and ICMP timestamp. On a local Ethernet segment it uses ARP instead. Combine probes to reach hosts behind firewalls.

| Flag | What it does | Example |
| --- | --- | --- |
| `-PS[ports]` | TCP SYN ping (default port 80) | `nmap -sn -PS22,443,3389 10.0.0.0/24` |
| `-PA[ports]` | TCP ACK ping; passes stateless filters that drop SYNs | `nmap -sn -PA80,443 10.0.0.0/24` |
| `-PU[ports]` | UDP ping (default 40125); a reply or ICMP unreachable means the host is up | `nmap -sn -PU53,161 10.0.0.0/24` |
| `-PY[ports]` | SCTP INIT ping | `nmap -sn -PY 10.0.0.0/24` |
| `-PE` / `-PP` / `-PM` | ICMP echo / timestamp / address-mask request | `nmap -sn -PE -PP 10.0.0.0/24` |
| `-PO[protocols]` | IP protocol ping (defaults: ICMP, IGMP, IP-in-IP) | `nmap -sn -PO1,2,4 10.0.0.0/24` |
| `-PR` | ARP ping; the default on local Ethernet | `nmap -sn -PR 192.168.1.0/24` |
| `--disable-arp-ping` | Skips ARP/ND, for example on proxy-ARP networks or VPNs | `nmap -sn --disable-arp-ping -PE 10.0.0.0/24` |
| `--traceroute` | Traces the hop path to each host after the scan | `nmap --traceroute host` |
| `--dns-servers <list>` | Uses these resolvers for reverse lookups | `nmap --dns-servers 10.0.0.53 10.0.0.0/24` |
| `--system-dns` | Uses the OS resolver instead of Nmap's own (slower) | `nmap --system-dns host` |

### Scan techniques

Only one TCP scan type can run at a time. UDP (`-sU`) and SCTP scans can be combined with a TCP type.

| Flag | Scan | How it works / when to use | Example |
| --- | --- | --- | --- |
| `-sS` | TCP SYN ("half-open") | Sends SYN; SYN/ACK = open, RST = closed. It never completes the handshake. Default with root; fast | `sudo nmap -sS host` |
| `-sT` | TCP connect | Completes the handshake through the OS. Default without root; louder and logged by services | `nmap -sT host` |
| `-sU` | UDP | Finds DNS, SNMP, DHCP, NTP and similar. Slow, because closed ports are rate-limited by ICMP. Pair it with `--top-ports` | `sudo nmap -sU --top-ports 50 host` |
| `-sA` | TCP ACK | Maps firewall rules. Reports only `filtered` / `unfiltered`, never `open` | `sudo nmap -sA -p 1-1024 host` |
| `-sW` | TCP Window | Like ACK, but reads the RST window size to tell open from closed on some systems | `sudo nmap -sW host` |
| `-sM` | Maimon | FIN/ACK probe; some BSD stacks drop it on open ports | `sudo nmap -sM host` |
| `-sN` / `-sF` / `-sX` | Null / FIN / Xmas | Odd flag combinations that can slip past stateless filters. No response = `open\|filtered`. Windows replies RST to everything, so these do not work against it | `sudo nmap -sF host` |
| `--scanflags <flags>` | Custom TCP flags | Builds your own probe from URG, ACK, PSH, RST, SYN, FIN | `sudo nmap --scanflags URGPSHFIN host` |
| `-sY` | SCTP INIT | SCTP version of a SYN scan (telecom/SS7, Diameter) | `sudo nmap -sY -p 2905,3868 host` |
| `-sZ` | SCTP COOKIE-ECHO | Stealthier SCTP probe; cannot tell open from filtered | `sudo nmap -sZ host` |
| `-sO` | IP protocol | Lists the IP protocols (TCP, ICMP, GRE, ESP...) a host supports | `sudo nmap -sO host` |

### Service and version detection

| Flag | What it does | Example |
| --- | --- | --- |
| `-sV` | Probes open ports for the service name and version | `nmap -sV -p 22,80,443 host` |
| `--version-intensity <0-9>` | Number of probes tried; default 7. Higher is more accurate and slower | `nmap -sV --version-intensity 9 host` |
| `--version-light` | Same as intensity 2; fast | `nmap -sV --version-light 10.0.0.0/24` |
| `--version-all` | Same as intensity 9; tries every probe | `nmap -sV --version-all -p 8443 host` |
| `--allports` | Also version-detects ports normally skipped (such as 9100 printers) | `nmap -sV --allports host` |

### OS detection

| Flag | What it does | Example |
| --- | --- | --- |
| `-O` | Fingerprints the OS from TCP/IP stack behavior. Needs root and at least one open and one closed port | `sudo nmap -O host` |
| `--osscan-limit` | Runs OS detection only on promising hosts; saves time on large ranges | `sudo nmap -O --osscan-limit 10.0.0.0/24` |
| `--osscan-guess` / `--fuzzy` | Prints closest-match guesses when there is no exact match | `sudo nmap -O --osscan-guess host` |
| `-A` | Aggressive: OS detection + version detection + default scripts + traceroute in one flag. Noisy | `sudo nmap -A host` |

### Nmap Scripting Engine (NSE) basics

NSE runs Lua scripts against hosts and ports. Scripts are grouped into categories: `auth`, `broadcast`, `brute`, `default`, `discovery`, `dos`, `exploit`, `external`, `fuzzer`, `intrusive`, `malware`, `safe`, `version`, `vuln`.

| Flag | What it does | Example |
| --- | --- | --- |
| `-sC` | Runs the `default` category (same as `--script=default`) | `nmap -sC -sV host` |
| `--script <spec>` | Script names, categories, files, directories, or a boolean expression | `nmap --script vuln host` · `nmap --script "http-*" -p 80 host` |
| `--script-args <k=v,...>` | Passes arguments to scripts | `nmap --script http-title --script-args http.useragent="Mozilla" -p 80 host` |
| `--script-help <spec>` | Shows what a script or category does | `nmap --script-help ssl-enum-ciphers` |

Useful starter scripts: `ssl-enum-ciphers` (TLS audit), `smb-os-discovery`, `http-title`, `ssh2-enum-algos`, `dns-brute`, `banner`.

### Timing templates

`-T<0-5>` sets every timing value at once. `-T3` is the default.

| Template | Name | Use it for |
| --- | --- | --- |
| `-T0` | paranoid | IDS evasion; 5 minutes between probes |
| `-T1` | sneaky | IDS evasion; 15 seconds between probes |
| `-T2` | polite | Fragile hosts or busy links; 0.4 s between probes |
| `-T3` | normal | Default |
| `-T4` | aggressive | Modern, reliable networks; the usual choice for internal assessments |
| `-T5` | insane | Very fast networks only; can miss ports |

Example: `sudo nmap -T4 -sS -p- 10.0.0.5`

### Output formats

| Flag | Format | Example |
| --- | --- | --- |
| `-oN <file>` | Normal text | `nmap -oN scan.nmap host` |
| `-oX <file>` | XML, for tools, parsers and SIEM import | `nmap -oX scan.xml host` |
| `-oG <file>` | Grepable, one line per host (deprecated but handy) | `nmap -oG - host \| grep open` |
| `-oS <file>` | "Script kiddie" leetspeak (a joke) | `nmap -oS skid.txt host` |
| `-oA <basename>` | Normal + XML + grepable at once | `nmap -oA engagement/dmz host` |
| `-d` / `-dd` | Debug output | `nmap -d host` |
| `--append-output` | Appends to output files instead of overwriting | `nmap -oN all.txt --append-output host2` |
| `--resume <file>` | Resumes an interrupted scan from its `-oN` or `-oG` file | `nmap --resume scan.gnmap` |

Tip: use `-oA` on every scan you might need again. The XML file feeds `ndiff`, Metasploit `db_import`, and most reporting tools.

## Advanced: tuning, evasion, and automation

At this tier you tune Nmap for scale or stealth, debug what goes on the wire, and drive NSE with precision. Evasion and spoofing options can break things or trip legal and contractual lines, so name them in your rules of engagement.

### Fine-grained timing and performance

These values override the `-T` template. Times take `ms`, `s`, `m` or `h` (for example `500ms`, `30m`).

| Flag | What it does | Example |
| --- | --- | --- |
| `--min-hostgroup` / `--max-hostgroup <n>` | Number of hosts scanned in parallel | `nmap --min-hostgroup 256 10.0.0.0/16` |
| `--min-parallelism` / `--max-parallelism <n>` | Probes in flight at once | `nmap --max-parallelism 10 host` |
| `--initial-rtt-timeout` / `--min-rtt-timeout` / `--max-rtt-timeout <time>` | Bounds on how long Nmap waits for a probe reply | `nmap --max-rtt-timeout 200ms 10.0.0.0/24` |
| `--max-retries <n>` | Caps retransmissions per port (default up to 10) | `nmap --max-retries 1 -p- host` |
| `--host-timeout <time>` | Gives up on a host after this long | `nmap --host-timeout 15m -iL scope.txt` |
| `--scan-delay` / `--max-scan-delay <time>` | Minimum (and maximum) wait between probes to a host | `nmap --scan-delay 1s host` |
| `--min-rate` / `--max-rate <pps>` | Floor or ceiling in packets per second | `nmap --min-rate 5000 -p- host` · `nmap --max-rate 50 host` |
| `--defeat-rst-ratelimit` | Ignores RST rate limiting. Faster, but closed and filtered ports may be misreported | `nmap -sS --defeat-rst-ratelimit host` |
| `--defeat-icmp-ratelimit` | Same idea for UDP; slow ports may be marked `closed\|filtered` | `nmap -sU --defeat-icmp-ratelimit host` |
| `--nsock-engine <engine>` | Chooses the I/O engine: `epoll`, `kqueue`, `poll`, `select`, `iocp` | `nmap --nsock-engine poll host` |
| `--max-os-tries <n>` | OS detection attempts per host (default 5) | `nmap -O --max-os-tries 1 10.0.0.0/24` |

### Firewall/IDS evasion and spoofing

| Flag | What it does | Example |
| --- | --- | --- |
| `-f` / `--mtu <n>` | Splits packets into 8-byte fragments (`-ff` = 16) or a custom MTU (a multiple of 8) | `sudo nmap -f host` · `sudo nmap --mtu 24 host` |
| `-D <decoy1,decoy2,ME,...>` | Sends extra probes from decoy IPs so the real source is hidden among them. `RND:n` picks random decoys | `sudo nmap -D RND:5,ME host` |
| `-S <ip>` | Spoofs the source address. Replies go to the spoofed IP, so pair it with `-e` and `-Pn` | `sudo nmap -S 10.0.0.99 -e eth0 -Pn host` |
| `-e <iface>` | Sends from this interface; since 7.991 it also binds to that interface's IP | `sudo nmap -e tun0 host` |
| `-g` / `--source-port <port>` | Fixed source port; abuses rules that trust traffic from 53 or 88 | `sudo nmap -g 53 host` |
| `--proxies <url1,...>` | Relays TCP connects through HTTP/SOCKS4 proxies. Limited: connect scans and some NSE only | `nmap -sT -Pn --proxies socks4://127.0.0.1:9050 host` |
| `--data <hex>` | Appends a custom binary payload | `sudo nmap --data 0xdeadbeef host` |
| `--data-string <string>` | Appends a custom ASCII payload | `sudo nmap --data-string "AUTHORIZED-SCAN" host` |
| `--data-length <n>` | Appends n random bytes (changes probe signatures) | `sudo nmap --data-length 25 host` |
| `--ip-options <opts>` | Sets IP options such as loose/strict source routing (`L`/`S`) or record route (`R`) | `sudo nmap --ip-options "R" host` |
| `--ttl <n>` | Sets the IP time-to-live | `sudo nmap --ttl 64 host` |
| `--spoof-mac <mac\|prefix\|vendor>` | Fakes the source MAC; `0` = random, or a vendor name | `sudo nmap --spoof-mac Dell host` |
| `--badsum` | Sends bad checksums. Real stacks drop them, so a reply means a middlebox answered | `sudo nmap --badsum host` |
| `--adler32` | Uses the old Adler-32 checksum for SCTP | `sudo nmap -sY --adler32 host` |

### Indirect scans

| Flag | What it does | Example |
| --- | --- | --- |
| `-sI <zombie[:port]>` | Idle scan. It reads a zombie host's IP ID counter, so no packet from your IP reaches the target. Needs a zombie with predictable IP IDs | `sudo nmap -Pn -sI 10.0.0.50 host` |
| `-b <user:pass@ftp:port>` | FTP bounce scan through a vulnerable FTP server. Mostly historical | `nmap -Pn -b anonymous@ftp.lab:21 host` |

### Advanced NSE

| Flag | What it does | Example |
| --- | --- | --- |
| `--script "<expr>"` | Boolean selection with `and`, `or`, `not` | `nmap --script "default or safe and not intrusive" host` |
| `--script +<name>` | `+` forces the script to run even if its portrule does not match | `nmap --script +http-title -p 8081 host` |
| `--script-args-file <file>` | Loads script arguments from a file | `nmap --script brute --script-args-file args.txt host` |
| `--script-trace` | Shows all data each script sends and receives | `nmap --script http-headers --script-trace -p 80 host` |
| `--script-updatedb` | Rebuilds `script.db` after you add custom scripts | `sudo nmap --script-updatedb` |
| `--script-timeout <time>` | Kills scripts that run longer than this | `nmap --script vuln --script-timeout 2m host` |
| `--version-trace` | Traces version-detection probes (like `--packet-trace` for `-sV`) | `nmap -sV --version-trace -p 443 host` |

Since 7.992, NSE kills any script thread that runs more than 5 seconds without yielding. Allocations above 400 MB raise an error. Keep this in mind when you write custom scripts.

### IPv6

| Flag | What it does | Example |
| --- | --- | --- |
| `-6` | Scans IPv6 targets; most scan types and NSE support it | `sudo nmap -6 -sS fe80::1%eth0` |
| `--script targets-ipv6-multicast-*` | Finds link-local IPv6 neighbors by multicast | `sudo nmap -6 --script targets-ipv6-multicast-echo -e eth0` |

### Debugging, output and runtime

| Flag | What it does | Example |
| --- | --- | --- |
| `--packet-trace` | Prints every packet sent and received | `sudo nmap --packet-trace -p 80 host` |
| `--iflist` | Lists interfaces and routes as Nmap sees them | `nmap --iflist` |
| `--stats-every <time>` | Prints progress periodically; works with `--noninteractive` since 7.991 | `nmap --stats-every 30s -p- host` |
| `--noninteractive` | Turns off runtime keyboard commands (for cron and CI) | `nmap --noninteractive -oA nightly 10.0.0.0/24` |
| `--stylesheet <url>` / `--webxml` / `--no-stylesheet` | Controls the XSL link in XML output, for HTML reports | `nmap -oX r.xml --webxml host` |
| `--log-errors` | Writes errors and warnings to the normal output file | `nmap -oN s.txt --log-errors host` |

Runtime keys while a scan runs: `v`/`V` more or less verbosity, `d`/`D` debug level, `p`/`P` packet tracing on/off, `?` help, any other key prints a status line with an ETA.

### Miscellaneous

| Flag | What it does | Example |
| --- | --- | --- |
| `--datadir <dir>` | Custom location for `nmap-services`, scripts, and other data files | `nmap --datadir ~/nmap-data host` |
| `--servicedb` / `--versiondb <file>` | Custom services or service-probe files | `nmap --servicedb my-services host` |
| `--send-eth` / `--send-ip` | Sends raw Ethernet frames, or sends at the IP layer | `sudo nmap --send-ip host` |
| `--privileged` / `--unprivileged` | Assumes the user does or does not have raw-socket rights (useful with Linux capabilities) | `nmap --privileged host` |
| `--resolve-all` | Scans every IP a hostname resolves to, not just the first | `nmap --resolve-all example.com` |
| `--unique` | Scans each IP only once, even if listed twice | `nmap --unique -iL dupes.txt` |
| `--discovery-ignore-rst` | Does not treat a RST as proof a host is up (helps with firewalls that spoof RSTs) | `nmap --discovery-ignore-rst 10.0.0.0/24` |
| `--release-memory` | No-op since 7.991 (memory is always released) | n/a |

## Reading results and proven workflows

### Port states

| State | Meaning | Typical cause |
| --- | --- | --- |
| `open` | An application is accepting connections | Listening service |
| `closed` | Reachable, but nothing is listening | Host up, port unused |
| `filtered` | No answer, or an ICMP unreachable; a filter is in the way | Firewall dropping probes |
| `unfiltered` | Reachable, but open/closed is unknown (ACK scan only) | Stateless filter lets ACKs through |
| `open\|filtered` | No response; could be either | UDP, FIN/Null/Xmas, IP protocol scans |
| `closed\|filtered` | Cannot tell closed from filtered | Idle scan only |

Add `--reason` whenever a state surprises you; it shows the exact response behind each verdict.

### Workflow: internal network assessment

1. Discover live hosts: `sudo nmap -sn -PE -PS22,80,443,445,3389 -PA80 -oA 01-discovery 10.0.0.0/16`
2. Build a live-host list: `grep Up 01-discovery.gnmap | cut -d' ' -f2 > live.txt`
3. Sweep all TCP ports quickly: `sudo nmap -sS -p- -T4 --min-rate 2000 --max-retries 2 -iL live.txt -oA 02-allports`
4. Version and script scan only open ports: `sudo nmap -sV -sC -O -p <open-ports> -iL live.txt -oA 03-detail`
5. Top UDP services: `sudo nmap -sU --top-ports 100 -T4 -iL live.txt -oA 04-udp`
6. Targeted checks: `nmap --script ssl-enum-ciphers -p 443,8443 -iL live.txt` · `nmap --script smb-security-mode,smb2-security-mode -p 445 -iL live.txt`

### Workflow: external attack-surface check

1. Confirm scope and exclusions in writing, then load them: `-iL scope.txt --excludefile exclusions.txt`
2. Skip ping, because perimeter firewalls drop ICMP: `sudo nmap -Pn -sS --top-ports 1000 -T3 -iL scope.txt -oA ext-tcp`
3. Fingerprint what's exposed: `sudo nmap -Pn -sV --version-intensity 7 -sC -p <open> -iL scope.txt -oA ext-detail`
4. Look for drift week to week: `ndiff ext-detail-lastweek.xml ext-detail.xml`

### Workflow: firewall rule validation

1. Map filtering: `sudo nmap -sA -p 1-65535 -Pn host` (shows `unfiltered` vs `filtered`)
2. Test source-port trust: `sudo nmap -sS -g 53 -Pn -p 1-1024 host`, then compare against a scan without `-g`.
3. Check that the change landed by re-running the same `-oA` scan and running `ndiff` on the two XML files.

### Workflow: low-and-slow (purple team / detection testing)

`sudo nmap -sS -T1 --max-retries 1 --data-length 16 -D RND:3,ME -Pn -p 22,80,443,445 host -oA stealth-test`

After it runs, check whether your SIEM and IDS caught it. This is a direct way to test port-scan detections.

## Quick reference: every flag by category

| Category | Flags | Tier |
| --- | --- | --- |
| Target specification | `-iL` `-iR` `--exclude` `--excludefile` `--resolve-all` `--unique` | Beginner (last two: Advanced) |
| Host discovery | `-sL` `-sn` `-Pn` `-n` `-R` | Beginner |
| Discovery probes and DNS | `-PS` `-PA` `-PU` `-PY` `-PE` `-PP` `-PM` `-PO` `-PR` `--disable-arp-ping` `--discovery-ignore-rst` `--traceroute` `--dns-servers` `--system-dns` | Intermediate |
| Scan techniques | `-sS` `-sT` `-sU` `-sA` `-sW` `-sM` `-sN` `-sF` `-sX` `--scanflags` `-sY` `-sZ` `-sO` | Intermediate |
| Indirect scans | `-sI` `-b` | Advanced |
| Port specification | `-p` `-p-` `-F` `--top-ports` `--port-ratio` `--exclude-ports` `-r` | Beginner |
| Service/version detection | `-sV` `--version-intensity` `--version-light` `--version-all` `--allports` `--version-trace` | Intermediate (trace: Advanced) |
| OS detection | `-O` `--osscan-limit` `--osscan-guess` `--max-os-tries` | Intermediate |
| NSE | `-sC` `--script` `--script-args` `--script-args-file` `--script-help` `--script-trace` `--script-updatedb` `--script-timeout` | Intermediate / Advanced |
| Timing templates | `-T0` to `-T5` | Intermediate |
| Performance tuning | `--min/max-hostgroup` `--min/max-parallelism` `--initial/min/max-rtt-timeout` `--max-retries` `--host-timeout` `--scan-delay` `--max-scan-delay` `--min-rate` `--max-rate` `--defeat-rst-ratelimit` `--defeat-icmp-ratelimit` `--nsock-engine` | Advanced |
| Evasion and spoofing | `-f` `--mtu` `-D` `-S` `-e` `-g` `--source-port` `--proxies` `--data` `--data-string` `--data-length` `--ip-options` `--ttl` `--spoof-mac` `--badsum` `--adler32` | Advanced |
| Output | `-oN` `-oX` `-oG` `-oS` `-oA` `-v` `-d` `--reason` `--open` `--packet-trace` `--iflist` `--append-output` `--resume` `--stylesheet` `--webxml` `--no-stylesheet` `--stats-every` `--noninteractive` `--log-errors` | Beginner to Advanced |
| Miscellaneous | `-6` `-A` `--datadir` `--servicedb` `--versiondb` `--send-eth` `--send-ip` `--privileged` `--unprivileged` `--release-memory` (no-op) `-V` `-h` | Mixed |

`--port-ratio <0-1>` scans ports more common than the given frequency in `nmap-services`. Example: `nmap --port-ratio 0.1 host`.

## Sources

- [Nmap options summary (nmap.org)](https://nmap.org/book/man-briefoptions.html)
- [Nmap Reference Guide (nmap.org)](https://nmap.org/book/man.html)
- [Nmap changelog (nmap.org)](https://nmap.org/changelog)
