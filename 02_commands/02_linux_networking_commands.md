# Linux Networking Commands

Quick reference for Linux networking commands used in server
troubleshooting (CentOS/RHEL/Rocky Linux).

## 1. IP address and network interfaces

### `ip addr` / `ip a`

Displays network interfaces, assigned IP addresses, interface state, and
MAC addresses.

``` bash
ip addr
ip a
```

**Options** - `ip -4 addr` or `ip -4 a` --- show IPv4 addresses only. -
`ip -6 a` --- show IPv6 addresses only. - `ip a show dev em2` --- show
details for interface `em2`. - `ip -br a` --- brief interface/address
output.

## 2. Public IP address

### `curl https://ifconfig.me`

Displays the public IP address seen by the external service. This may be
the NAT/proxy egress IP, not an IP assigned directly to the server.

``` bash
curl https://ifconfig.me
curl -4 https://ifconfig.me
```

**Options** - `-4` --- use IPv4. - `-6` --- use IPv6. - `-sS` ---
suppress progress output but still show errors.

## 3. DNS lookup commands

### `nslookup`

Queries DNS records for a hostname or IP address.

``` bash
nslookup google.com
nslookup google.com 8.8.8.8
nslookup -type=MX google.com
```

**Options** - `-type=A` --- IPv4 address record. - `-type=AAAA` --- IPv6
address record. - `-type=MX` --- mail exchanger record. - `-type=NS` ---
name server record. - Specify a DNS server after the hostname to query
that resolver.

### `dig`

Detailed DNS lookup tool; useful for inspecting DNS answers, flags, TTL,
and query timing.

``` bash
dig google.com
dig google.com A
dig google.com AAAA
dig google.com MX
```

**Options** - `+short` --- concise answer only. - `+noall +answer` ---
show only the answer section. - `@192.168.1.4` --- query a specific
DNS server. - `-x 192.168.1.02` --- reverse DNS lookup.

### `host`

Simple command for forward and reverse DNS lookups.

``` bash
host google.com
host -t MX example.com
host 192.168.0.02
```

**Options** - `-t A` --- query IPv4 record. - `-t AAAA` --- query IPv6
record. - `-t MX` --- query mail exchanger record. - `-t NS` --- query
name server record.

### Main difference: `nslookup` vs `dig` vs `host`

  -----------------------------------------------------------------------
  Command                             Main use
  ----------------------------------- -----------------------------------
  `nslookup`                          Interactive or quick DNS queries;
                                      can specify a DNS server.

  `dig`                               Detailed DNS diagnostics; exposes
                                      response sections, flags, TTL, and
                                      timing.

  `host`                              Simple, readable forward/reverse
                                      lookups.
  -----------------------------------------------------------------------

All three query DNS. `dig` is generally preferred for detailed DNS
troubleshooting.

## 4. Trace network path

### `traceroute`

Shows the network hops between the local system and a destination.

``` bash
traceroute google.com
traceroute 192.168.20.52
```

**Options** - `-n` --- do not resolve hop IPs to hostnames. - `-m 20`
--- maximum number of hops. - `-w 2` --- wait up to 2 seconds for each
probe response. - `-T` --- use TCP probes (if supported by the installed
version). - `-I` --- use ICMP probes (if supported).

A `*` means no probe response was received before timeout; it does not
by itself prove that the hop or destination is down.

## 5. Check listening ports and processes

### `ss`

Displays socket information. Useful for checking whether a service is
listening on a port.

``` bash
ss -tunlp
ss -tunlp | grep 3306
```

**Options** - `-t` --- TCP sockets. - `-u` --- UDP sockets. - `-n` ---
numeric addresses and ports; do not resolve names. - `-l` --- listening
sockets. - `-p` --- show process using the socket (may require root). -
`-a` --- all sockets, including non-listening sockets.

Example: `ss -tlnp | grep ':3306'` checks TCP listeners on port 3306.

## 6. Test TCP port connectivity

### `nc` (Netcat)

Tests network connectivity to a host and port; also supports
sending/receiving data.

``` bash
nc -zv syn-uat-maria 3306
nc -zvw 5 192.168.20.52 27017
```

**Options** - `-z` --- scan/check for a listening port without sending
application data. - `-v` --- verbose output. - `-w 5` --- set a 5-second
timeout. - `-n` --- do not resolve hostnames or service names. - `-u`
--- use UDP instead of TCP.

### `telnet`

Opens an interactive TCP connection to a host and port. It can be used
for a basic TCP connectivity test.

``` bash
telnet syn-uat-maria 3306
telnet 192.168.20.52 27017
```

**Options** - `-4` --- use IPv4. - `-6` --- use IPv6. - `-l USER` ---
specify a user for remote login where supported; generally not needed
for port testing.

Exit an active telnet session with `Ctrl+]`, then type `quit`.

### Main difference: `nc` vs `telnet`

  -----------------------------------------------------------------------
  `nc` (Netcat)                       `telnet`
  ----------------------------------- -----------------------------------
  Purpose-built for network           Interactive remote-terminal
  diagnostics and data transfer.      protocol/client; also commonly used
                                      for basic TCP port tests.

  Supports TCP and, with `-u`, UDP.   Primarily TCP.

  Offers convenient scan mode (`-z`)  Less convenient for scripted port
  and timeout (`-w`).                 checks.

  Usually preferred for automated     Useful for quick manual TCP
  connectivity checks.                connection tests.
  -----------------------------------------------------------------------

A successful TCP connection confirms reachability to the port, not
successful application authentication or operation.

