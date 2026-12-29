# TKT-018: Whole Office Lost Internet, Including Our Own Website

| Field | Value |
|-------|-------|
| **Reported by** | Office manager |
| **Opened** | 1:10 PM |
| **Priority** | Critical |
| **Affected** | Entire site |
| **Layer** | 1–3 – Provider side (interface down on the ISP router) |
| **Status** | ✅ Resolved (escalated to ISP) |

> 🔒 **Blind troubleshooting exercise.** I did not know the fault in advance. It was
> run as an interview-style simulation: I asked for commands and questioned the users,
> and diagnosed the fault only from what I received. This write-up records my real
> path, including wrong turns. It was then reproduced in Packet Tracer for the lab
> files and screenshots.
>
> **Constraint:** ISP-R and the Server belong to the internet provider. I had no access
> to them, only to PC1, PC2, SW1 and R1.

## Ticket Summary

**Work log**

1. Ran the triage from PC1: correct IP configuration, gateway reachable.
2. `tracert` to the server's IP stopped at the ISP router, which reported "Destination host unreachable". Name lookups failed too.
3. Checked R1: interfaces up with correct IPs, default route installed. From R1, the ISP router answered but the server was unreachable (`UUUUU`).
4. Concluded the fault was on the provider's side and escalated to the ISP with the test evidence.
5. The ISP found an interface shut down by mistake during maintenance and re-enabled it. Verified full connectivity.

**Closure note to user**
> "The outage was caused by a mistake during our internet provider's maintenance. We
> reported it with test results, they fixed it on their side, and everything is working again."

## 1. Reported Issue

> "The internet just went down for the whole office about 15 minutes ago. Nothing loads, not even our own website."

## 2. Initial Observations

- **Everyone** is affected and the outage started suddenly, so the cause is shared.
- Our website is hosted by the provider, so it is outside our network too.

## 3. Troubleshooting Steps

| # | Action / Command | Result | Conclusion |
|---|------------------|--------|------------|
| 1 | `ipconfig /all` on PC1 | `192.168.1.11/24`, gateway `192.168.1.1`, DNS `198.51.100.10`, link-local present | Client configuration is correct |
| 2 | `ping 192.168.1.1` | Successful | LAN and gateway work |
| 3 | `tracert 198.51.100.10` | Hop 1 `192.168.1.1`, hop 2 `203.0.113.1`, then **`203.0.113.1 reports: Destination host unreachable`** | Traffic leaves our network; the **ISP router** says it can't reach the server |
| 4 | `ping www.lab.local` | Could not find host | DNS fails, but the DNS server (`198.51.100.10`) sits behind the same break, so this is a **consequence, not the cause** |
| 5 | `show ip route` on R1 | `S* 0.0.0.0/0 via 203.0.113.1`, gateway of last resort set | Our routing is correct |
| 6 | `show ip interface brief` on R1 | G0/0 `192.168.1.1` and G0/1 `203.0.113.2`, both up/up | Our router interfaces are correct |
| 7 | `ping 203.0.113.1` from R1 | `!!!!!` (100%) | Our link to the ISP works |
| 8 | `ping 198.51.100.10` from R1 | `UUUUU` (0%) | The ISP router returns "unreachable" for the hosting network |
| 9 | Escalated to the ISP with evidence | ISP found an interface shut down by mistake during maintenance | **Root cause confirmed by the provider** |

**My wrong turns:**
- I first ran the triage commands (`ipconfig /all`, `ping`, `tracert`) on **R1**. They are
  PC commands; Cisco IOS doesn't have `ipconfig`. Triage runs from a user's PC.
- I typed `we.lab.local` instead of `www.lab.local`, which made the first name test
  meaningless.
- I typed `show ip route brief`; the correct command is `show ip route`.
- I asked for help writing the escalation message. The version below is the one that
  was sent; next time I'll draft it myself first.

**PC1 – `tracert 198.51.100.10`:**

