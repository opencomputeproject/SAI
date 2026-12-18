# ACL Table Packet Type List Attribute

## Revision History

| Version | Date       | Author             | Description                                                                                       |
| ------- | ---------- | ------------------ | ------------------------------------------------------------------------------------------------- |
| 0.1     | 2026-09-01 | Anandhi Dhanabalan | Initial draft                                                                                     |
| 0.2     | 2026-10-27 | Anandhi Dhanabalan, Gai Nachum | Replace single-value IP type with a list of packet types. ARP is an explicit packet type. Remove `ANY`. |
| 0.3     | 2026-11-17 | Anandhi Dhanabalan, Gai Nachum | Add sections 1.2, 1.3, 2. Add packet type list; empty list keeps match-field derivation. Duplicates rejected. Add warm boot behavior. Make ARP a separate packet type. |
| 0.4     | 2026-12-18 | Anandhi Dhanabalan | Community review: reject table creation when an enabled match field applies to no listed packet type. Reject entry creation when the entry IP type does not intersect the table's packet types.  |

---

# 1. Overview

SAI currently defines the packet type of an ACL entry through `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`, but does not provide an ACL-table-level attribute to declare the packet types served by the table.

NOSes such as SONiC create separate ACL tables for different packet types, for example IPv4 and IPv6. Some tables combine packet types, for example IPv4 and non-IP.

Since an ACL table is created before its entries, the underlying implementation does not know which packet types the NOS intends the table to serve from the entries that may be added later.

This proposal introduces `SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST` to allow the NOS to explicitly declare the packet types that an ACL table serves.

The attribute enables:

1. Explicit creation of packet-type-specific ACL tables by the NOS.
2. ACL resource optimization by the underlying implementation where supported.
3. Potential sharing of a TCAM lookup between tables with disjoint packet types, where supported (see Section 1.2).

The attribute applies to all ACL stages and defines the table's packet types at table creation time:

- **Non-empty list:** The configured list explicitly defines the packet types that the table serves, and match-field-based derivation does not apply. A match field that applies to none of the listed packet types makes table creation fail (Section 3.2).
- **Empty list:** The attribute is not configured. The implementation determines the table's packet types through the existing match-field-based derivation, exactly as it does today.

The packet type list does not change which table match fields are enabled or the meaning of entry qualifiers. It defines the scope of packet types within which the table's match fields and entries are evaluated (see Section 1.3).

## 1.1 SONiC Reference

SONiC models packet-specific ACL tables through predefined ACL table types. The SWSS schema identifies predefined types including:

* `L3` → IPv4 ACL table
* `L3V6` → IPv6 ACL table
* `MIRROR` → IPv4 mirror ACL table
* `MIRRORV6` → IPv6 mirror ACL table

In the separated mirror model, the `MIRROR` table supports IPv4 and non-IP match fields (for example, `ETHERTYPE`), while `MIRRORV6` supports IPv6 match fields. Therefore, a single table can serve multiple packet types, such as IPv4 and non-IP, without serving IPv6.

This demonstrates that the NOS already expresses packet-type intent at ACL table creation time.

The proposed SAI attribute makes this intent explicit at the SAI ACL table level rather than encoding it in implementation-specific table type names or relying on match-field-based derivation.

A list of packet types is used because a single value cannot express combined packet types such as IPv4 and non-IP. This follows the same list-based pattern as `SAI_ACL_TABLE_ATTR_ACL_BIND_POINT_TYPE_LIST`.

## 1.2 Why the Match Fields Are Not Sufficient

Today, the packet types of an ACL table can only be inferred from its match fields. This is not sufficient for the following reasons:

