# [SAI] Port In Multicast Discards Stat

--------------------------------------------------------------------------------

Title       | Port In Multicast Discards Stat
----------- | ---------------------------------------
Authors     | Tejas Pawar (Google)
Status      | In-Review
Type        | Standards track
Created     | 2026-11-27
SAI-Version | 1.19

--------------------------------------------------------------------------------

## 1. Introduction

This proposal adds a port stat, `SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS`, to
`sai_port_stat_t`. It counts the multicast packets received on a port that the
switch discards because of the multicast forwarding decision, for example an IP
multicast route lookup miss.

## 2. Motivation

IP multicast is widely used, for example for video distribution, market data
feeds, and routing and discovery protocols. When a switch receives IP multicast
traffic for a group that it has no multicast route for, it drops the packets.
Operators need to see these drops per port, for example to find a missing
multicast route, a misconfigured group, or a source that sends to the wrong
group.

Today SAI has no port stat for these drops:

*   `SAI_PORT_STAT_IF_IN_DISCARDS` and `SAI_PORT_STAT_IN_DROPPED_PKTS` count
    the drops, but together with every other ingress drop reason (VLAN
    membership, ACL drops, flooding with no egress port, and so on).
*   `SAI_PORT_STAT_IF_IN_MULTICAST_PKTS` counts multicast packets received,
    not multicast packets dropped.
*   The debug counter API (`sai_in_drop_reason_t`) has no drop reason for a
    multicast forwarding (route lookup) miss, and debug counters use a limited
    number of hardware resources that are shared with other features.

As a result, an operator who sees `SAI_PORT_STAT_IF_IN_DISCARDS` increase cannot
tell whether multicast traffic is being dropped by the multicast forwarding
decision. Many switching ASICs already keep a per-port counter for these drops,
but SAI does not expose it.

## 3. Behavior

`SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS` is the number of multicast packets
received on the port that were discarded by the multicast forwarding decision.

Counted (examples):

| Case | Counted |
|---|---|
| IP multicast packet whose multicast route lookup misses, and the switch does not fall back to bridging | Yes |
| IP multicast packet discarded by the multicast forwarding decision for another reason, for example an RPF check failure, if the implementation detects it in the same stage | Yes (implementation dependent) |

Not counted (examples):

| Case | Counted | Where it is counted |
|---|---|---|
| Packet dropped by VLAN membership or STP state checks | No | `SAI_PORT_STAT_IF_IN_DISCARDS` |
| Packet dropped by an ACL drop action | No | `SAI_PORT_STAT_IF_IN_DISCARDS` |
| Unknown or multicast packet flooded in a VLAN with no eligible egress port | No | `SAI_PORT_STAT_IF_IN_DISCARDS` |
| Packet with errors (FCS, length, parser) | No | `SAI_PORT_STAT_IF_IN_ERRORS` |

Rules:

*   Every packet counted in `SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS` is also
    counted in `SAI_PORT_STAT_IF_IN_DISCARDS`. The new stat is a multicast-only
    subset; it does not change existing stats.
*   The stat is optional. An implementation that cannot count exactly these
    drops must not report a different value. It reports the stat as not
    supported:
    *   `sai_query_stats_capability()` does not list the stat, and
    *   a get of only this stat returns `SAI_STATUS_NOT_SUPPORTED`.
*   The stat supports the `SAI_STATS_MODE_READ` and `SAI_STATS_MODE_READ_AND_CLEAR`
    modes, and `clear_port_stats()`, like other port stats.

## 4. SAI Enhancement

A new value is added at the end of `sai_port_stat_t`. The values of all existing
stats do not change.