```
<!-- Paste your Packet Tracer output here -->
```

**R1 – pings to the ISP router and the server:**

```
<!-- Paste your Packet Tracer output here -->
R1#ping 203.0.113.1
!!!!!
Success rate is 100 percent (5/5)

R1#ping 198.51.100.10
UUUUU
Success rate is 0 percent (0/5)
```

**Screenshots:**

*PC1 – gateway reachable, `tracert` stopped by the ISP router:*
![Symptom](screenshots/01-symptom.png)

*R1 – healthy interfaces and default route; ISP router reachable but server unreachable:*
![Diagnosis](screenshots/02-diagnosis.png)

## 4. Escalation to the ISP

```
Subject: URGENT – Office internet outage since 12:55 – Circuit 203.0.113.0/30

Hello,

Since approximately 12:55 today, our office has no access to any external
destination, including our website hosted with you (198.51.100.10).

Tests performed:
- Our LAN, router (R1) and WAN interface (203.0.113.2/30) are up, with no errors.
- Our default route to your router (203.0.113.1) is installed.
- From our router: ping 203.0.113.1 = 100% success.
- From our router: ping 198.51.100.10 = 0%, "UUUUU" (unreachable).
- From a client: tracert 198.51.100.10 stops at hop 2 with
  "203.0.113.1 reports: Destination host unreachable."

Conclusion: traffic reaches your router, but your router reports it cannot
reach the 198.51.100.0/24 network. The issue appears to be on your side.

Please investigate and provide an ETA. Contact: Meryem, IT.

Ticket ref: TKT-018
```

## 5. Root Cause

During maintenance, the provider's technician shut down the wrong interface on ISP-R:
G0/1, the interface facing the hosting network (`198.51.100.0/24`). ISP-R lost its
connected route to that network and returned "destination unreachable" for all traffic
to it. Our website and the DNS server are both in that network, so name resolution
failed as well.

## 6. Resolution

Escalated to the ISP with evidence. The provider re-enabled ISP-R G0/1.
No changes were needed on our equipment.

## 7. Verification

| Test | Result |
|------|--------|
| `ping 198.51.100.10` from R1 | `!!!!!` (100%) ✅ |
| `tracert www.lab.local` from PC1 | `192.168.1.1` → `203.0.113.1` → `198.51.100.10` ✅ |
| `nslookup www.lab.local` | Resolves to `198.51.100.10` ✅ |
| Browser → `http://www.lab.local` | Page loads ✅ |

*Connectivity restored after the ISP's fix:*
![Verification](screenshots/03-verification.png)

## 8. Lessons Learned

- **Triage first, from a PC.** Four quick tests showed that the LAN worked and the
  failure was beyond our gateway.
- **Read who reports the error.** "203.0.113.1 reports: Destination host unreachable"
  meant the ISP's router had no path to the destination.
- **Separate causes from consequences.** DNS failed only because the DNS server was
  behind the same break.
- **Prove your own side before escalating.** Testing from R1 (ISP router reachable,
  server unreachable) showed that our LAN, router and WAN link were all fine.
- **Not every ticket is fixed by you.** When the fault is outside your network, the
  right action is a clear escalation with evidence: timing, scope, tests, where it
  fails, and a clear request.
- **Reading Cisco ping output:** `!` = reply, `.` = timeout, `U` = a router reported the
  destination unreachable.

## Lab Setup (to reproduce)

Fault introduced on ISP-R in the base lab (playing the provider's role):

```
conf t
interface g0/1
 shutdown
end
```

To fix (as the provider): `no shutdown` on ISP-R G0/1.

## Files

- [`lab-broken.pkt`](lab-broken.pkt) – lab with ISP-R G0/1 shut down
- [`lab-fixed.pkt`](lab-fixed.pkt) – lab after the provider's fix
- [`screenshots/`](screenshots/) – symptom, diagnosis and verification evidence