1. **Potential TCAM lookup sharing between tables.** A packet belongs to one packet type, so two tables with disjoint packet types, for example IPv4 and IPv6, cannot both match the same packet. When the packet types are known at table creation, an implementation may be able to combine such tables in a shared TCAM lookup. From the match fields alone, the implementation may not be able to determine whether wildcard entries are intended to match only one packet type. Sharing is an implementation optimization, not a requirement of this attribute.
2. **Combined packet types cannot be inferred.** A table can serve IPv4 and non-IP but not IPv6, as in SONiC's separated `MIRROR` table. A table whose match fields are only L2 fields does not say which packet types the table is intended to serve.
3. **ARP placement differs between implementations.** Some ASICs classify ARP with IPv4, while others classify it with non-IP. The NOS needs to state explicitly whether the table serves ARP.
4. **The lookup key is chosen at table creation, before any entry exists.** The implementation must choose table resources before the NOS adds entries. The NOS knows the intended packet types at table creation and can declare them explicitly rather than relying on the implementation to infer them.
5. **Portability.** The SAI specification does not define how the packet types of a table are derived from its match fields. Vendors therefore make their own assumptions about the implicit packet types of a table, and these assumptions differ between implementations. The same table configuration and entries can then behave differently depending on the vendor. An explicit packet type list replaces these assumptions with a NOS-declared, SAI-defined value. This allows the NOS to request the same packet types across implementations, subject to hardware support.

## 1.3 Relationship Between the Packet Type List and the Match Fields

The packet type list and the match fields have distinct roles, not overlapping ones:

* The **packet type list** is the *scope* of the table: the packet types the table applies to.
* The **match fields and entry qualifiers** are the *filter* applied to packets within that scope.

A packet matches an entry only if it is within the table's packet types and satisfies the entry's qualifiers. The match fields narrow the scope declared by the list; they never widen it.

A mismatch between the packet type list and the match fields is an error. Now consider a table with the packet type list `[IPV4]` and the `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` match field. `SRC_IPV6` applies only to IPv6, which is outside the table's packet types. Table creation fails with `SAI_STATUS_INVALID_PARAMETER`, and the error identifies the offending attribute (`SAI_STATUS_INVALID_ATTRIBUTE_0 + i`; see Section 3.2). Likewise, an entry whose IP type does not intersect the table's packet types fails at entry creation (see Section 4).

Some match fields apply to several packet types. For example, `SAI_ACL_TABLE_ATTR_FIELD_L4_SRC_PORT` applies to `IPV4` and `IPV6`, and `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` applies to all packet types. Such a field matches only the listed packet types.

The packet type list is `CREATE_ONLY` and fixed for the life of the table.

---

# 2. Behavior Without the Attribute

In the existing ACL model, an ACL table is described by its set of match fields. There is no explicit packet-type attribute at the table level. The implementation therefore determines the packet types that the table can handle through match-field-based derivation.

`SAI_ACL_IP_TYPE_ANY` on an entry is documented as "Don't care". It does not restrict the packet type and does not declare the packet types served by the table.

Consider a table whose match fields are all IPv4. An entry with `SAI_ACL_IP_TYPE_ANY` and an IPv4 qualifier, such as a source IP, matches IPv4 packets only. However, if `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` is enabled, the NOS may later add entries with `SAI_ACL_IP_TYPE_IPV4ANY`, `SAI_ACL_IP_TYPE_NON_IPV4` or `SAI_ACL_IP_TYPE_ARP`. The implementation must decide at table creation which key and resources to provide, before those entries exist.

The choice between an IPv4-only key and a wider key is therefore made by the implementation from the match fields, and different implementations can choose differently. If a narrow key is chosen, a later `SAI_ACL_IP_TYPE_NON_IPV4` (which covers IPv6 and non-IP packets) or `SAI_ACL_IP_TYPE_ARP` entry may be accepted under the existing entry-validation rules but never hit.

ARP adds to this uncertainty: ASICs classify ARP differently (see Section 5.1), so a table with IPv4 match fields may hit ARP packets on one implementation and not on another.

Two more cases show the same problem:

