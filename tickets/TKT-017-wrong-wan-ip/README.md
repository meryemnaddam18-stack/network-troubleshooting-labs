# TKT-017: Nobody in the Office Has Internet This Morning

| Field | Value |
|-------|-------|
| **Reported by** | Office manager |
| **Opened** | 8:20 AM |
| **Priority** | Critical |
| **Affected** | Entire site |
| **Layer** | 3 – Network (wrong WAN IP address, default route inactive) |
| **Status** | ✅ Resolved |

> 🔒 **Blind troubleshooting exercise.** I did not know the fault in advance. It was
> run as an interview-style simulation: I asked for commands and questioned the users,
> and diagnosed the fault only from what I received. This write-up records my real
> path, including wrong turns. It was then reproduced in Packet Tracer for the lab
> files and screenshots.

## Ticket Summary

**Work log**

1. Since all users were affected, went straight to R1: interfaces up, DHCP leasing normally.
2. Compared R1's interface addresses with the topology: the WAN interface had **203.0.113.6** instead of **203.0.113.2**.
3. `show ip route` showed no default route and "Gateway of last resort is not set", although the route was still in the running config.
4. Corrected the WAN IP. The default route reappeared automatically and internet access was restored.
5. The IT team confirmed R1's configuration had been restored from an old backup the previous night.

**Closure note to user**
> "The office router was restored from an old configuration last night, which had the
> wrong internet-side address. It has been corrected and internet access is back for
> everyone."

## 1. Reported Issue

> "Nobody in the office has internet this morning. It was fine when we left last night."

## 2. Initial Observations

- **Everyone** is affected, so the cause is shared: R1, the WAN link, or beyond.
- It worked the previous evening, so an **overnight change** is a strong suspect.

## 3. Troubleshooting Steps

| # | Action / Command | Result | Conclusion |
|---|------------------|--------|------------|
| 1 | `show ip interface brief` on R1 | G0/0 `192.168.1.1` up/up; G0/1 **`203.0.113.6`** up/up | Interfaces are up, but the WAN address looks wrong |
| 2 | `show ip dhcp binding` and `show ip dhcp pool LAN` on R1 | Both PCs leased addresses this morning | DHCP and the LAN side are working |
| 3 | Compared with the topology table | G0/1 should be `203.0.113.2/30` | **Wrong WAN IP on R1** |
| 4 | Subnet check | `203.0.113.6/30` is in `203.0.113.4/30` (hosts `.5–.6`); ISP-R `.1` is in `203.0.113.0/30` | R1 and ISP-R are on **different subnets** and can't communicate |
| 5 | `show ip route` on R1 | Connected `203.0.113.4/30`; **no `S*` route**; "Gateway of last resort is not set" | The default route is inactive |
| 6 | `show running-config \| include ip route` | `ip route 0.0.0.0 0.0.0.0 203.0.113.1` still configured | ❗ The route exists in the config but isn't installed: its next hop is no longer on any connected network |
| 7 | Asked the IT team about changes | R1's config was restored from an old backup the previous night | Explains the wrong address |

**My wrong turns:**
- I skipped the client-side triage and went straight to the router. That was reasonable
  here because everyone was affected, but I didn't use the checklist.
- I first explained the problem as "traffic to `.2` doesn't recognise `.6`". The real
  impact was larger: the two routers were on different subnets, so the default route
  became unusable.
- My first fix put the gateway on the interface command
  (`ip address 203.0.113.2 255.255.255.252 203.0.113.1`), which is invalid syntax.
  `ip address` takes only the IP and mask.

**R1 – `show ip interface brief`:**

```
<!-- Paste your Packet Tracer output here -->
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.1.1     YES manual up                    up
GigabitEthernet0/1     203.0.113.6     YES manual up                    up
```

**R1 – `show ip route`:**

```
<!-- Paste your Packet Tracer output here -->
Gateway of last resort is not set

C       192.168.1.0/24 is directly connected, GigabitEthernet0/0
L       192.168.1.1/32 is directly connected, GigabitEthernet0/0
C       203.0.113.4/30 is directly connected, GigabitEthernet0/1
L       203.0.113.6/32 is directly connected, GigabitEthernet0/1
```

**R1 – `show running-config | include ip route`:**

```
<!-- Paste your Packet Tracer output here -->
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

**Screenshots:**

*R1 – WAN interface with the wrong address `203.0.113.6`:*
![Symptom](screenshots/01-symptom.png)

*R1 – no default route in the routing table, although it is still in the running config:*
![Diagnosis](screenshots/02-diagnosis.png)

## 4. Root Cause

R1's configuration was restored from an outdated backup the previous night. The backup
set the WAN interface G0/1 to `203.0.113.6/30` instead of `203.0.113.2/30`.

This placed R1 in the subnet `203.0.113.4/30`, while ISP-R remained at `203.0.113.1` in
`203.0.113.0/30`. The two routers could no longer communicate. In addition, the static
default route `ip route 0.0.0.0 0.0.0.0 203.0.113.1` could not be installed, because its
next hop was not on any connected network. With no default route, all internet traffic
from the office was dropped.

## 5. Resolution

```
conf t
interface g0/1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
end
write memory
```

No change to the static route was needed: it was installed automatically once its next
hop was reachable again.

## 6. Verification

| Test | Result |
|------|--------|
| `show ip interface brief` on R1 | G0/1 = `203.0.113.2` up/up ✅ |
| `show ip route` on R1 | `S* 0.0.0.0/0 [1/0] via 203.0.113.1`; gateway of last resort set ✅ |
| `ping 203.0.113.1` from R1 | Successful ✅ |
| `ping 198.51.100.10` from PC1 and PC2 | Successful ✅ |
| Browser → `http://www.lab.local` | Page loads ✅ |

*WAN IP corrected, default route back, PC1 reaches the server:*
![Verification](screenshots/03-verification.png)

## 7. Lessons Learned

- **Compare outputs with the documentation.** Checking R1's addresses against the
  topology table found the fault in one step. "Up/up" doesn't mean "correct".
- **Both ends of a link must be in the same subnet.** With a /30, only `.1` and `.2` are
  usable in `203.0.113.0/30`; `.6` belongs to a different subnet.
- **A static route in the config isn't always active.** IOS installs a static route only
  if its next hop is reachable. `show running-config` looked fine; `show ip route` showed
  the real state.
- **Different from [TKT-008](../TKT-008-missing-route/):** there the default route was
  deleted; here it was configured but inactive because of the wrong interface address.
- **Think about the full impact of a change.** A wrong interface IP affects routing too.
- **Check syntax:** `show ip route` (no `brief`); `ip address` takes only the IP and mask.
- **Prevention:** keep configuration backups current and verify them after a restore,
  comparing interfaces and routing tables against the baseline.

## Lab Setup (to reproduce)

Fault introduced on R1 in the base lab:

```
conf t
interface g0/1
 ip address 203.0.113.6 255.255.255.252
end
```

## Files

- [`lab-broken.pkt`](lab-broken.pkt) – lab with R1's WAN IP set to `203.0.113.6`
- [`lab-fixed.pkt`](lab-fixed.pkt) – lab after the fix
- [`screenshots/`](screenshots/) – symptom, diagnosis and verification evidence
