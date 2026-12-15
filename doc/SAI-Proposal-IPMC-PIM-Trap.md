# IP Multicast Hostif Trap Support

## Revision History

| Version | Date | Author | Description |
|---|---|---|---|
| 0.1 | 2026-09-02 | Sandeep Kumar | Initial draft |

---

## Abbreviations

| Term | Definition |
|---|---|
| RPF | Reverse Path Forwarding — ingress interface validation for multicast |
| IPMC | IP Multicast — L3 multicast forwarding in the ASIC pipeline |
| PIM-SM | Protocol Independent Multicast - Sparse Mode (RFC 7761) |
| CoPP | Control Plane Policing — rate-limiting of trapped packets to CPU |
| O-list | Outgoing Interface List — set of egress interfaces for replication |

## References

| Ref | Title | Relevance |
|---|---|---|
| [RFC 7761, Section 4.6](https://www.rfc-editor.org/info/rfc7761/#section-4.6) | PIM-SM: Protocol Specification (Revised), PIM Assert Messages | Assert election on multi-access LANs (use case in Section 5) |
| [IANA Protocol Numbers](https://www.iana.org/assignments/protocol-numbers) | IP protocol 103 = PIM | Match key for PIMV4 / PIMV6 traps |
| SAI `saihostif.h` | Host Interface API | Trap type, packet action, trap group |
| SAI `saiipmc.h` | IPMC entry API | `RPF_GROUP_ID`, `OUTPUT_GROUP_ID` |
| SAI `sairpfgroup.h` | RPF group API | RPF group and RPF interface members |

---

## 1. Overview

This proposal adds:

1. **`SAI_HOSTIF_TRAP_TYPE_IPMC_RPF_FAIL`** — traps multicast **data** packets that
   match an IPMC route but fail the route's RPF interface check (required for
   PIM Assert on multi-access transit LANs).

2. **Two new PIM control-plane trap types, used instead of the existing PIM trap:**

   | Trap | Status | Purpose |
   |---|---|---|
   | **`SAI_HOSTIF_TRAP_TYPE_PIM`** | Existing | IPv4 and IPv6 PIM control traffic in one trap |
   | **`SAI_HOSTIF_TRAP_TYPE_PIMV4`** | New | IPv4 PIM control traffic |
   | **`SAI_HOSTIF_TRAP_TYPE_PIMV6`** | New | IPv6 PIM control traffic |

   Default packet action for all PIM traps is **FORWARD**. NOS may override to
   **TRAP** and bind each trap to its own CPU queue / policer.

**Design principle:**

- PIMV4 is not an alias of PIM.
- Legacy NOS continue to use PIM.
- NOS that need per-family control use PIMV4 and PIMV6 instead of PIM.
- PIM cannot exist with PIMV4 or PIMV6. SAI_HOSTIF_TRAP_TYPE_PIM is not valid when PIMV4 or PIMV6 is created, and PIMV4 and PIMV6 are not valid when PIM is created.

---

## 2. Motivation

### Problem

- **PIM Assert** on multi-access transit LANs requires the control
  plane to detect multicast **data** packets arriving on non-RPF interfaces.
- IPv4 and IPv6 PIM **control** traffic need separate trap types for
  independent CPU queue and policer assignment.

### Impact Without This Feature

| Area | Impact |
|---|---|
| PIM Assert (transit LAN) | Duplicate forwarder goes undetected, causing permanent duplicate traffic on the transit LAN. Applies to PIM-SM and PIM-SSM, not PIM-BiDir. |
| PIM control (per family) | No standard per-family trap types, so NOS cannot apply separate queue or policer control for IPv4 and IPv6 PIM |

---

## 3. Proposed SAI Attribute Changes

### 3.1 New Hostif Trap Type — IPMC RPF Fail

```c
    /**
     * @brief IP multicast packets that fail Reverse Path Forwarding (RPF) check
     * (default packet action is drop)
     */
    SAI_HOSTIF_TRAP_TYPE_IPMC_RPF_FAIL,
```

### 3.2 PIMv4 / PIMv6 Hostif Trap Types

**`PIMV4`** and **`PIMV6`** are new standard traps for per-family PIM control.

| Trap Type | Scope |
|---|---|
| `SAI_HOSTIF_TRAP_TYPE_PIMV4` | IPv4 PIM control traffic |
| `SAI_HOSTIF_TRAP_TYPE_PIMV6` | IPv6 PIM control traffic |

```c
    /**
     * @brief IPv4 PIM control traffic (IP protocol 103)
     *
     * SAI_HOSTIF_TRAP_TYPE_PIM is not valid when this trap is created.
     * (default packet action is forward)
     */
    SAI_HOSTIF_TRAP_TYPE_PIMV4,

    /**
     * @brief IPv6 PIM control traffic (IP protocol 103)
     *
     * SAI_HOSTIF_TRAP_TYPE_PIM is not valid when this trap is created.
     * (default packet action is forward)
     */
    SAI_HOSTIF_TRAP_TYPE_PIMV6,
```

---

## 4. Behavioral Model

### 4.1 IPMC Forwarding Pipeline with RPF Check

```
  Multicast Data Packet (DIP in multicast range)
                 │
          IPMC Route Lookup
                 │
            Route HIT
           (S,G) or (*,G)
                 │
          RPF_GROUP_ID
          configured?
                 │
          ┌──────┴──────┐
          │             │
         Yes            No
          │             │
          ▼             ▼
      RPF Check              Forward
      (ingress RIF is        to O-list
       a member of           (no RPF
       RPF_GRP?)             check)
          │
     ┌────┴────┐
     │         │
    Pass      Fail
     │         │
     ▼         ▼
  Forward   Trap to CPU
  to O-list  (IPMC_RPF_FAIL)
```

Note: O-list is `SAI_IPMC_ENTRY_ATTR_OUTPUT_GROUP_ID`.

---

## 5. Use Case: PIM Assert on Multi-Access Transit LAN

### 5.1 Problem

Two PIM routers on a shared transit LAN both have `(S,G)` forwarding state with
the LAN as egress. Both replicate `(S,G)` onto the LAN, causing
**duplicate multicast traffic** to receivers.

The Assert mechanism that resolves this is defined in
[RFC 7761, Section 4.6](https://www.rfc-editor.org/info/rfc7761/#section-4.6).

### 5.2 Topology

```
Source S
    │
┌───▼───────────┐
│ Upstream PIM  │
│    Router     │
└─┬───────────┬─┘
  │           │
┌─▼─────┐ ┌───▼─────┐
│Router │ │ Router  │
│   A   │ │    B    │
└───┬───┘ └────┬────┘
    └────► LAN ◄────┘
           │
    Hosts (IGMP Join G)
```

### 5.3 Sequence

```
1. Both A and B receive IGMP Join(G) on LAN
2. Both install (S,G) route:
     RPF_GROUP_ID  = RPF group with upstream RIF (toward Source) as member
     OUTPUT_GROUP_ID = IPMC group including LAN
3. Source S sends multicast data → upstream PIM router → both A and B forward onto LAN
4. Router A's replicated copy arrives at Router B on LAN port
5. Router B ASIC: (S,G) match, RPF check → FAIL
     (LAN ≠ upstream RPF interface)
6. IPMC_RPF_FAIL trap → packet delivered to CPU
7. PIM on B: "duplicate forwarder on LAN" → sends PIM Assert
8. Assert election → loser Prunes LAN from (S,G) O-list
9. Duplicate traffic resolved
```

---

## 6. Sample Workflow

This section describes the SAI object usage for the IPMC RPF fail trap and the PIM traps.

Support is discovered through the standard SAI capability query, so no new switch attribute is required.
`sai_query_attribute_enum_values_capability()` on `SAI_HOSTIF_TRAP_ATTR_TRAP_TYPE` returns the trap types the
ASIC implements.

```
    sai_s32_list_t enum_caps;
    std::vector<int32_t> trap_types;

    enum_caps.count = 0;
    enum_caps.list  = NULL;

    /* first call returns SAI_STATUS_BUFFER_OVERFLOW and the required count */
    sai_status_t status = sai_query_attribute_enum_values_capability(gSwitchId,
                                SAI_OBJECT_TYPE_HOSTIF_TRAP,
                                SAI_HOSTIF_TRAP_ATTR_TRAP_TYPE,
                                &enum_caps);
    if (status == SAI_STATUS_BUFFER_OVERFLOW)
    {
        trap_types.resize(enum_caps.count);
        enum_caps.list = trap_types.data();

        status = sai_query_attribute_enum_values_capability(gSwitchId,
                                SAI_OBJECT_TYPE_HOSTIF_TRAP,
                                SAI_HOSTIF_TRAP_ATTR_TRAP_TYPE,
                                &enum_caps);
    }

    bool rpf_fail_supported = std::find(trap_types.begin(), trap_types.end(),
                                        SAI_HOSTIF_TRAP_TYPE_IPMC_RPF_FAIL) != trap_types.end();
    bool pim_supported      = std::find(trap_types.begin(), trap_types.end(),
                                        SAI_HOSTIF_TRAP_TYPE_PIM) != trap_types.end();
    bool pimv4_supported    = std::find(trap_types.begin(), trap_types.end(),
                                        SAI_HOSTIF_TRAP_TYPE_PIMV4) != trap_types.end();
    bool pimv6_supported    = std::find(trap_types.begin(), trap_types.end(),
                                        SAI_HOSTIF_TRAP_TYPE_PIMV6) != trap_types.end();

    if (rpf_fail_supported)
    {
        /* create the IPMC RPF fail trap (6.1) */
    }

    if (pimv4_supported && pimv6_supported)
    {
        /* create the PIMV4 and PIMV6 traps (6.2) */
    }
    else if (pim_supported)
    {
        /* create the legacy PIM trap */
    }
    else
    {
        /* no PIM trap is supported; PIM control packets are not trapped to the CPU */
    }
```

### 6.1 IPMC RPF fail workflow

This workflow uses the topology in 5.2. At Router B, the following objects are created.

  - rpf_trap_grp_oid of type SAI_OBJECT_TYPE_HOSTIF_TRAP_GROUP, with its own CPU queue and policer.

```
    sai_attribute_t attr;
    sai_object_id_t rpf_trap_grp_oid;
    std::vector<sai_attribute_t> trap_grp_attrs;

    attr.id = SAI_HOSTIF_TRAP_GROUP_ATTR_QUEUE;
    attr.value.u32 = rpf_queue;
    trap_grp_attrs.push_back(attr);

    attr.id = SAI_HOSTIF_TRAP_GROUP_ATTR_POLICER;
    attr.value.oid = rpf_policer_oid;
    trap_grp_attrs.push_back(attr);

    status = sai_hostif_api->create_hostif_trap_group(&rpf_trap_grp_oid,
                                gSwitchId,
                                static_cast<uint32_t>(trap_grp_attrs.size()),
                                trap_grp_attrs.data());
```

  - rpf_trap_oid of type SAI_OBJECT_TYPE_HOSTIF_TRAP for SAI_HOSTIF_TRAP_TYPE_IPMC_RPF_FAIL.

```
    sai_object_id_t rpf_trap_oid;
    std::vector<sai_attribute_t> trap_attrs;

    attr.id = SAI_HOSTIF_TRAP_ATTR_TRAP_TYPE;
    attr.value.s32 = SAI_HOSTIF_TRAP_TYPE_IPMC_RPF_FAIL;
    trap_attrs.push_back(attr);

    attr.id = SAI_HOSTIF_TRAP_ATTR_PACKET_ACTION;
    attr.value.s32 = SAI_PACKET_ACTION_TRAP;
    trap_attrs.push_back(attr);

    attr.id = SAI_HOSTIF_TRAP_ATTR_TRAP_GROUP;
    attr.value.oid = rpf_trap_grp_oid;
    trap_attrs.push_back(attr);

    status = sai_hostif_api->create_hostif_trap(&rpf_trap_oid,
                                gSwitchId,
                                static_cast<uint32_t>(trap_attrs.size()),
                                trap_attrs.data());
```

The (S,G) IPMC entry is programmed with SAI_IPMC_ENTRY_ATTR_RPF_GROUP_ID set to an RPF group whose member
is the upstream RIF (toward Source S). When Router A's copy of (S,G) arrives on the LAN RIF, the RPF check fails and the packet is trapped
to the CPU through rpf_trap_oid. PIM on Router B then sends a PIM Assert on the LAN as defined in
[RFC 7761, Section 4.6](https://www.rfc-editor.org/info/rfc7761/#section-4.6), and the Assert loser prunes
the LAN from its (S,G) O-list (sequence in 5.3).

### 6.2 Per-family PIM trap workflow

When PIMV4 and PIMV6 are supported, the PIMV4 and PIMV6 traps are created in a similar way as in 6.1, with
SAI_HOSTIF_TRAP_ATTR_TRAP_TYPE set to SAI_HOSTIF_TRAP_TYPE_PIMV4 and SAI_HOSTIF_TRAP_TYPE_PIMV6, each bound to
its own trap group for separate queue and policer control per family.

The legacy SAI_HOSTIF_TRAP_TYPE_PIM trap is not created in this case, since PIM cannot exist with PIMV4 or
PIMV6.