* **L2-only match fields.** A table with only `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` and `SAI_ACL_TABLE_ATTR_FIELD_IN_PORTS` has no field that uniquely indicates the packet types. One implementation may build a key that can hit all packets, while another may build an IP-only or non-IP-only key. The same entries can then match on one platform and never match on another.
* **IPv6-only match fields with `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE`.** Without the attribute, the same problem applies to a table whose match fields are all IPv6, with `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` enabled, and an entry with `SAI_ACL_IP_TYPE_ANY` and no other qualifiers. "Don't care" can be read as "match every packet", but an implementation that derives an IPv6 key from the match fields hits IPv6 packets only. The result depends on how the implementation derives the key.

This proposal gives the NOS an explicit way to state the packet types of a table. If the new attribute is not configured, the implementation continues to determine the packet types from the table's match fields (see Section 4).

---

# 3. Proposed SAI Changes

## 3.1 New Enumeration

```c
/**
 * @brief ACL table packet types
 *
 * Packet types that an ACL table serves.
 */
typedef enum _sai_acl_packet_type_t
{
    /**
     * @brief IPv4 packets (excluding ARP).
     */
    SAI_ACL_PACKET_TYPE_IPV4,

    /**
     * @brief IPv6 packets.
     */
    SAI_ACL_PACKET_TYPE_IPV6,

    /**
     * @brief Non-IP packets (excluding ARP).
     */
    SAI_ACL_PACKET_TYPE_NON_IP,

    /**
     * @brief ARP packets.
     *
     * Includes ARP request and ARP reply.
     */
    SAI_ACL_PACKET_TYPE_ARP

} sai_acl_packet_type_t;
```

A list containing all four packet types explicitly requests a table that serves all four packet types and requires the implementation to provide the corresponding resources.

## 3.2 New ACL Table Attribute

```c
/**
 * @brief ACL Table Packet Type list
 *
 * Packet types served by the ACL table, for example [IPV4, NON_IP, ARP].
 * The list is an unordered set.
 *
 * Empty list (not configured):
 *  - The implementation determines the table's packet types through
 *    match-field-based derivation.
 *  - A get returns the empty list.
 *
 * Non-empty list:
 *  - The table serves only the listed packet types.
 *  - If an enabled match field applies to none of the listed packet types,
 *    create_acl_table fails with SAI_STATUS_INVALID_PARAMETER. The error
 *    identifies the offending attribute: the status is
 *    SAI_STATUS_INVALID_ATTRIBUTE_0 + i, where i is the index of the
 *    attribute in the list passed to create_acl_table.
 *  - If the requested packet types or combination cannot be realized,
 *    create_acl_table fails with SAI_STATUS_NOT_SUPPORTED.
 *
 * Duplicate values are not allowed: create_acl_table fails with
 * SAI_STATUS_INVALID_PARAMETER.
 *
 * @type sai_s32_list_t sai_acl_packet_type_t
 * @flags CREATE_ONLY
 * @default empty
 */
SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST,
```

**Match-field-based derivation** means the implementation determines the packet types handled by an ACL table based on the match fields enabled for that table. The specific method used for this derivation may vary between implementations.

---

# 4. Packet Types of a Table and Entry Matching

The following attribute relates to the packet types of an ACL table:

| Attribute | Level | Purpose | Defines or restricts packet types | Notes |
|---|---|---|---|---|
| `SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST` **(NEW)** | Table | Declares the packet types served by the table | Yes, when non-empty; when empty, match-field-based derivation determines the packet types | The table's packet types apply whether or not `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` matching is enabled |

The existing entry IP type, `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`, still matches specific packet types, such as ARP or ARP_REQUEST, within the table's packet types. It requires `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` to be enabled in the table, as today.

The packet types of an ACL table are determined as follows:

1. **Non-empty configured packet type list:** The configured list defines the packet types that the table serves, and match-field-based derivation does not apply. Match fields and entry IP types outside the list are rejected at creation (Sections 3.2 and 4; see also Section 1.3).
2. **Empty packet type list:** An empty list means the attribute is not configured. The implementation determines the table's packet types through match-field-based derivation and selects table resources based on the enabled match fields, as it does today. This attribute does not change that behavior. A get operation on the attribute returns an empty list.

**Entry IP type**

The table below gives the packet types that each entry IP type (`SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`) applies to.

