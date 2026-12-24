---
name: eos-junos-config-review
description: Writes and reviews everyday Arista EOS and Juniper Junos configuration using each OS's own change model - Junos candidate config with show | compare, commit check and commit confirmed; EOS configure sessions with show session-config diffs and commit timer - checks interfaces, VLANs, LACP, BGP and policy references, protects management access, and gives the rollback for each change. Use when a network engineer says "review this Junos change", "Arista config", "EOS configure session", "commit confirmed", "write the config for this VLAN/BGP neighbor", or pastes an EOS or Junos config diff.
---

# Arista EOS / Juniper Junos config review

Use for writing or reviewing a configuration change on Arista EOS or Juniper Junos devices.

## Step 1: detect OS and version

From the config or `show version`:
- Junos: hierarchical braces or `set` statements (`set interfaces ge-0/0/0 unit 0 family inet address ...`), `## Last commit:` header, `version 23.x` line.
- EOS: IOS-like flat config, `! device: <name> (DCS-..., EOS-4.xx.x)` header, interface names like `Ethernet1`, `Port-Channel10`, `Management1`.
Answer for one OS only. If a request mixes them, split the answer by device and never put Junos syntax in an EOS change or the reverse. Ask for the version if absent; some features differ by release.

## Step 2: write the change in the OS's change model

**Junos (candidate configuration):**
```
configure private            # or configure exclusive; avoids mixing others' uncommitted changes
load set terminal            # paste set commands, Ctrl-D
show | compare               # review the diff against the active config
commit check                 # validate syntax and references without activating
commit confirmed 10 comment "CHG-1234 add VLAN 120"   # auto-rollback after 10 minutes unless confirmed
# verify, then within 10 minutes:
commit comment "CHG-1234 confirmed"
```
Rollback: `rollback 1` then `commit` (or let `commit confirmed` expire). `show system commit` lists commits.

**EOS (configure session):**
```
configure checkpoint save pre-CHG-1234        # optional named checkpoint
configure session CHG-1234
  <commands>
  show session-config diffs
  commit timer 00:10:00                        # auto-rollback unless committed again within 10 minutes
# verify, then:
configure session CHG-1234 commit
```
Abort before commit: `configure session CHG-1234 abort`. Rollback after commit: `configure replace checkpoint:pre-CHG-1234` (or `configure replace flash:<saved-config>`). Remember `write memory` (or `copy running-config startup-config`) once confirmed.

For remote changes always use the timed commit (Junos `commit confirmed`, EOS `commit timer`).

## Step 3: review checks

- **References**: every policy, prefix-list, community, route-map, ACL/filter, VRF, BGP peer group or template referenced exists and is spelled the same (Junos: `policy-statement`, `prefix-list`, `community`, `firewall filter`; EOS: `route-map`, `ip prefix-list`, `ip community-list`, `ip access-list`, `peer group`). Flag definitions that are created but not used.
- **Interfaces**: interfaces referenced exist in the hardware/config; MTU consistent on both ends of links and across L2 domains; descriptions present; `shutdown` / `disable` state intended.
- **VLANs and trunks**: VLAN created before use; allowed VLAN list on trunks (EOS `switchport trunk allowed vlan add` vs replacing the list without `add`, a classic outage cause); native VLAN matches both sides; Junos `vlan members` and `interface-mode trunk`.
- **LACP**: both members in the same channel/ae; `mode active` (EOS `channel-group N mode active`; Junos `aggregated-ether-options lacp active`), `chassis aggregated-devices ethernet device-count` large enough on Junos; MLAG (EOS) or MC-LAG/ESI-LAG consistency if used.
- **BGP**: neighbor AS correct; import and export policy present for every eBGP neighbor (Junos applies default policies if none; EOS advertises per its defaults); `maximum-routes` (EOS) / `prefix-limit` (Junos) set for external peers; authentication or TCP-AO if the peer uses it; `update-source`/`local-address` correct; BFD timers match.
- **Routing policy**: order of terms, final term behaviour (Junos policy falls through to the protocol's default action; EOS route-map has an implicit deny).
- **Management plane untouched**: SSH, AAA/TACACS/RADIUS, NTP, SNMP, syslog, management VRF (EOS `vrf MGMT`, Junos `management-instance`), management interface and default route, and control-plane filters (Junos `lo0` filter, EOS `system control-plane` ACL). Any change there is flagged High and needs explicit approval, plus console or out-of-band access ready.

## Severity

- High: loss of management, outage risk (trunk list replaced, wrong interface, policy reference missing so routes are leaked or dropped), no timed commit for a remote change.
- Medium: missing max-prefix, MTU mismatch, missing description of a config element relied upon later.
- Low: style, unused definitions, comments.

## Output

```
Device: <name>  OS: <EOS 4.x / Junos 23.x>  Change: <ticket/summary>

Candidate diff:
<show | compare  or  show session-config diffs  output, or the set/EOS commands>

Findings:
| Severity | Area | Line/stanza | Finding | Fix |

Apply: <exact commands with timed commit>
Verify: <show commands, e.g. show interfaces status / show lacp interface / show bgp summary / show route ...>
Rollback: Junos `rollback 1` + `commit` | EOS `configure replace checkpoint:<name>`
```