```c
typedef enum _sai_port_stat_t
{
    ...

    /** SAI port stat PTP peer delay response followup timeouts */
    SAI_PORT_STAT_PTP_PDELAY_RESP_FOLLOWUP_TIMEOUT_COUNT,

    /**
     * @brief SAI port stat if in multicast discards
     *
     * Number of multicast packets received on the port that were discarded
     * by the multicast forwarding decision, for example because the IP
     * multicast route lookup missed. Discards that are not specific to
     * multicast forwarding, for example VLAN membership checks, ACL drop
     * actions, or flooding with no eligible egress port, are not counted.
     * They are counted in SAI_PORT_STAT_IF_IN_DISCARDS. Every packet counted
     * here is also counted in SAI_PORT_STAT_IF_IN_DISCARDS.
     */
    SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS,

    /** Port stat range end */
    SAI_PORT_STAT_END,

    ...
} sai_port_stat_t;
```

## 5. API Example(s)

### Check if the stat is supported

```c
    sai_stat_capability_t caps[512];
    sai_stat_capability_list_t cap_list = {.count = 512, .list = caps};

    sai_status_t status = sai_query_stats_capability(
        switch_id, SAI_OBJECT_TYPE_PORT, &cap_list);

    bool supported = false;
    if (status == SAI_STATUS_SUCCESS)
    {
        for (uint32_t i = 0; i < cap_list.count; ++i)
        {
            if (cap_list.list[i].stat_enum == SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS)
            {
                supported = true;
            }
        }
    }
    else
    {
        // Fallback used by some NOSes: read the stat alone.
        sai_stat_id_t id = SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS;
        uint64_t value = 0;
        supported = (sai_port_api->get_port_stats(port_id, 1, &id, &value) ==
                     SAI_STATUS_SUCCESS);
    }
```

### Read the stat with other ingress stats

```c
    sai_stat_id_t ids[] = {SAI_PORT_STAT_IF_IN_MULTICAST_PKTS,
                           SAI_PORT_STAT_IF_IN_DISCARDS,
                           SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS};
    uint64_t values[3];

    status = sai_port_api->get_port_stats(port_id, 3, ids, values);
    ASSERT_EQ(status, SAI_STATUS_SUCCESS);
```

### Clear the stat

```c
    sai_stat_id_t id = SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS;

    status = sai_port_api->clear_port_stats(port_id, 1, &id);
    ASSERT_EQ(status, SAI_STATUS_SUCCESS);
```

## 6. Example: multicast route lookup miss

IPv6 multicast packets for group `ff05::1` arrive on a port. A pre-ingress ACL
entry (`SAI_ACL_ENTRY_ATTR_ACTION_SET_VRF`) assigns them to a virtual router,
but that virtual router has no IPMC entry for the group, so the multicast
route lookup misses and the packets are dropped. 10 such packets arrive:

| Stat | Change |
|---|---|
| `SAI_PORT_STAT_IF_IN_MULTICAST_PKTS` | +10 |
| `SAI_PORT_STAT_IF_IN_DISCARDS` | +10 |
| `SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS` | +10 |

Without the ACL entry, the same packets are not multicast routed. They are
bridged, and if the VLAN has no eligible egress port they are dropped:
`SAI_PORT_STAT_IF_IN_DISCARDS` still increases by 10, but
`SAI_PORT_STAT_IF_IN_MULTICAST_DISCARDS` does not change.

Only discards are counted. If a configuration traps or forwards multicast
packets that miss the route lookup (for example to the CPU) instead of
dropping them, they are not counted.

## 7. Alternatives Considered

*   **Separate L2 and L3 multicast discard stats.** Not proposed now. The use
    case is IP multicast, and some ASICs count both kinds of multicast
    forwarding drops in one hardware counter, so a split stat could not be
    implemented on them. Separate stats can be added later if there is a use
    case.
*   **A new debug counter drop reason** (for example, a multicast route lookup
    miss in `sai_in_drop_reason_t`). Debug counters need a debug counter object
    per switch and use a limited hardware resource that is shared with other
    features. A fixed port stat is simpler for a basic per-port counter that
    is read with the other port stats.
*   **Use `SAI_PORT_STAT_IF_IN_DISCARDS` only.** It cannot tell multicast
    forwarding drops apart from other drops.

## 8. References

*   RFC 2863, The Interfaces Group MIB (ifInDiscards, ifInMulticastPkts).
*   `doc/SAI-Proposal-Debug-Counters.md`.
