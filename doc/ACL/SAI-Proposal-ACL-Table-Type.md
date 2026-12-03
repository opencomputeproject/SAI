# ACL Table Packet Type List Attribute

## Revision History

| Version | Date       | Author             | Description                                                                                       |
| ------- | ---------- | ------------------ | ------------------------------------------------------------------------------------------------- |
| 0.1     | 2026-09-01 | Anandhi Dhanabalan | Initial draft                                                                                     |
| 0.2     | 2026-10-27 | Anandhi Dhanabalan, Gai Nachum | Replace single-value IP type with a list of packet types. ARP is an explicit packet type. Remove `ANY`. |
| 0.3     | 2026-11-17 | Anandhi Dhanabalan, Gai Nachum | Add sections 1.2, 1.3, 2. Add packet type list; empty list keeps match-field derivation. Duplicates rejected. Add warm boot behavior. Make ARP a separate packet type. |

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

- **Non-empty list:** The configured list explicitly defines the packet types that the table serves, and match-field-based derivation does not apply. Match fields for packet types outside the list are allowed, but entries that use them never match.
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

ACL table binding works the same way. Consider a table with the `SAI_ACL_TABLE_ATTR_FIELD_IN_PORTS` match field that is bound only to port 1 and port 2. An entry that qualifies on port 3 is accepted but never matches, because port 3 is outside the table's binding. Now consider a table with the packet type list `[IPV4]` and the `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` match field. An entry that qualifies on `SRC_IPV6` is accepted but never matches, because IPv6 is outside the table's packet types. In both cases SAI does not validate the qualifier against the scope, and the table is created successfully. The qualifier can only narrow the scope, never widen it.

Some match fields apply to several packet types. For example, an L4 port applies to `IPV4` and `IPV6`, and `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` applies to all of them. Such a field matches only the listed packet types.

The analogy describes how scope and filter combine. It does not mean the packet type list is configured or changed like a binding: the list is `CREATE_ONLY` and fixed for the life of the table.

---

# 2. Behavior Without the Attribute

In the existing ACL model, an ACL table is described by its set of match fields. There is no explicit packet-type attribute at the table level. The implementation therefore determines the packet types that the table can handle through match-field-based derivation.

`SAI_ACL_IP_TYPE_ANY` on an entry is documented as "Don't care". It does not restrict the packet type and does not declare the packet types served by the table.

Consider a table whose match fields are all IPv4. An entry with `SAI_ACL_IP_TYPE_ANY` and an IPv4 qualifier, such as a source IP, matches IPv4 packets only. However, if `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` is enabled, the NOS may later add entries with `SAI_ACL_IP_TYPE_IPV4ANY`, `SAI_ACL_IP_TYPE_NON_IPV4` or `SAI_ACL_IP_TYPE_ARP`. The implementation must decide at table creation which key and resources to provide, before those entries exist.

The choice between an IPv4-only key and a wider key is therefore made by the implementation from the match fields, and different implementations can choose differently. If a narrow key is chosen, a later `SAI_ACL_IP_TYPE_NON_IPV4` (which covers IPv6 and non-IP packets) or `SAI_ACL_IP_TYPE_ARP` entry may be accepted under the existing entry-validation rules but never hit.

ARP adds to this uncertainty: ASICs classify ARP differently (see Section 5.1), so a table with IPv4 match fields may hit ARP packets on one implementation and not on another.

Two more cases show the same problem:

* **L2-only match fields.** A table with only `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` and `SAI_ACL_TABLE_ATTR_FIELD_IN_PORTS` has no field that uniquely indicates the packet types. One implementation may build a key that can hit all packets, while another may build an IP-only or non-IP-only key. The same entries can then match on one platform and never match on another.
* **IPv6-only match fields with `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE`.** The same problem applies to a table whose match fields are all IPv6, with `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` enabled, and an entry with `SAI_ACL_IP_TYPE_ANY` and no other qualifiers. "Don't care" can be read as "match every packet", but an implementation that derives an IPv6 key from the match fields hits IPv6 packets only. The result depends on how the implementation derives the key.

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
 *  - The configured list explicitly defines the packet types served by
 *    the table.
 *  - The table serves only the listed packet types.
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

A match field applies to a packet type if it can be present in packets of that type; for example, `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` applies only to IPv6 packets, while `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` applies to all packet types.

Unlike `SAI_ACL_TABLE_ATTR_ACL_BIND_POINT_TYPE_LIST`, which does not define how duplicate values are handled, the duplicate rule above is explicit.

---

# 4. Packet Types of a Table and Entry Matching

The following attribute relates to the packet types of an ACL table:

| Attribute | Level | Purpose | Defines or restricts packet types | Notes |
|---|---|---|---|---|
| `SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST` **(NEW)** | Table | Declares the packet types served by the table | Yes, when non-empty; when empty, match-field-based derivation determines the packet types | The table's packet types apply whether or not `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` matching is enabled |

The existing entry IP type, `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`, still matches specific packet types, such as ARP or ARP_REQUEST, within the table's packet types. It requires `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` to be enabled in the table, as today.

The packet types of an ACL table are determined as follows:

1. **Non-empty configured packet type list:** The configured list defines the packet types that the table serves, and match-field-based derivation does not apply. Qualifiers outside the list never match (see Section 1.3).
2. **Empty packet type list:** An empty list means the attribute is not configured. The implementation determines the table's packet types through match-field-based derivation and selects table resources based on the enabled match fields, as it does today. This attribute does not change that behavior. A get operation on the attribute returns an empty list.

