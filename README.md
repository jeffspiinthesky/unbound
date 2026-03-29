# Unbound DNS Resolver - Setup and Configuration Guide

## Summary

Unbound is a validating, recursive, and caching DNS resolver developed by NLnet Labs. It is distributed free of charge in open-source form under the Modified BSD License.

It combines three key roles:

- **Recursive resolver** - Rather than simply forwarding queries to a third-party DNS provider, Unbound resolves queries itself by walking the DNS tree from the root down.
- **Caching** - Resolved queries are cached locally, meaning that subsequent queries for the same domain are served from cache and are significantly faster.
- **Validating** - Unbound supports DNSSEC, which through an authentication chain verifies that DNS query responses are unaltered and authentic.

Unbound also supports DNS-over-TLS (DoT) and DNS-over-HTTPS (DoH), allowing it to forward queries to upstream resolvers over an encrypted channel, preventing your ISP from observing your DNS traffic. Additional privacy features include Query Name Minimisation and support for authority zones.

---

## Pre-Installation: Establishing a Baseline

Before installing Unbound, it is strongly recommended to run a DNS leak test to establish a baseline of your current DNS behaviour. This allows you to make a clear before-and-after comparison to demonstrate the privacy benefits that Unbound provides.

### Running the dnsleaktest.com Extended Test

