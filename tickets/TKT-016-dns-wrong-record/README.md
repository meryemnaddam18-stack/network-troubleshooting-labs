# TKT-016: Company Website Down for Everyone, Web Team Says the Server Is Fine

| Field | Value |
|-------|-------|
| **Reported by** | Office manager |
| **Opened** | 9:05 AM |
| **Priority** | High |
| **Affected** | Everyone resolving `www.lab.local` through the DNS server |
| **Layer** | 7 – Application (DNS record) |
| **Status** | ✅ Resolved |

> 🔒 **Blind troubleshooting exercise.** I did not know the fault in advance. It was
> run as an interview-style simulation: I asked for commands and questioned the users,
> and diagnosed the fault only from what I received. This write-up records my real
> path, including wrong turns. It was then reproduced in Packet Tracer for the lab
> files and screenshots.

## Ticket Summary

**Work log**

1. Checked PC1's IP configuration and R1's LAN and WAN interfaces: all correct and error-free.
2. Ran `tracert www.lab.local`: the name resolved to **198.51.100.20**, and ISP-R reported destination unreachable.
3. Checked ISP-R's interfaces and the server's IP configuration: the server is actually at **198.51.100.10**.
4. Noticed the mismatch between the resolved IP (`.20`) and the real server IP (`.10`). Since everyone was affected, suspected the DNS server's record rather than a local cache.
5. `nslookup` confirmed the DNS server itself returns `.20`. The record had been re-created with a typo during a DNS cleanup the day before.
6. Corrected the A record, flushed client DNS caches, and verified the site loads.

**Closure note to user**
> "The website's address in our DNS server was entered incorrectly during maintenance
> yesterday, so computers were sent to the wrong place. It has been corrected and the
> website is working again for everyone."

## 1. Reported Issue

> "The company website (www.lab.local) stopped working this morning for everyone. I called the web team and they say the server is running fine and they can open the site on their side. So it must be our network?"

## 2. Initial Observations

- Everyone is affected, which points to a shared component.
- The web team reports the server is up and the site works "on their side", so the
  server may be fine and the problem may be in **how clients reach it**.

## 3. Troubleshooting Steps

| # | Action / Command | Result | Conclusion |
|---|------------------|--------|------------|
| 1 | `ipconfig /all` on PC1 | `192.168.1.11/24`, gateway `192.168.1.1`, DNS `198.51.100.10` | Client settings are correct |
| 2 | `show interfaces g0/0` and `g0/1` on R1 | Both up/up, full duplex, 0 errors | Router links are healthy |
| 3 | `tracert www.lab.local` | `Tracing route to 198.51.100.20` … hop 3: `203.0.113.1 reports: Destination host unreachable` | The name resolves to `.20`, and nothing answers there |
| 4 | `show interfaces g0/0` / `g0/1` on ISP-R | Both up/up, 0 errors | ISP links are healthy |
| 5 | `show ip dhcp pool LAN` on ISP-R | No output | ❗ Wrong device: the DHCP pool is on R1, and DHCP wasn't relevant here |
| 6 | `ipconfig /all` on Server | IPv4 `198.51.100.10` | ❗ **The server is at `.10`, but the name resolves to `.20`.** I missed this in step 3 at first, because I didn't read the tracert's first line closely |
| 7 | Hypothesis: wrong DNS mapping, either PC1's cache or the DNS server's record | Everyone is affected | More likely the **source**: the DNS server's record |
| 8 | `nslookup www.lab.local` | Server `198.51.100.10` answers `198.51.100.20` | **The DNS server itself has the wrong A record** |
| 9 | Asked the web team about changes | Record re-created during a DNS cleanup the day before, with a typo (`.20` instead of `.10`) | Explains the timing |

**PC1 – `tracert www.lab.local`:**

```
<!-- Paste your Packet Tracer output here -->
```

**Server – `ipconfig`:**

```
<!-- Paste your Packet Tracer output here -->
```

**PC1 – `nslookup www.lab.local`:**

```
<!-- Paste your Packet Tracer output here -->
Server: [198.51.100.10]
Address:  198.51.100.10

Name:   www.lab.local
Address:  198.51.100.20
```

**Screenshots:**

*PC1 – `tracert` resolves `www.lab.local` to `198.51.100.20` and fails:*
![Symptom](screenshots/01-symptom.png)

*Server IP `198.51.100.10` vs `nslookup` answer `198.51.100.20`, and the wrong A record in the DNS service:*
![Diagnosis](screenshots/02-diagnosis.png)

## 4. Root Cause

During a DNS cleanup the previous day, the A record for `www.lab.local` was deleted and
re-created on the DNS server with a typo: `198.51.100.20` instead of `198.51.100.10`.
Every client that looked up the name received the wrong address and sent its traffic
to an IP where no device exists. The web server itself was working the whole time.

**Why the web team could still open the site:** typing a name always triggers a DNS
lookup, even on the same network. They were most likely opening the site by IP, from
the server itself, through a hosts file or different DNS server, or with an older
correct answer still cached.

## 5. Resolution

1. Corrected the A record on the DNS server: `www.lab.local → 198.51.100.10`.
2. Cleared the wrong cached answer on clients: `ipconfig /flushdns` (otherwise clients
   keep the cached answer until its TTL expires).

Flushing the client cache alone would **not** fix it: clients would simply ask the DNS
server again and get the same wrong answer.

## 6. Verification

| Test | Result |
|------|--------|
| `nslookup www.lab.local` | Returns `198.51.100.10` ✅ |
| `ping www.lab.local` | Replies from `198.51.100.10` ✅ |
| `tracert www.lab.local` | Completes to `198.51.100.10` ✅ |
| Browser → `http://www.lab.local` | Page loads ✅ |

*DNS record corrected, `nslookup` returns `.10`, and the site loads:*
![Verification](screenshots/03-verification.png)

## 7. Lessons Learned

- **Read the first line of `tracert`.** `Tracing route to 198.51.100.20` already showed
  the wrong IP. I only noticed it after checking several healthy devices.
- **Compare what the name resolves to with where the server really is.** A mismatch
  points straight to DNS.
- **"Everyone is affected" points to the source.** A local cache affects one PC; a bad
  record on the DNS server affects every client.
- **`nslookup` asks the DNS server directly**, which separates a server problem from a
  stale client cache.
- **Fix the source first, then the caches.** Correct the record, then flush clients.
- **Different from [TKT-009](../TKT-009-dns-failure/):** there, clients asked the
  *wrong DNS server*; here, they asked the *right* server, which gave the *wrong answer*.
- **"It works for me" usually means a different path.** Always ask *how* the other team
  is testing (by IP? from the server? different DNS?).
- **Change management:** a DNS record was re-created without verifying it afterwards.
  A quick `nslookup` after the change would have caught the typo.

## Lab Setup (to reproduce)

In the base lab, on the **Server** → **Services** → **DNS**:

1. Select the existing record `www.lab.local` (A Record, `198.51.100.10`).
2. Change the address to `198.51.100.20` and save it, or remove the record and add it
   again with `198.51.100.20`.
3. Keep DNS **On**.

## Files

- [`lab-broken.pkt`](lab-broken.pkt) – lab with the A record pointing to `198.51.100.20`
- [`lab-fixed.pkt`](lab-fixed.pkt) – lab with the corrected A record
- [`screenshots/`](screenshots/) – symptom, diagnosis and verification evidence