| Entry IP type | Packet types it applies to |
|---|---|
| `SAI_ACL_IP_TYPE_ANY` | All packet types in the table's list |
| `SAI_ACL_IP_TYPE_IP` | `IPV4`, `IPV6` |
| `SAI_ACL_IP_TYPE_IPV4ANY` | `IPV4` |
| `SAI_ACL_IP_TYPE_IPV6ANY` | `IPV6` |
| `SAI_ACL_IP_TYPE_NON_IP` | `NON_IP` |
| `SAI_ACL_IP_TYPE_NON_IPV4` | `IPV6`, `NON_IP` |
| `SAI_ACL_IP_TYPE_NON_IPV6` | `IPV4`, `NON_IP` |
| `SAI_ACL_IP_TYPE_ARP`, `SAI_ACL_IP_TYPE_ARP_REQUEST`, `SAI_ACL_IP_TYPE_ARP_REPLY` | `ARP` |

Note: ARP is a separate packet type and is not included in `NON_IPV4` or `NON_IPV6`. Some implementations classify ARP with IPv4 packets, and others classify it with non-IP packets. The spec does not choose between these, so ARP is not placed in `NON_IPV4` or `NON_IPV6`, which would force one of them. An entry with `NON_IPV4` or `NON_IPV6` therefore does not match ARP packets. To match ARP, the table must include `ARP` in its list and the entry must use an ARP IP type.

When the table's packet type list is non-empty, the entry IP type is checked against it at entry creation:

* Let `E` be the packet types that the entry IP type applies to (table above), and `L` the table's packet type list.
* For `SAI_ACL_IP_TYPE_ANY`, the effective set is `L`.
* For any other IP type, the effective set is `E ∩ L` (the packet types in both sets).
* If the effective set is empty, `create_acl_table_entry` fails with `SAI_STATUS_INVALID_PARAMETER` and identifies `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`.
* If the effective set is non-empty, the entry is accepted and matches only the packets in the effective set. For example, with `L` = `[IPV4, NON_IP]`, an entry with `NON_IPV4` (`E` = `IPV6`, `NON_IP`) has the effective set `{NON_IP}`, so it matches `NON_IP` packets only.

Partial overlap is accepted. The table's packet types are the scope, and the entry narrows it to the packet types that are in both sets.

When the packet type list is empty, the attribute is not configured. No IP type check is applied, and entries follow the existing SAI validation rules and match-field-based derivation, as today.

`SAI_ACL_IP_TYPE_ANY` remains a don't-care value. In a non-empty list, it matches every packet type in the list, and it does not match packet types outside the list. In an empty list, its meaning is unchanged.

The following examples illustrate the expected table-creation and entry-matching behavior. `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` is enabled for every table whose entries specify an IP type. The examples assume that the implementation supports the requested packet type combinations.

| Case | Packet type list | Match fields | Entry IP type | Creation result | Matching result |
|---|---|---|---|---|---|
| **1. Entry IP type within table packet types** | `[IPV4, NON_IP]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP`, `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` | `SAI_ACL_IP_TYPE_IPV4ANY` | Accepted | Matches IPv4 packets |
| | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_ANY` | Accepted | Matches IPv4 packets only |
| **2. Entry IP type outside table packet types** | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_IPV6ANY` | Entry creation fails with `SAI_STATUS_INVALID_PARAMETER` | Not applicable |
| | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_ARP` | Entry creation fails with `SAI_STATUS_INVALID_PARAMETER` | Not applicable |
| **3. Match fields outside the table packet types** | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_L4_SRC_PORT`, `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` | N/A; entry sets only `SAI_ACL_ENTRY_ATTR_FIELD_L4_SRC_PORT = 80` | Table creation fails with `SAI_STATUS_INVALID_PARAMETER`, because `SRC_IPV6` applies only to IPv6 | Not applicable |
| **4. Packet types derived (attribute not configured)** | Empty list | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` | None (entry has no qualifiers) | Accepted | Matches IPv6 packets only, if match-field-based derivation determines `IPV6` from the match fields |
| | Empty list | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_NON_IPV4` | Accepted under existing entry-validation rules | Never matches if match-field-based derivation determines only `IPV4` from the match fields |