## 7. Identify processes using network sockets

### `lsof -i`

Lists open Internet (TCP/UDP) sockets.

``` bash
lsof -i
lsof -i :3306
lsof -iTCP -sTCP:LISTEN
```

**Options** - `-i` --- select Internet network files/sockets. -
`-i :3306` --- show sockets using port 3306. - `-iTCP` --- show TCP
sockets. - `-iUDP` --- show UDP sockets. - `-sTCP:LISTEN` --- filter TCP
listening sockets. - `-n` --- do not resolve IP addresses to
hostnames. - `-P` --- do not convert port numbers to service names; show
numeric ports. - `-p 1516` --- show files/sockets opened by process ID
1516.

**Note:** `lsof -P` alone only disables port-name conversion; combine it
with `-i` to list Internet sockets with numeric ports,
e.g. `lsof -nP -i`.

## 8. HTTP and HTTPS checks

### `curl -IL`

Displays response headers and follows HTTP redirects.

``` bash
curl -I https://google.com
curl -IL https://google.com
```

**Options** - `-I` --- send a HEAD request and display response headers
only. - `-L` --- follow redirects. - `-v` --- verbose connection, TLS,
request, and response details. - `-i` --- include response headers along
with the response body. - `-o FILE` --- write response body to a file. -
`-s` --- silent mode; suppress progress and error messages. - `-S` ---
show errors when used with `-s`. - `-w FORMAT` --- print selected
transfer details after the request. - `--connect-timeout 10` --- maximum
time allowed for connection setup. - `--max-time 45` --- maximum total
time for the operation. - `-k` --- skip TLS certificate verification;
avoid unless specifically justified.

### Print HTTP status and timing metrics

``` bash
curl -sS -o /dev/null -w "HTTP Status: %{http_code}\nDNS Time: %{time_namelookup}s\nConnect Time: %{time_connect}s\nTLS Time: %{time_appconnect}s\nTotal Time: %{time_total}s\n" https://www.google.com
```

**Useful `-w` variables** - `%{http_code}` --- HTTP response status. -
`%{time_namelookup}` --- DNS lookup time. - `%{time_connect}` --- time
until TCP connection is established (cumulative). - `%{time_appconnect}`
--- time until TLS handshake completes (cumulative). -
`%{time_starttransfer}` --- time until first response byte. -
`%{time_total}` --- total operation time. - `%{remote_ip}` --- remote
server IP. - `%{size_download}` --- downloaded size in bytes.

**Flags in the example** - `-sS` --- quiet output while retaining
errors. - `-o /dev/null` --- discard the response body. - `-w` --- print
the selected metrics.

## 9. Resolve hostnames using system configuration

### `getent hosts`

Looks up host information through the system Name Service Switch (NSS)
configuration. Depending on `/etc/nsswitch.conf`, this may check
`/etc/hosts`, DNS, and other configured sources.

``` bash
getent hosts google.com
getent hosts syn-uat-maria
getent hosts 192.168.20.52
```

**Options** - `hosts` --- query the hosts database. - `ahosts` --- query
address information for all configured address families. - `ahostsv4`
--- query IPv4 address information. - `ahostsv6` --- query IPv6 address
information.

## 10. Host and OS information

### `hostnamectl`

Displays or queries system hostname and related operating system
information.

``` bash
hostnamectl
hostnamectl status
hostnamectl --static
hostnamectl --transient
```

**Options** - `status` --- display hostname and system information. -
`--static` --- display static hostname. - `--transient` --- display
transient hostname. - `--pretty` --- display pretty hostname.

## 11. Capture network packets

### `tcpdump`

Captures packets on a network interface. Packet capture may require root
privileges.

``` bash
tcpdump -i em2 -nn -c 10
tcpdump -i em2 -nn port 3306
tcpdump -i em2 -nn host 192.168.20.52
```

**Options** - `-i em2` --- capture on interface `em2`. - `-nn` --- do
not resolve hostnames or port names. - `-c 10` --- stop after 10
packets. - `-v` / `-vv` --- increase output verbosity. -
`-w capture.pcap` --- write packets to a capture file. -
`-r capture.pcap` --- read packets from a capture file. - `-s 0` ---
capture full packets (subject to tool/version behavior).

**Safety:** Capture only approved traffic, keep captures short, and
protect `.pcap` files because they may contain sensitive data. Use a
narrow filter where possible.

------------------------------------------------------------------------

## Quick troubleshooting guide

  ----------------------------------------------------------------------------------------------------------------------------
  Requirement                         Command
  ----------------------------------- ----------------------------------------------------------------------------------------
  Show server IP addresses            `ip -4 a`

  Check public egress IP              `curl -4 https://ifconfig.me`

  Check DNS record details            `dig hostname`

  Check OS-level hostname resolution  `getent hosts hostname`

  Trace network path                  `traceroute -n hostname`

  Check whether a port is listening   `ss -tlnp \| grep ':3306'`

  Test remote TCP port                `nc -zv hostname 3306`

  Identify process using a port       `lsof -nP -i :3306`

  Check HTTP response and redirects   `curl -IL https://hostname`

  Check HTTP/TLS timing               `curl -sS -o /dev/null -w 'HTTP %{http_code} total %{time_total}s\n' https://hostname`

  Capture limited packets             `tcpdump -i em2 -nn -c 10`
  ----------------------------------------------------------------------------------------------------------------------------

** note:** A listening port or successful TCP connection does
not prove that the application is healthy. Verify the application
protocol, authentication, logs, and service response as well.
