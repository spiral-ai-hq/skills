---
name: bgp-policy-review
description: Reviews BGP routing policy changes before they go live - route-maps, Junos policy-statements, IOS XR route-policies, prefix-lists, communities and AS-path filters - listing terms in evaluation order, catching implicit-deny and default-action surprises, missing le/ge bounds, unreachable terms, missing bogon / own-prefix / default-route filters and max-prefix, and export leaks, optionally diffing routes per neighbor with Batfish. Use when a network engineer says "review this BGP policy", "route-map change", "prefix-list review", "will this leak routes", "check import/export policy", or "Batfish compare".
---

# BGP policy review

Use before applying a change to BGP import or export policy. Best practices referenced: RFC 7454 (BGP Operations and Security), RFC 8212 (default eBGP route propagation behaviour without policies), RFC 6811 (RPKI origin validation), RFC 6890 (special-purpose address registries), RFC 6996 / RFC 7607 (private and AS 0 ASNs), and MANRS actions for network operators.

## Inputs (ask for anything missing)

- Vendor and OS (Cisco IOS/IOS XE, IOS XR, NX-OS, Arista EOS, Juniper Junos, Nokia SR OS, FRR, BIRD) and version.
- Current and candidate policy text, and the BGP neighbor configuration that applies them (which policy on which neighbor, in which direction).
- Neighbor roles: customer, peer, transit/upstream, internal (iBGP, route reflector). Your ASN and your own prefixes (and those of customers you announce).
- Batfish snapshots of current and candidate configs, if available.

## Steps

1. **Parse and order.** For each policy, list every term/sequence in evaluation order: match conditions, actions (permit/deny, accept/reject, set attributes), and flow control (Junos `next term`/`next policy`, route-map `continue`). Write the effective default at the end:
   - IOS/IOS XE, NX-OS, EOS route-maps and prefix-lists: implicit deny at the end.
   - Junos: a route not accepted or rejected by any term falls through to the next policy in the chain, then to the protocol default (BGP import default: accept; BGP export default: advertise active BGP routes). A missing final `then reject` in an eBGP export policy can leak routes.
   - IOS XR: `drop` at the end of a route-policy unless `pass`/`done`; eBGP sessions without policy neither send nor accept routes (RFC 8212 behaviour). Check what the other vendors in use do for eBGP without policy in the installed version.
2. **Prefix-list correctness**
   - `le`/`ge` bounds: `10.0.0.0/8` alone matches only the /8; `10.0.0.0/8 le 24` matches more-specifics. Flag customer lists without bounds when the customer announces more-specifics, and lists with `le 32` that allow too-specific routes.
   - Overlapping entries where an earlier entry shadows a later one (unreachable entries), and duplicate sequence numbers.
   - IPv4 and IPv6 handled separately (separate lists and policies).
3. **Import policy checks** (customer, peer, transit):
   - Reject bogons: RFC 6890 special-purpose and unallocated space (e.g. 0.0.0.0/8, 10.0.0.0/8, 100.64.0.0/10, 127.0.0.0/8, 169.254.0.0/16, 172.16.0.0/12, 192.0.2.0/24, 192.168.0.0/16, 198.18.0.0/15, 198.51.100.0/24, 203.0.113.0/24, 224.0.0.0/3; IPv6 ::/8, fc00::/7, fe80::/10, 2001:db8::/32, ff00::/8 and outside 2000::/3). Team Cymru publishes a maintained bogon list.
   - Reject the default route (0.0.0.0/0, ::/0) unless the session is meant to receive it.
   - Reject your own prefixes and too-specific prefixes (commonly longer than /24 IPv4 and /48 IPv6).
   - Reject AS paths with private ASNs (64512-65534, 4200000000-4294967294), AS 0 and AS 23456 from external peers; for customers, filter to the customer's AS-set / IRR-derived prefix list (e.g. generated with bgpq4).
   - RPKI ROV: drop Invalid routes if the network uses RPKI validators.
   - max-prefix (prefix-limit) set on every external neighbor, with a sensible threshold and restart behaviour.
   - Local preference and communities set as the design says (customer > peer > transit).
4. **Export policy checks**:
   - Only intended prefixes leave each neighbor: to peers and transits, your prefixes and your customers' only; never routes learned from one peer/transit to another (route leak, RFC 7908). Flag any term that permits all or matches only on protocol.
   - Communities: strip internal/informational communities to external neighbors where intended; set action communities correctly (e.g. blackhole RFC 7999 only for the intended prefixes).
   - AS-path prepending and MED changes only where intended.
5. **Batfish (if available)** with pybatfish:
   ```python
   from pybatfish.client.session import Session
   bf = Session(host="localhost")
   bf.set_network("net"); bf.init_snapshot("current/", name="ref"); bf.init_snapshot("candidate/", name="cand")
   bf.q.routes().answer(snapshot="cand", reference_snapshot="ref").frame()          # RIB differences
   bf.q.searchRoutePolicies(nodes="r1", policies="EXPORT-PEER", action="permit").answer(snapshot="cand").frame()
   ```
   Use `testRoutePolicies` with specific test routes (bogon, default, own prefix, customer prefix) to confirm each policy's decision.
6. **Without Batfish**, walk test routes by hand through the candidate policy: a bogon, the default route, your own aggregate, a customer prefix, a peer-learned prefix, and a too-specific; record permit/deny and attributes set.

## Output

```
Vendor/OS: <...>  Policies changed: <names>  Applied on: <neighbors, direction>

Evaluation order (candidate):
| Policy | Seq/term | Match | Action | Note |

Changes per neighbor:
| Neighbor (role) | Direction | Routes added | Routes removed | Attributes changed | Source (Batfish / manual test routes) |

Findings:
| Severity (High/Med/Low) | Policy/term | Finding | Fix |

Rollback config: <exact commands restoring the current policy and neighbor bindings>
```
High: possible route leak, missing filter on an external import, missing final reject/deny where defaults accept, removed max-prefix.