---

# 5. Non-IP Packet Handling

`SAI_ACL_PACKET_TYPE_NON_IP` represents non-IP packets, excluding ARP.

Examples include LLDP, STP, LACP, EAPOL, and MPLS packets. Each of these protocols is covered by `SAI_ACL_PACKET_TYPE_NON_IP`. No per-protocol IP type value is needed to declare them.

These packets match entries only in ACL tables whose configured packet types or packet types determined through match-field-based derivation (see Section 4) include `NON_IP`.

## 5.1 ARP Handling

ARP is a separate packet type, `SAI_ACL_PACKET_TYPE_ARP`. It is not part of `IPV4` or `NON_IP`.

Hardware classification of ARP differs between implementations. Some ASICs classify ARP together with IPv4 packets, while others classify it together with non-IP packets. The SAI specification does not fix ARP to either of them. Instead, the NOS declares ARP explicitly, and the implementation maps the listed packet types to its own hardware classification.

Therefore:

* ARP request, ARP reply and entries using `SAI_ACL_IP_TYPE_ARP`, `SAI_ACL_IP_TYPE_ARP_REQUEST` or `SAI_ACL_IP_TYPE_ARP_REPLY` match ARP packets only in tables whose packet types include `ARP`. In a non-empty packet type list without `ARP`, an entry using these IP-type values fails at entry creation (Section 4). In a table with an empty list, the existing rules apply.
* `IPV4` and `NON_IP` do not imply `ARP`.
* The table needs resources for ARP according to the ASIC's classification. For example, `[IPV6, ARP]` may require IPv4 resources on one ASIC and non-IP resources on another. This is an implementation detail and is not visible to the NOS.

IPv6 does not use ARP. IPv6 address resolution uses Neighbor Discovery over ICMPv6, which is part of the `IPV6` packet type.

## 5.2 Example Lists

| Table purpose | Packet type list |
|---|---|
| IPv4 table | `[IPV4]` |
| IPv4 table that also matches ARP | `[IPV4, ARP]` |
| IPv6 table | `[IPV6]` |
| Non-IP table | `[NON_IP]` |
| SONiC `MIRROR` (separated model) | `[IPV4, NON_IP]` (see note) |
| SONiC `MIRRORV6` (separated model) | `[IPV6]` |
| Combined table serving all defined packet types | `[IPV4, IPV6, NON_IP, ARP]` |

Note: SONiC registers `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` for the `MIRROR` and `MIRRORV6` tables. If `MIRROR` rules need to match `SAI_ACL_IP_TYPE_ARP` through `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`, SONiC must configure `MIRROR` with `[IPV4, NON_IP, ARP]`, because `[IPV4, NON_IP]` does not include ARP. With `[IPV4, NON_IP]`, an entry that uses `SAI_ACL_IP_TYPE_ARP` fails at entry creation.

---

# 6. Backward Compatibility

The attribute is optional and defaults to an empty list. When it is empty (not configured), the implementation continues to determine the packet types served by the table through match-field-based derivation, as it does today. An empty list does not change the existing behavior of the implementation, so existing applications that do not set the attribute are not affected.

**Warm boot:** The packet type list and the resulting table scope are preserved across warm boot. A table created with an empty list keeps match-field-based derivation, and the derived scope is not recomputed on warm boot. A get after warm boot returns the same list as before the reboot, so a non-empty list and an empty list remain distinguishable.

A NOS that requires packet types beyond or different from those determined through match-field-based derivation must configure the list explicitly. For example, SONiC's separated `MIRROR` table may require `[IPV4, NON_IP]` (see Section 5.2).

Implementations that do not support this attribute shall indicate this through capability queries. `sai_query_attribute_enum_values_capability()` reports supported packet types per value, not per combination. A combination can still be rejected at table creation with `SAI_STATUS_NOT_SUPPORTED`.

---

# 7. NOS Workflow

