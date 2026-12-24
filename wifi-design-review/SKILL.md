---
name: wifi-design-review
description: Plans and reviews enterprise Wi-Fi designs from floor plans, requirements and controller or AP exports - channel plan for 2.4, 5 and 6 GHz, channel widths vs density, transmit power balance, co-channel overlap, SSID count, minimum data rates, roaming (802.11k/v/r), WPA3/WPA2-Enterprise with PMF, guest isolation and VLAN mapping - and flags where a predictive or on-site survey is required. Use when a network engineer says "review my Wi-Fi design", "channel plan", "AP placement", "wireless for voice", "6 GHz design", or shares a controller export or AP list.
---

# Wi-Fi design review

Use for enterprise WLAN planning or review. Coverage and capacity depend on the building: a review of exports and plans cannot replace an RF survey, and this skill says where one is needed rather than guessing.

## Inputs (ask for anything missing)

- Floor plans with scale, wall materials where known, and coverage areas (including outdoor, stairwells, lifts if needed).
- Requirements: user and device counts per area, device types (laptops, phones, scanners, IoT, medical devices; their Wi-Fi generation and bands supported), applications (voice/VoWiFi, video, RTLS, guest), and peak concurrency.
- Regulatory domain / country (channels and power differ by domain, e.g. FCC, ETSI, and per-country 6 GHz rules).
- AP list or controller export: AP model, location, band, channel, width, transmit power, SSIDs per radio, data rates, security, VLANs. Vendor and controller version.

## Steps

1. **Requirements table**: per area, devices, concurrency, applications, and the design target. Common targets (vendor and industry design guides, e.g. voice guides from Cisco, Aruba, Vocera/Stryker): voice: primary signal of -67 dBm or better with SNR 25 dB or more and a second AP at -67 dBm or better for roaming; general data: -70 dBm or better with SNR 20 dB; check the specific device vendor's requirements where they publish them.
2. **Channel plan**
   - 2.4 GHz: only non-overlapping 20 MHz channels (1, 6, 11 in FCC; 1, 5, 9, 13 is possible in ETSI where all clients support it). Disable 2.4 GHz on some APs in dense layouts to limit co-channel interference; never 40 MHz in 2.4 GHz.
   - 5 GHz: 20 MHz in high density (auditoriums, lecture halls), 40 MHz in typical offices, 80 MHz only with few APs and many channels. Note DFS channels: usable, but check client support and radar events in the area.
   - 6 GHz (Wi-Fi 6E/7): wider channels (80 MHz, sometimes 160 MHz) are practical where the domain allows many channels; check the country's allowed band and power class (low power indoor vs standard power with AFC).
   - From the AP list, flag same-channel APs that are physically adjacent and channel plans that reuse a channel too close.
3. **Transmit power**
   - Balance AP power with client capability: very high AP power creates one-way links (client can hear the AP but not reply). 5 GHz around client levels (often 11-17 dBm EIRP, check client specs); 2.4 GHz typically 3-6 dB below 5 GHz on the same AP so cells match.
   - Flag APs at maximum power (often a sign of a coverage hole or RRM fighting) and big power differences between neighbours.
4. **SSIDs and rates**
   - SSIDs per radio: keep to about 3-4; each SSID sends beacons at the lowest basic rate and uses airtime.
   - Minimum (basic) data rate: disable 802.11b rates (1, 2, 5.5, 11 Mbps); a 12 or 24 Mbps minimum in dense areas, if all clients support it.
   - Band steering toward 5/6 GHz for dual-band clients; check IoT devices that are 2.4 GHz only.
5. **Roaming**: 802.11k (neighbour reports), 802.11v (BSS transition) and 802.11r (Fast BSS Transition) for voice; check that legacy clients tolerate 11r (use mixed/adaptive mode if not). Same SSID and security across the roaming domain; consistent VLAN or a mobility domain/tunnel.
6. **Security**
   - Corporate: WPA3-Enterprise (or WPA2/WPA3-Enterprise transition) with 802.1X/EAP-TLS preferred; server certificate validation configured on clients.
   - PMF (802.11w): required with WPA3; 6 GHz requires WPA3 (or Enhanced Open/OWE) and PMF, so WPA2-only SSIDs will not appear on 6 GHz.
   - Guest: separate SSID and VLAN, client isolation, captive portal or OWE, firewalled from internal networks, rate limiting.
   - IoT: separate SSID with WPA2/WPA3-Personal (ideally per-device keys where the vendor supports them, e.g. MPSK/iPSK/DPSK) and its own VLAN.
7. **Survey needs**: flag every area where coverage cannot be judged from the inputs: no wall attenuation data, unusual construction (concrete, metal, glass, warehouses with racking), high ceilings, outdoor, critical applications (voice, medical, RTLS). Recommend a predictive survey (e.g. with Ekahau AI Pro or Hamina) for new designs and an on-site validation survey (passive and active) after install. Never assert coverage figures without survey data.

## Output

```
Site: <name>  Regulatory domain: <...>  Vendor/controller: <...>  APs: <n>

Requirements:
| Area | Devices | Concurrency | Apps | Target (signal/SNR/secondary) |

Findings:
| Severity | Area/AP | Finding | Recommendation |

Proposed channel and power plan:
| AP | Location | 2.4 GHz ch/power (or off) | 5 GHz ch/width/power | 6 GHz ch/width/power |

SSID plan: | SSID | Bands | Security | PMF | VLAN | Min rate | Roaming (k/v/r) |

Survey checklist: predictive survey areas; validation survey (passive + active, target device types, -67/-70 dBm and SNR checks, roaming tests with voice calls); spectrum analysis for non-Wi-Fi interference.
```

## Common pitfalls

- Designing for coverage only, when the real limit is airtime capacity in dense areas.
- Wide channels everywhere, causing co-channel contention.
- Leaving low legacy rates enabled, so slow clients and beacons consume airtime.
- Enabling 802.11r without checking older scanners or medical devices, which then fail to join.
- Assuming 6 GHz serves all clients: only Wi-Fi 6E/7 devices can use it.