**Entry IP type**

The table-level packet type list does not introduce any validation during entry creation based on the entry's IP type. Entries continue to follow the existing SAI validation rules. If an accepted entry specifies an IP type that does not match any of the table's packet types, it never matches any packet. The proposal intentionally does not add such validation, either at entry creation or at table creation for match fields that fall outside the packet type list.

`SAI_ACL_IP_TYPE_ANY` remains a don't-care value for the entry IP type. It does not expand or override the packet types defined by a non-empty table packet type list, or the packet types determined through match-field-based derivation when the list is empty.

The following examples illustrate the expected table-creation and entry-matching behavior. `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` is enabled for every table whose entries specify an IP type. The examples assume that the implementation supports the requested packet type combinations.

| Case | Packet type list | Match fields | Entry IP type | Creation result | Matching result |
|---|---|---|---|---|---|
| **1. Entry IP type within table packet types** | `[IPV4, NON_IP]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP`, `SAI_ACL_TABLE_ATTR_FIELD_ETHER_TYPE` | `SAI_ACL_IP_TYPE_IPV4ANY` | Accepted | Matches IPv4 packets |
| | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_ANY` | Accepted | Matches IPv4 packets only |
| **2. Entry IP type outside table packet types** | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_IPV6ANY` | Accepted under existing entry-validation rules | Never matches |
| | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_SRC_IP` | `SAI_ACL_IP_TYPE_ARP` | Accepted under existing entry-validation rules | Never matches |
| **3. Match fields outside the table packet types** | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_L4_SRC_PORT`, `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` | N/A; entry sets only `SAI_ACL_ENTRY_ATTR_FIELD_L4_SRC_PORT = 80` | Accepted | Matches IPv4 packets with source port 80; the IPv6-only field is unused |
| | `[IPV4]` | `SAI_ACL_TABLE_ATTR_FIELD_L4_SRC_PORT`, `SAI_ACL_TABLE_ATTR_FIELD_SRC_IPV6` | N/A; entry sets `SAI_ACL_ENTRY_ATTR_FIELD_SRC_IPV6` (with or without `SAI_ACL_ENTRY_ATTR_FIELD_L4_SRC_PORT`) | Accepted | Never matches (IPv6 is outside the table's packet types; such a configuration is a NOS misconfiguration) |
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

* ARP request, ARP reply and entries using `SAI_ACL_IP_TYPE_ARP`, `SAI_ACL_IP_TYPE_ARP_REQUEST` or `SAI_ACL_IP_TYPE_ARP_REPLY` match ARP packets only in tables whose packet types include `ARP`. In other tables, an entry using these IP-type values is subject to the existing entry-validation rules; if accepted, it never matches an ARP packet.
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

Note: SONiC registers `SAI_ACL_TABLE_ATTR_FIELD_ACL_IP_TYPE` for the `MIRROR` and `MIRRORV6` tables. If `MIRROR` rules need to match `SAI_ACL_IP_TYPE_ARP` through `SAI_ACL_ENTRY_ATTR_FIELD_ACL_IP_TYPE`, SONiC must configure `MIRROR` with `[IPV4, NON_IP, ARP]`, because `[IPV4, NON_IP]` does not include ARP.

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
 * fields below are the filter within that scope. Match fields are not
 * validated against the list: a field that applies only to packet types
 * outside the list is accepted, and entries that set it never match.
 *
 * Try the packet type list first. If the implementation cannot realize it
 * (SAI_STATUS_NOT_SUPPORTED, or the attribute is not supported or not
 * implemented), retry without the list, which is the existing creation path.
 * The packet types of the table are then determined by match-field-based
 * derivation, as today, and may differ between implementations.
 *
 * ARP entries would require SAI_ACL_PACKET_TYPE_ARP in the list (see 5.2).
 */

sai_status_t status;
sai_attr_capability_t capability;
sai_object_id_t acl_table_id;
sai_attribute_t attrs[6];
sai_int32_t bind_point = SAI_ACL_BIND_POINT_TYPE_PORT;
sai_int32_t packet_types[2] = {
    SAI_ACL_PACKET_TYPE_IPV4,
    SAI_ACL_PACKET_TYPE_NON_IP };
uint32_t n = 0;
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

/* Check attribute support */
use_list = (sai_query_attribute_capability(
                switch_id,
                SAI_OBJECT_TYPE_ACL_TABLE,
                SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST,
                &capability) == SAI_STATUS_SUCCESS) &&
           capability.create_implemented;

if (use_list)
{
    /* Kept last so that the fallback can drop it. */
    attrs[n].id = SAI_ACL_TABLE_ATTR_ACL_PACKET_TYPE_LIST;
    attrs[n].value.s32list.count = 2;
    attrs[n++].value.s32list.list = packet_types;
}

status = sai_acl_api->create_acl_table(&acl_table_id, switch_id, n, attrs);

if (use_list &&
    (status == SAI_STATUS_NOT_SUPPORTED ||
     SAI_STATUS_IS_ATTR_NOT_SUPPORTED(status) ||
     SAI_STATUS_IS_ATTR_NOT_IMPLEMENTED(status)))
{
    /* The list or its values are not supported: retry without the list.
     * The table is created with match-field-based derivation. */
    status = sai_acl_api->create_acl_table(&acl_table_id, switch_id, n - 1, attrs);
}

if (status != SAI_STATUS_SUCCESS)
{
    report_error(status);
}
```