```c
/* report_error(): helper to report an unexpected failure */

/*
 * Create a SONiC MIRROR table: IPv4 and non-IP packets.
 *
 * The packet type list declares the scope of the table (see 1.3). The match
 * fields below are the filter within that scope. Every enabled match field
 * must apply to at least one listed packet type. A field that applies only
 * to packet types outside the list makes table creation fail with
 * SAI_STATUS_INVALID_PARAMETER.
 * An entry whose IP type does not intersect the list fails at entry creation.
 *
 * If the implementation supports SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST (the
 * capability is present), the list is passed and all checks in this proposal
 * apply. A creation failure is reported to the NOS. The workflow does not retry
 * without the list, because that would silently drop the declared scope.
 *
 * If the capability is absent, the list is not passed and the existing
 * match-field-based derivation continues, so existing applications are not
 * affected.
 *
 * ARP entries would require SAI_ACL_PACKET_TYPE_ARP in the list (see 5.1).
 *
 * SAI_STATUS_INVALID_PARAMETER means the list and the match fields disagree.
 * It is a NOS misconfiguration, not an implementation limit. Fix the list or
 * the match fields.
 */

sai_status_t status;
sai_object_id_t acl_table_id;
sai_attribute_t attrs[6];
sai_int32_t bind_point = SAI_ACL_BIND_POINT_TYPE_PORT;
sai_int32_t packet_types[2] = {
    SAI_ACL_PACKET_TYPE_IPV4,
    SAI_ACL_PACKET_TYPE_NON_IP };
uint32_t n = 0;
sai_attr_capability_t capability;
bool use_list;

attrs[n].id = SAI_ACL_TABLE_ATTR_ACL_STAGE;
attrs[n++].value.s32 = SAI_ACL_STAGE_INGRESS;

attrs[n].id = SAI_ACL_TABLE_ATTR_ACL_BIND_POINT_TYPE_LIST;
attrs[n].value.s32list.count = 1;
attrs[n++].value.s32list.list = &bind_point;

/* IPv4 and non-IP match fields used by the MIRROR table, consistent with
 * the packet type list [IPV4, NON_IP] set below. */
attrs[n].id = SAI_ACL_TABLE_ATTR_FIELD_SRC_IP;
attrs[n++].value.booldata = true;

attrs[n].id = SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE;
attrs[n++].value.booldata = true;

/* Enable SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE for entries that use the IP-type qualifier. */
attrs[n].id = SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE;
attrs[n++].value.booldata = true;

/* Check whether the implementation supports the packet type list. */
use_list = (sai_query_attribute_capability(
                switch_id,
                SAI_OBJECT_TYPE_ACL_TABLE,
                SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST,
                &capability) == SAI_STATUS_SUCCESS) &&
           capability.create_implemented;

if (use_list)
{
    /* The packet type list is the last attribute. Its index is n - 1 after the increment below. */
    attrs[n].id = SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST;
    attrs[n].value.s32list.count = 2;
    attrs[n++].value.s32list.list = packet_types;

    status = sai_acl_api->create_acl_table(&acl_table_id, switch_id, n, attrs);

    if (status == SAI_STATUS_ATTR_NOT_SUPPORTED_0 + (n - 1) ||
        status == SAI_STATUS_ATTR_NOT_IMPLEMENTED_0 + (n - 1))
    {
        /* The packet type list itself is rejected. Report it to the NOS.
         * Do not retry without the list. */
        report_error(status);
    }
    else if (status != SAI_STATUS_SUCCESS)
    {
        /* SAI_STATUS_NOT_SUPPORTED: a combination that cannot be realized.
         * SAI_STATUS_INVALID_PARAMETER: the list and match fields disagree.
         * Do not retry without the list. */
        report_error(status);
    }
}
else
{
    /* Capability absent: the existing creation path, with match-field-based
     * derivation. The list is not passed. */
    status = sai_acl_api->create_acl_table(&acl_table_id, switch_id, n, attrs);

    if (status != SAI_STATUS_SUCCESS)
    {
        report_error(status);
    }
}
```
