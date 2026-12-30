# SMB Multichannel Leak and Private-Range Egress Filtering

Outbound SMB traffic to private addresses was leaving the WAN every 10 minutes. This write-up traces it to its source and adds a firewall control for the whole class of leak.

**Environment:** self-hosted lab · OPNsense · TrueNAS SCALE (Docker-based apps) · Windows client · an internal router between the client and OPNsense

**Status:** resolved 2026-11-16, with a follow-up fix on 2026-11-17

## Summary

TrueNAS had SMB Multichannel enabled and was listening on every interface. It advertised its internal Docker bridge addresses to a Windows client, which cached and probed them. Nothing on the local network had those addresses, so the probes followed the default route out of the WAN.

Restarting the SMB service cleared the cached list. A new OPNsense rule blocks and logs private destinations leaving the WAN.

## Data path

```
Windows client ─► internal router ─► OPNsense ─► upstream
   TTL 128            hop 1         hop 2: TTL 126
      ▲
      │ SMB session (Multichannel)
TrueNAS: advertised LAN address + Docker bridges 172.16.x.1
```

## Investigation

| # | Question | Evidence | Conclusion |
|---|---|---|---|
| 1 | Is the firewall creating the traffic? | Packets had TTL 126. Windows starts at 128 and each routing hop subtracts one | No: a Windows host two hops away |
| 2 | Which application? | Connections belonged to PID 4 (System), where the kernel SMB client runs | SMB client, not an app |
| 3 | Why 172.16.x.1? | These were TrueNAS's Docker bridge gateways. Multichannel tells clients which interfaces the server has | TrueNAS advertised internal-only addresses |
| 4 | Why every 10 minutes? | The interval matched the SMB client re-checking advertised interfaces | Client-side probing |
| 5 | Why did it leave the WAN? | It matched OPNsense's default rule "let out anything from firewall host itself", which also passes forwarded traffic | No egress filtering for private destinations |
| 6 | Did the source fix work without the firewall rule? | After the restart, the block rule logged no further hits | Yes |

## Fix

1. **TrueNAS:** disabled Multichannel, restarted SMB to reset the client session, then enabled it again. The probes didn't return.
2. **OPNsense:** created an alias for `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`, and a floating rule on the WAN, direction out, that blocks and logs traffic to it.
3. **Exception:** a pass rule above the block keeps the upstream gateway reachable for management, because it uses a private address.

| Alternative | Decision |
|---|---|
| Disable Multichannel permanently | Rejected: loses its throughput and failover benefits |
| Bind SMB to the LAN interface only | Fallback if the probes return |

## Follow-up: the rule only covered TCP

After the rule was widened to all ports, its protocol was still TCP. A stale DNS entry on a downstream router sent UDP/53 to a retired subnet, and it passed.

The original test used `Test-NetConnection`, which only tests TCP. The rule now covers TCP and UDP. Restoring the stale setting temporarily confirmed that the traffic was blocked and logged.

## Verification

| Test | Result |
|---|---|
| `Test-NetConnection -ComputerName 172.16.0.1 -Port 445` is blocked and logged | Pass |
| No new probes for 30+ minutes with Multichannel enabled | Pass |
| Normal SMB file access | Pass |
| WAN gateway stays online with the block rule active | Pass |
| UDP/53 to a retired private subnet is blocked and logged | Pass, after the protocol fix |

## Why it mattered

- Windows can try to authenticate automatically to an SMB server. If something upstream had answered, credentials could have been exposed. Only connection attempts were seen, with no responses.
- Private addresses shouldn't leave the network.
- Unexplained background traffic hides real problems.

## Lessons

- Don't rely on a firewall rule's label. Confirm the source with evidence such as TTL and process ID.
- Fix the cause, and add a control that catches the whole class of problem.
- Test with the same protocol as the real traffic.

## Limitations

It isn't confirmed whether TrueNAS would advertise the bridge addresses again on a fresh session. The egress rule covers that case.