Visit [https://www.dnsleaktest.com](https://www.dnsleaktest.com/) in your browser and click the **Extended Test** button. The extended test performs 6 rounds of 6 queries (36 queries in total) to ensure that all DNS servers in use are discovered. This takes between 10 and 30 seconds longer than the standard test but provides a much higher degree of confidence in the results.

**What to record from the baseline test:**

- The names and IP addresses of all DNS servers shown in the results. These will most likely be servers operated by your ISP.
- A screenshot of the results for comparison after installation.

At this stage, your ISP's DNS resolvers will almost certainly appear in the results. This demonstrates that your ISP can observe all of your DNS queries — and therefore has visibility into every domain name you visit. This is the privacy exposure that Unbound, combined with DNS-over-TLS forwarding, is designed to eliminate.

---

## Installation on Debian via apt

Unbound is available in the standard Debian repositories. To install it, run:

```bash
sudo apt update
sudo apt install unbound
```

This will also install the `dns-root-data` package as a dependency, which provides the root  
hints file and is automatically kept up to date by the package manager.

To verify the service is running after installation:

```bash
sudo systemctl status unbound
```

> **Note:** If another service is already listening on UDP port 53 (such as `systemd-resolved`),  
> Unbound may fail to start. You will need to stop and disable that service first.

---

## Configuration

The main configuration file is located at `/etc/unbound/unbound.conf`. It is recommended to  
validate the configuration file after any changes using:

```bash
sudo unbound-checkconf
```

Then restart the service to apply changes:

```bash
sudo systemctl restart unbound
```

### Basic Configuration

The following provides a solid baseline configuration. Edit `/etc/unbound/unbound.conf` and  
add or update the `server:` section:

```text
server:
    # Listen on all interfaces
    interface: 0.0.0.0
    interface: ::0

    # Allow access from local network - adjust subnet to match your network
    access-control: 127.0.0.1/8 allow
    access-control: 192.168.0.0/24 allow
    access-control: ::1 allow

    # Hide identity and version for security
    hide-identity: yes
    hide-version: yes

    # Hardening options
    harden-glue: yes
    harden-dnssec-stripped: yes
    harden-below-nxdomain: yes

    # Performance and cache options
    prefetch: yes
    prefetch-key: yes
    serve-expired: yes

    # Logging - increase verbosity value for more detail
    verbosity: 1
    logfile: "/var/log/unbound/unbound.log"

    # Root hints file - provided and updated by the dns-root-data package
    root-hints: "/usr/share/dns/root.hints"
```

### Enabling DNSSEC and Creating the Trust Anchor

> **NOTE:** On Raspberry PI OS, the `unbound` package automatically installs a trust anchor and configures it via `/etc/unbound/unbound.conf.d/root-auto-trust-anchor-file.conf`. Check whether this file already exists before following the steps below, as manual configuration may not be necessary.

DNSSEC allows Unbound to verify the integrity of DNS responses through a chain of trust  
anchored at the root zone. To generate the trust anchor file, run:

```bash
sudo apt install -y unbound-anchor
sudo unbound-anchor -a /etc/unbound/root.key
```

Then add the following to the `server:` section of your configuration file:

```text
    # DNSSEC trust anchor
    auto-trust-anchor-file: "/etc/unbound/root.key"
```

The `auto-trust-anchor-file` directive tells Unbound to use this file as its DNSSEC trust  
anchor and to automatically update it using RFC 5011 key rollover tracking.

To verify that DNSSEC validation is working, query a DNSSEC-signed domain and check for the  
`ad` (Authentic Data) flag in the response:

```bash
dig example.com @127.0.0.1
```

A successful DNSSEC-validated response will contain `ad` in the flags section of the output.

### Configuring Encrypted Forwarding (DNS-over-TLS)

By default, Unbound operates as a pure recursive resolver. To instead forward queries to an  
upstream resolver over an encrypted TLS connection, the following configuration is required.

**Step 1:** Point Unbound to the system CA certificate bundle by adding the following to the  
`server:` section:

```text
    # CA certificate bundle for TLS validation
    tls-cert-bundle: "/etc/ssl/certs/ca-certificates.crt"
```

**Step 2:** Add a `forward-zone` block to forward all queries over TLS. The following example  
uses Cloudflare and Quad9 as upstream resolvers for redundancy:

```text
forward-zone:
    name: "."
    forward-tls-upstream: yes
    forward-first: no

    # Cloudflare
    forward-addr: 1.1.1.1@853#cloudflare-dns.com
    forward-addr: 1.0.0.1@853#cloudflare-dns.com

    # Quad9
    forward-addr: 9.9.9.9@853#dns.quad9.net
    forward-addr: 149.112.112.112@853#dns.quad9.net
```

Key points:

- `name: "."` applies this forward zone to the entire DNS namespace.
- Port `853` is the standard port for DNS-over-TLS.
- `forward-tls-upstream: yes` enables encrypted forwarding.
- `forward-first: no` prevents fallback to unencrypted recursive resolution if forwarding  
    fails, ensuring DNS traffic is always encrypted or not sent at all.
- The `#hostname` suffix on each address is used by Unbound to validate the TLS certificate  
    presented by the upstream resolver.
- Multiple upstream resolvers are configured for redundancy. Unbound will automatically  
    spread queries across them, provided each responds within 400 milliseconds.

> **Warning:** Ensure the domain names after the `#` are correct for each resolver. Unbound  
> does not produce distinct error messages for certificate mismatches versus missing root  
> certificates, making misconfiguration difficult to diagnose.

---

## Automated Package Updates via systemd Timer

Rather than using a cron job, a systemd service and timer pair is the modern approach on  
Debian-derived systems. This integrates cleanly with the rest of the system, benefits from  
systemd's logging via `journald`, and supports features like `Persistent=true`, which ensures  
the job runs on next boot if the system was powered off at the scheduled time.

Three files need to be created:

### Step 1: Create the Update Script

First, create a shell script that will perform the update. This keeps the service unit clean  
and makes the update logic easy to modify independently.

Create the file `/usr/local/sbin/apt-auto-update.sh`:

```bash
#!/bin/bash
apt-get update -q
apt-get upgrade -y -q
```

Make it executable:

```bash
sudo chmod +x /usr/local/sbin/apt-auto-update.sh
```

### Step 2: Create the systemd Service Unit

The service unit defines what to run. Create the file  
`/etc/systemd/system/apt-auto-update.service`:

```text
[Unit]
Description=Automatic apt package update and upgrade
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/apt-auto-update.sh
StandardOutput=journal
StandardError=journal
```

Key points:

- `Type=oneshot` tells systemd this is a task that runs and exits, rather than a persistent  
    service.
- `After=network-online.target` and `Wants=network-online.target` ensure the network is  
    available before the update runs, which is essential for downloading packages.
- `StandardOutput=journal` and `StandardError=journal` direct all output to the systemd  
    journal, making it easy to review with `journalctl`.

### Step 3: Create the systemd Timer Unit

The timer unit defines the schedule. Create the file  
`/etc/systemd/system/apt-auto-update.timer`:

```text
[Unit]
Description=Weekly timer for automatic apt package update and upgrade

[Timer]
OnCalendar=Sun *-*-* 03:00:00
Persistent=true
Unit=apt-auto-update.service

[Install]
WantedBy=timers.target
```

Key points:

- `OnCalendar=Sun *-*-* 03:00:00` schedules the timer to run every Sunday at 03:00.  
    This can be adjusted to any schedule you require.
- `Persistent=true` ensures that if the system was offline at the scheduled time, the  
    job will run at the next available opportunity after boot.
- `Unit=apt-auto-update.service` explicitly links the timer to the service unit.

### Step 4: Enable and Start the Timer

Reload the systemd daemon to pick up the new unit files, then enable and start the timer:

```bash
sudo systemctl daemon-reload
sudo systemctl enable apt-auto-update.timer
sudo systemctl start apt-auto-update.timer
```

Note that it is the **timer** that is enabled and started, not the service. The service is  
invoked automatically by the timer on schedule.

### Verifying the Timer

To confirm the timer is active and to see when it is next scheduled to run:

```bash
sudo systemctl list-timers apt-auto-update.timer
```

To view the output logs from previous runs:

```bash
sudo journalctl -u apt-auto-update.service
```

To run the update immediately outside of the schedule (useful for testing):

```bash
sudo systemctl start apt-auto-update.service
```

> **Note:** Debian systems also provide the `unattended-upgrades` package as an alternative,  
> which offers more granular control over which packages are automatically updated, and  
> supports automatic reboots and email notifications. It can be installed with  
> `sudo apt install unattended-upgrades`.

---

## Verification

### Check the Service is Running

```bash
sudo systemctl status unbound
```

### Install bind9-dnsutils
```
sudo apt install -y bind9-dnsutils
```

### Test Basic DNS Resolution

```bash
dig example.com @127.0.0.1
```

Run this command twice in quick succession. The first query will be resolved upstream, and  
the second will be served from cache. You should observe a significantly lower query time  
on the second run (often under 1ms).

### Verify DNSSEC Validation

```bash
# Should succeed with 'ad' flag — valid DNSSEC 
dig sigok.verteiltesysteme.net @127.0.0.1 
# Should fail with SERVFAIL — intentionally broken DNSSEC 
dig sigfail.verteiltesysteme.net @127.0.0.1
```

In the first response, look for  `ad` in the flags line:
```
;; flags: qr rd ra ad; 
``` 
And the second should return:  
```
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL
```

Check the flags section of the output for the `ad` (Authentic Data) flag, which confirms  
that the response has been successfully validated using DNSSEC.

### Verify Encrypted Forwarding

To confirm that DNS traffic is being sent over TLS (port 853) and not in plaintext (port 53),  
use `tcpdump`:

```bash
sudo apt install -y tcpdump
sudo tcpdump -i any port 853
```

A successful setup will show TLS connections being established to your configured upstream  
resolvers on port 853, with no DNS traffic visible on port 53.

### DNS Leak Verification via dnsleaktest.com

As a final and highly visible confirmation of the privacy benefits of your Unbound  
installation, visit [https://www.dnsleaktest.com](https://www.dnsleaktest.com/ "Open link in a new tab") and run the  
**Extended Test** again.

The extended test performs 6 rounds of 6 queries (36 queries in total) to ensure all DNS  
servers in use are discovered. Compare the results against the baseline recorded before  
installation, and verify the following:

- **Your ISP's DNS servers should no longer appear** in the results. If they do, DNS queries  
    are still leaking outside of Unbound and the configuration should be reviewed.
- **Only your configured upstream resolvers should be listed** — in the case of this guide,  
    servers belonging to Cloudflare (1.1.1.1 / 1.0.0.1) and/or Quad9 (9.9.9.9 /  
    149.112.112.112) should appear.
- **The geographic location of the resolvers** shown should correspond to Cloudflare or Quad9  
    infrastructure, rather than your ISP's local network.

A clean result — showing only your chosen upstream resolvers and no ISP servers — confirms  
that Unbound is successfully intercepting all DNS queries, forwarding them over an encrypted  
TLS connection, and that your ISP no longer has visibility into your DNS traffic.

> **Note:** If your ISP's resolvers still appear after configuration, check that your system's  
> DNS settings are correctly pointing to your Unbound instance (127.0.0.1) and that no other  
> DNS resolver is configured as a fallback on any active network interface.

### Check Logs for Errors

```bash
sudo tail -f /var/log/unbound/unbound.log
```

Monitor the log output for any certificate errors or TLS connection failures, which may  
indicate a misconfiguration or a potential attempt to intercept your DNS traffic.

## Set up DNS-over-TLS for local unbound

### Create self-signed certificate
```
sudo openssl req -x509 -newkey rsa:4096 \
  -keyout /etc/unbound/unbound.key \
  -out /etc/unbound/unbound.pem \
  -days 365 -nodes \
  -subj "/CN=unbound-local"

sudo chown unbound:unbound /etc/unbound/unbound.key /etc/unbound/unbound.pem
```

### Add cert details to config
``` bash
vi /etc/unbound/unbound.conf.d/unbound.conf
```
Make sure the following is in the ```server``` block, not the ```forward-zone``` block
```
    tls-service-key: "/etc/unbound/unbound.key"
    tls-service-pem: "/etc/unbound/unbound.pem"
    tls-port: 853
```

### Enable Listen on port 853
```
    # Listen on TLS interfaces
    interface: 0.0.0.0@853
    interface: ::0@853
```

### Check configuration
``` bash
pi@unbound:~ $ sudo unbound-checkconf
unbound-checkconf: no errors in /etc/unbound/unbound.conf
```

### Restart server
``` bash
sudo systemctl restart unbound
sudo ss -tlnp | grep -E "853|unbound"
LISTEN 0      256          0.0.0.0:853       0.0.0.0:*    users:(("unbound",pid=2454,fd=8)) 
LISTEN 0      256          0.0.0.0:53        0.0.0.0:*    users:(("unbound",pid=2454,fd=4)) 
LISTEN 0      256             [::]:853          [::]:*    users:(("unbound",pid=2454,fd=10))
LISTEN 0      256             [::]:53           [::]:*    users:(("unbound",pid=2454,fd=6)) 
```

### Set up client system to use unbound DNS server using TLS
```
nmcli connection modify "JeffySky" connection.dns-over-tls opportunistic
nmcli connection down "JeffySky" && nmcli connection up "JeffySky"
nmcli connection show "JeffySky" | grep dns-over-tls
```
This should return something like:
```
connection.dns-over-tls:                1 (opportunistic)
```

### Verify
``` bash
sudo tcpdump -i eth0 dst port 853
```
On the client system, browse to a location that'll definitely not be in cache. Then on the Unbound server. look for destination IP being the PI and ```.domain-s``` as the port e.g.
``` bash
18:28:38.913849 IP 192.168.0.17.48536 > 192.168.0.232.domain-s: Flags [.], ack 519, win 501, options [nop,nop,TS val 4130391329 ecr 4269481480], length 0
```

### Certificate Renewal
The one remaining housekeeping item is your self-signed certificate expires in 365 days. You'll want to renew it before then, otherwise DoT clients will refuse to connect. You could set up a cron job to automate that:

```bash
sudo crontab -e
```
Add:
```
0 3 1 * * openssl req -x509 -newkey rsa:4096 -keyout /etc/unbound/unbound.key -out /etc/unbound/unbound.pem -days 365 -nodes -subj "/CN=unbound-local" && systemctl restart unbound
```

This regenerates the certificate on the 1st of every month and restarts Unbound automatically.

## Integration with Pi-hole

Pi-hole is a network-wide DNS server that blocks ads and malicious domains by checking incoming DNS queries against curated blocklists before they are resolved. It is commonly used as the primary DNS server for all devices on a local network.

Unbound and Pi-hole are complementary technologies and work very well together. This section describes how to integrate them for maximum benefit.

---
### Architectural Approach

The correct architecture is to place Pi-hole **in front of** Unbound in the DNS resolution stack, so that queries flow in the following order:

Client Device → Pi-hole → Unbound → Upstream Resolver (e.g. Cloudflare / Quad9 via DoT)

**Why Pi-hole must sit in front of Unbound:**

Pi-hole performs its blocking function by inspecting DNS queries *before* they are resolved.
If Unbound were placed in front of Pi-hole, queries would already be resolved by the time
Pi-hole saw them, giving it no meaningful opportunity to apply its blocklists. Pi-hole must
therefore be the first point of contact for all DNS queries on your network.

**Why Unbound must sit behind Pi-hole:**

Without Unbound, Pi-hole would typically forward unblocked queries to a third-party resolver
such as your ISP's DNS servers or a public resolver like 8.8.8.8. This means:

- All unblocked DNS queries are sent in plaintext, visible to your ISP.
- There is no DNSSEC validation of responses.
- You are dependent on and trusting a third-party resolver.

By replacing that third-party resolver with a local Unbound instance, all queries that
Pi-hole passes through benefit from:

- **DNSSEC validation** — responses are cryptographically verified as authentic and unaltered.
- **Encrypted forwarding** — queries are sent to upstream resolvers over DNS-over-TLS,
  preventing your ISP from observing your DNS traffic.
- **Local caching** — frequently resolved domains are served from cache, improving performance.
- **Privacy** — no single third-party resolver sees all of your DNS traffic.

In summary, Pi-hole handles *what* gets resolved (blocking unwanted domains), while Unbound
handles *how* it gets resolved (securely, privately, and with validation).

---
### Implementation

Since Pi-hole occupies port 53 (the standard DNS port), Unbound must be configured to listen
on a different port. Port **5335** is the conventional choice for this integration.

#### Step 1: Configure Unbound to Listen on Port 5335

In `/etc/unbound/unbound.conf`, update the `server:` section to set the port:
```
server:  
port: 5335  
interface: 127.0.0.1
```

Setting `interface: 127.0.0.1` restricts Unbound to only accept connections from the local
machine, since in this architecture it is acting as a backend resolver for Pi-hole rather
than a network-facing service.

After making this change, validate and restart Unbound:

```bash
sudo unbound-checkconf
sudo systemctl restart unbound
```

#### Step 2: Point Pi-hole at Unbound

In the Pi-hole admin interface:

1. Navigate to **Settings → DNS**.
2. Uncheck all existing upstream DNS servers.
3. In the **Custom DNS** field, enter `127.0.0.1#5335` if Pi-hole and Unbound are running  
    on the same machine, or `<unbound-host-ip>#5335` if Unbound is running on a separate  
    machine.
4. Ensure no other upstream DNS servers are enabled, so that all non-blocked queries flow  
    exclusively through Unbound.
5. Save the settings.

> **Note:** Pi-hole uses the `#` separator (rather than `:`) to denote a non-standard port  
> in its upstream DNS configuration.

#### Step 3: Verify the Integration

First, confirm that Unbound is listening on port 5335:

```bash
sudo ss -tulpn | grep 5335
```

Then test that Pi-hole can successfully reach Unbound by querying directly against port 5335:

```bash
dig example.com @127.0.0.1 -p 5335
```

A successful response confirms that Unbound is reachable and resolving correctly on that  
port. You can also check the Pi-hole query log in the admin interface to confirm that  
queries are being forwarded and resolved rather than blocked or failing.

Finally, run the **dnsleaktest.com Extended Test** as described in the Verification section  
of this guide to confirm that your ISP's DNS servers no longer appear in the results, and  
that only your configured upstream resolvers (e.g. Cloudflare or Quad9) are visible.