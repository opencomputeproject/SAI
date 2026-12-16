# Underlay Next Hop Pinning for MPLS Next Hop

## Problem

An MPLS next hop (`SAI_NEXT_HOP_TYPE_MPLS`) is normally resolved to the wire the same
way an IP next hop is: via `SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID` and
`SAI_NEXT_HOP_ATTR_IP`, followed by normal ARP/neighbor and, if the destination is
reachable over an ECMP path, normal hash-based load balancing across the underlay.

Some NOS use cases need to bypass this default resolution and explicitly pin the
traffic egressing an MPLS next hop onto an underlay adjacency that the control plane
has already chosen, instead of letting the device resolve/hash it independently.
Typical examples:

- **Traffic engineering / explicit path steering** - the control plane (e.g. RSVP-TE,
  SR-TE, or an SDN controller) has already computed which adjacency to the next LSR
  the LSP must use and wants the label-switched traffic to egress on exactly that
  adjacency, not on whatever the device's own resolution/hash selects.
- **Reuse of an already-resolved underlay adjacency** - the underlay adjacency to the
  next LSR has already been resolved to a `SAI_OBJECT_TYPE_NEXT_HOP` elsewhere in the
  system (e.g. by an IP route to the same next LSR, or another LSP), and the MPLS next
  hop simply needs to reuse that resolution rather than duplicating/re-resolving it.
- **Multipath transport underneath a single MPLS hop** - even though MPLS forwarding
  is strictly hop-by-hop (one label swap/push per adjacency to the next LSR), the
  transport underneath that adjacency can itself be multipath, so the next LSR is
  only reachable via a `SAI_OBJECT_TYPE_NEXT_HOP_GROUP` rather than a single next
  hop. The disaggregated-chassis deployment below is the motivating case.
- **Consistent underlay steering across multiple LSPs/services** - several MPLS next
  hops that terminate at the same next LSR can be pinned to the same underlay next
  hop (or group), so all of them fail over together if that underlay adjacency
  changes.

The common case is pinning to a single `SAI_OBJECT_TYPE_NEXT_HOP`, matching the
hop-by-hop nature of MPLS forwarding to one adjacency. `SAI_OBJECT_TYPE_NEXT_HOP_GROUP`
is needed for the narrower case above, and the motivating deployment for it is a
**disaggregated chassis**: line cards are implemented as leaf switches and fabric
cards are implemented as spine switches, with the leaves interconnected only through
the spines. MPLS-encapsulated traffic going from one line card to another is,
logically, a single MPLS hop - the egress line card's leaf switch is the actual next
LSR. Physically, however, that one logical hop is reachable over several spines, and
the ingress leaf load-balances (ECMP) across all of them to reach the egress leaf:

```
                              Disaggregated chassis
                    (line cards = leaves, fabric cards = spines)

                     +---------+   +---------+   +---------+
                     | Spine 1 |   | Spine 2 |   | Spine N |   <- fabric cards
                     +---------+   +---------+   +---------+
                        ^    |        ^    |        ^    |
                        |    |        |    |        |    |
             ECMP -->   |    |        |    |        |    |   <-- ECMP
                        |    v        |    v        |    v
                   +----+-------------+-------------+------+
                   |     Ingress Leaf        Egress Leaf   |    <- line cards
                   |   (line card A)        (line card B)  |
                   |  MPLS push/swap  --------------->     |
                   |   towards Leaf B     = next LSR       |
                   +---------------------------------------+
```

From the MPLS control plane's point of view, line card A's next LSR is line card B,
a single hop. But at the SAI level on line card A, that hop is not a single resolved
adjacency - it is an underlay `SAI_OBJECT_TYPE_NEXT_HOP_GROUP` spanning the uplinks to
Spine 1..N, since any of them can carry the traffic to line card B. Pinning the MPLS
next hop's `SAI_NEXT_HOP_ATTR_UNDERLAY_NEXT_HOP_ID` to that spine-facing group is what
lets the NOS direct MPLS-encapsulated traffic at the ingress leaf across the fabric to
the correct egress leaf, without the SAI implementation having to separately re-derive
"which underlay group reaches line card B" from `SAI_NEXT_HOP_ATTR_IP` /
`SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID` on its own.

Without a way to express either of these (single adjacency or spine-facing group),
the NOS would need the next-LSR destination to be independently resolvable and
re-resolved/hashed by the device, or a separate mechanism outside of the next hop
object itself.

## Proposal

Add a new optional attribute to `sai_next_hop_attr_t`:

```c
/**
 * @brief Underlay next hop
 *
 * @type sai_object_id_t
 * @flags CREATE_AND_SET
 * @objects SAI_OBJECT_TYPE_NEXT_HOP, SAI_OBJECT_TYPE_NEXT_HOP_GROUP
 * @allownull true
 * @default SAI_NULL_OBJECT_ID
 * @validonly SAI_NEXT_HOP_ATTR_TYPE == SAI_NEXT_HOP_TYPE_MPLS
 */
SAI_NEXT_HOP_ATTR_UNDERLAY_NEXT_HOP_ID,
```

`SAI_NEXT_HOP_ATTR_UNDERLAY_NEXT_HOP_ID` is only valid when
`SAI_NEXT_HOP_ATTR_TYPE == SAI_NEXT_HOP_TYPE_MPLS`. `SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID`
and `SAI_NEXT_HOP_ATTR_IP` remain mandatory as usual (they identify the adjacency to
the next LSR and drive the TTL/QoS treatment described in
[SAI-Proposal-MPLS-Outsegment.md](SAI-Proposal-MPLS-Outsegment.md)). When
`SAI_NEXT_HOP_ATTR_UNDERLAY_NEXT_HOP_ID` is set, the device pins the actual egress
resolution for that adjacency to the referenced underlay object instead of deriving
it on its own (e.g. via its own ARP/neighbor resolution and ECMP hashing):

- If it points to a `SAI_OBJECT_TYPE_NEXT_HOP` (the typical case), traffic is pinned
  to that single, already-resolved underlay next hop.
- If it points to a `SAI_OBJECT_TYPE_NEXT_HOP_GROUP`, traffic is restricted to that
  specific set of underlay ECMP members transporting this one MPLS hop, as described
  above.

When left at its default (`SAI_NULL_OBJECT_ID`), behavior is unchanged: the device
resolves the adjacency on its own from `SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID` /
`SAI_NEXT_HOP_ATTR_IP`.

### Example usage

```
underlay_next_hop = <SAI_OBJECT_TYPE_NEXT_HOP already resolved to the next LSR's adjacency>

mpls_nexthop = {
    {SAI_NEXT_HOP_ATTR_TYPE, SAI_NEXT_HOP_TYPE_MPLS},
    {SAI_NEXT_HOP_ATTR_IP, <next hop ip>},
    {SAI_NEXT_HOP_ATTR_ROUTER_INTERFACE_ID, <interface object>},
    {SAI_NEXT_HOP_ATTR_LABELSTACK, <outgoing label stack>},
    {SAI_NEXT_HOP_ATTR_UNDERLAY_NEXT_HOP_ID, underlay_next_hop},
}
```

`underlay_next_hop` can instead be a `SAI_OBJECT_TYPE_NEXT_HOP_GROUP` when the
transport to that next LSR is itself multipath (see above); the rest of the
attribute set is unchanged.
