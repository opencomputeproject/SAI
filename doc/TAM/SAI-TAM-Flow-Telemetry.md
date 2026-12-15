# SAI TAM per-flow telemetry

---

| Title   | SAI TAM per-flow telemetry (TELEMETRY_TYPE_FLOW)                                    |
| ------- | ----------------------------------------------------------------------------------- |
| Authors | `Aakash Kumar S, Garvit Varshney (Marvell Technology Inc)`                          |
| Status  | In review                                                                           |
| Type    | Standards track                                                                     |
| Created | `06/07/2026`                                                                        |

---

## Overview

This proposal defines the attribute block for `SAI_TAM_TELEMETRY_TYPE_FLOW` and, separately, adds a dedicated profile object — bound to the switch by a single attribute, following the same pattern as `SAI_SWITCH_ATTR_ARS_PROFILE` — that configures hardware autonomous flow learning. The FLOW telemetry-type enum value already exists in `sai_tam_telemetry_type_t` with the header comment "All the data relevant to a given flow", but `sai_tam_tel_type_attr_t` currently defines no attributes for it — it is a declared category with no operational specification.

Per-flow telemetry is a distinct capability from object-counter telemetry (`SAI_TAM_TELEMETRY_TYPE_COUNTER_SUBSCRIPTION`): the unit is a flow (identified by a classification key), not a named object (identified by OID). This proposal fills in the FLOW attribute block so that SAI TAM can carry per-flow telemetry. Flows can be populated from one of two mutually exclusive sources: operator-configured (an ACL entry with an action referencing the enclosing TAM object) or hardware auto-learned (the ASIC autonomously identifies flows from live traffic, when enabled at the switch level). Only one source can be active on a switch at a time. `COUNTER_SUBSCRIPTION` is not modified.

## Requirements

- Enable per-flow packet/byte streaming through the existing TAM report/collector chain, using IPFIX records.
- Support operator-configured per-flow monitoring via the existing `SAI_ACL_ENTRY_ATTR_ACTION_TAM_OBJECT` mechanism (no new ACL attribute required).
- Support hardware autonomous flow learning as an independent, switch-level capability that operators can enable or disable at runtime.
- Express operator policy at the intent layer (aging time) — not at the implementation-mechanism layer.
- Leave the internal mechanism by which the implementation learns, ages, or reclaims flows unspecified.
- Do not modify `SAI_TAM_TELEMETRY_TYPE_COUNTER_SUBSCRIPTION` or the existing event-side flow telemetry (`SAI_TAM_EVENT_TYPE_FLOW_STATE / _WATCHLIST / _TCPFLAG`).
- Keep the two flow sources mutually exclusive, so that no cross-source deduplication or precedence arbitration is needed.

## Design summary

The proposal decouples two concerns that were previously entangled:

- **Per-flow telemetry configuration** lives on the FLOW tel_type. It says "produce per-flow IPFIX records and wire them through this report chain." The emit cadence is not a FLOW-specific attribute; it reuses the existing `SAI_TAM_REPORT` interval (see Reporting cadence).
- **Hardware autonomous flow learning** lives on a dedicated `SAI_OBJECT_TYPE_TAM_FLOW_AUTO_LEARN_PROFILE` object, bound to the switch by a single `SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE` attribute — the same shape as `SAI_SWITCH_ATTR_ARS_PROFILE` / `sai_ars_profile_attr_t`, to avoid adding another block of switch-level attributes for what is really one cohesive, optional capability. It is a HW-plane capability, independent of any specific telemetry configuration. Binding a non-null profile is the enable signal — there is no separate enable attribute; the default (`SAI_NULL_OBJECT_ID`) is disabled. Learned flows are fanned out uniformly to every FLOW tel_type configured on the switch; auto-learn behavior is not independently configurable per tel_type.

Flows populated into a FLOW tel_type come from exactly one of two sources, selected by what the operator configures:

- **Operator-configured flows** appear when the operator creates ACL entries with `SAI_ACL_ENTRY_ATTR_ACTION_TAM_OBJECT` pointing at the TAM object that references the FLOW tel_type. This is the existing SAI mechanism; no new ACL attribute is added.
- **HW-learned flows** appear when a non-null `SAI_TAM_FLOW_AUTO_LEARN_PROFILE` object is bound via `SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE`. The profile's attributes govern operator policy (aging, overflow) for autonomous learning.

The two sources are mutually exclusive.

## FLOW tel_type attributes

No new tel_type attributes are added. A FLOW tel_type is configured by setting `SAI_TAM_TEL_TYPE_ATTR_TAM_TELEMETRY_TYPE = SAI_TAM_TELEMETRY_TYPE_FLOW` and attaching a report chain, exactly as the existing counter-subscription tel_type does.

## Reporting cadence

Flow telemetry reuses the existing `SAI_TAM_REPORT` object for its emit cadence rather than adding a FLOW-specific interval. The FLOW tel_type's report is created with `SAI_TAM_REPORT_ATTR_TYPE = SAI_TAM_REPORT_TYPE_IPFIX` and `SAI_TAM_REPORT_ATTR_REPORT_MODE = SAI_TAM_REPORT_MODE_BULK`; `SAI_TAM_REPORT_ATTR_REPORT_INTERVAL` (with `SAI_TAM_REPORT_ATTR_REPORT_INTERVAL_UNIT`) then sets the interval at which each active flow's record is emitted. This is the same mechanism the SONiC high-frequency-telemetry path already uses (`poll_interval`, unit USEC), so no new SAI attribute or new orchestration code is required.

## TAM flow auto-learn profile

Hardware autonomous flow learning is configured through a dedicated object, `SAI_OBJECT_TYPE_TAM_FLOW_AUTO_LEARN_PROFILE`, bound to the switch by a single attribute — the same pattern already used by `SAI_SWITCH_ATTR_ARS_PROFILE` / `sai_ars_profile_attr_t`, rather than four entries directly on `sai_switch_attr_t`. Only one profile can be bound to the switch at a time.

### Switch binding

Added to `sai_switch_attr_t` in `saiswitch.h`:

```
+    /**
+     * @brief Hardware autonomous flow learning profile
+     *
+     * References a SAI_OBJECT_TYPE_TAM_FLOW_AUTO_LEARN_PROFILE object that
+     * configures hardware autonomous flow learning. When non-null, the
+     * implementation autonomously identifies new flows from live traffic
+     * and populates them into every FLOW tel_type configured on the
+     * switch, uniformly; auto-learn behavior is not independently
+     * configurable per tel_type. When null (the default), only flows
+     * explicitly bound via ACL entries with
+     * SAI_ACL_ENTRY_ATTR_ACTION_TAM_OBJECT populate FLOW tel_types; the
+     * implementation does not autonomously identify new flows.
+     *
+     * Binding a non-null profile is the enable signal; there is no
+     * separate enable attribute. The handling of flows that were already
+     * being tracked at the moment this attribute transitions to
+     * SAI_NULL_OBJECT_ID is implementation-defined.
+     *
+     * Only one profile can be bound to the switch at a time. Same shape
+     * as SAI_SWITCH_ATTR_ARS_PROFILE / sai_ars_profile_attr_t.
+     *
+     * @type sai_object_id_t
+     * @flags CREATE_AND_SET
+     * @objects SAI_OBJECT_TYPE_TAM_FLOW_AUTO_LEARN_PROFILE
+     * @allownull true
+     * @default SAI_NULL_OBJECT_ID
+     */
+    SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE,
```

### Profile object

Added to `saitam.h` as a new object type, `sai_tam_flow_auto_learn_profile_attr_t`, with its own `create`/`remove`/`set`/`get` entries in `sai_tam_api_t` (consistent with every other TAM sub-object in this file):

```
+typedef enum _sai_tam_flow_auto_learn_profile_attr_t
+{
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_START,
+
+    /**
+     * @brief Aging time in seconds for HW-learned flows
+     *
+     * A HW-learned flow idle longer than this is eligible for reclaim.
+     * A value of 0 disables idle aging: HW-learned flows are not reclaimed
+     * for being idle and are released only when the profile is unbound or
+     * removed. The default is 10 seconds. An implementation that cannot support
+     * the requested value returns SAI_STATUS_INVALID_ATTR_VALUE_0.
+     *
+     * @type sai_uint32_t
+     * @flags CREATE_AND_SET
+     * @default 10
+     */
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_AGING_TIME = SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_START,
+
+    /**
+     * @brief Overflow policy for HW-learned flows
+     *
+     * Operator intent for how an implementation behaves when it cannot
+     * admit a newly seen flow because per-flow auto-learn capacity is
+     * exhausted. The cause of overflow is implementation-specific; the
+     * policy response is expressed as an observable outcome.
+     *
+     * SAI_TAM_FLOW_AUTO_LEARN_PROFILE_OVERFLOW_POLICY_REJECT_NEW is the default and is the
+     * baseline behavior every implementation supports. An implementation
+     * that cannot honor a requested policy returns
+     * SAI_STATUS_ATTR_NOT_SUPPORTED_0 on set.
+     *
+     * @type sai_tam_flow_auto_learn_profile_overflow_policy_t
+     * @flags CREATE_AND_SET
+     * @default SAI_TAM_FLOW_AUTO_LEARN_PROFILE_OVERFLOW_POLICY_REJECT_NEW
+     */
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_OVERFLOW_POLICY,
+
+    /**
+     * @brief Count of flow learn attempts rejected due to capacity exhaustion
+     *
+     * @type sai_uint64_t
+     * @flags READ_ONLY
+     */
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_FAILURES,
+
+    /**
+     * @brief End of Attributes
+     */
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_END,
+
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_CUSTOM_RANGE_START = 0x10000000,
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_CUSTOM_RANGE_END
+
+} sai_tam_flow_auto_learn_profile_attr_t;
```

## Overflow policy type

The following enum is added to `saitypes.h`. Policies are expressed as observable outcomes; the internal capacity model is implementation-defined — keeping the contract vendor-neutral.

```
+/**
+ * @brief TAM per-flow auto-learn overflow policy
+ */
+typedef enum _sai_tam_flow_auto_learn_profile_overflow_policy_t
+{
+    /**
+     * @brief Preserve existing flows; reject the new flow
+     *
+     * Flows already being tracked continue unchanged. Visibility of the
+     * new flow is lost until aging frees capacity, and
+     * SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_FAILURES is incremented.
+     */
+    SAI_TAM_FLOW_AUTO_LEARN_PROFILE_OVERFLOW_POLICY_REJECT_NEW,
+
+    /*
+     * This enum can be extended with additional values in future
+     * proposals as vendor capabilities converge.
+     */
+} sai_tam_flow_auto_learn_profile_overflow_policy_t;
```

## IPFIX record schema

The FLOW tel_type's IPFIX templates are generated by the implementation and retrievable via the existing `SAI_TAM_TEL_TYPE_ATTR_IPFIX_TEMPLATES` attribute. Two kinds of record are exported, each with its own template.

**Periodic flow record** (the standard IPv4 and IPv6 templates). Carried per active flow, per interval:

- Flow key values (one Information Element per key field). The specific fields are determined by the implementation and advertised in the template. For operator-configured flows, the keys correspond to the referencing ACL entry's match fields; for HW-learned flows, the keys correspond to whatever the implementation keys on autonomously.
- Statistics (packet count and byte count at minimum; additional per-flow counters if the implementation supports them and includes them in the advertised template).
- Flow start and end times (`flowStartMilliseconds` IE 152 and `flowEndMilliseconds` IE 153): the time of the first and of the last packet of the flow seen so far.
- Flow-end reason (`flowEndReason`, existing IANA IPFIX IE 136) on the final record of a HW-learned flow: idle timeout (HW auto-learn aging). Operator-configured (ACL) flows do not age, so they have no flow-end reason.
- IPFIX sequence number (existing RFC 7011 field) so consumers can detect gaps in the stream.

On flow termination, the implementation SHOULD emit one final record with a non-zero `flowEndReason` before releasing the flow's HW state, so that the consumer knows the flow ended and why. This is SHOULD rather than MUST because some implementations may not be able to guarantee a final record under abrupt teardown (e.g., tel_type destruction).

### Example vendor IPFIX templates (informative)

We will use IPFIX as the report format, with all numbers in the IPFIX message in network-order (Big-endian).

For more information on IPFIX, refer to the following resources:

- [Specification of the IP Flow Information Export (IPFIX) Protocol for the Exchange of Flow Information](https://datatracker.ietf.org/doc/html/rfc7011)
- [IP Flow Information Export (IPFIX) Entities](https://www.iana.org/assignments/ipfix/ipfix.xhtml)

#### IPFIX header

```mermaid
---
title: FLOW tel_type IPFIX message header
---
packet-beta
0-15: "Version = 0x000a"
16-31: "Message Length = (16 + payload) bytes"
32-63: "Export Timestamp: Seconds"
64-95: "Sequence Number, incremental modulo 2^32"
96-127: "Observation Domain ID"
```

#### Flow template

IPv4 template (`Template ID = 256`). Each field specifier is 4 bytes (16-bit Element ID + 16-bit Field Length; enterprise bit = 0):

```mermaid
---
title: Flow template, IPv4 (Template ID = 256)
---
packet-beta
0-15: "Set ID = 2"
16-31: "Set Length = (8 + 12*4) = 56 bytes"
32-47: "Template ID = 256"
48-63: "Number of Fields = 12 + vendor counters"
64-79: "Element ID = flowId (148)"
80-95: "Field Length = 8 bytes"
96-111: "Element ID = sourceIPv4Address (8)"
112-127: "Field Length = 4 bytes"
128-143: "Element ID = destinationIPv4Address (12)"
144-159: "Field Length = 4 bytes"
160-175: "Element ID = sourceTransportPort (7)"
176-191: "Field Length = 2 bytes"
192-207: "Element ID = destinationTransportPort (11)"
208-223: "Field Length = 2 bytes"
224-239: "Element ID = protocolIdentifier (4)"
240-255: "Field Length = 1 byte"
256-271: "Element ID = paddingOctets (210)"
272-287: "Field Length = 3 bytes"
288-303: "Element ID = packetDeltaCount (2)"
304-319: "Field Length = 8 bytes"
320-335: "Element ID = octetDeltaCount (1)"
336-351: "Field Length = 8 bytes"
352-367: "Element ID = droppedPacketDeltaCount (133)"
368-383: "Field Length = 8 bytes"
384-399: "Element ID = flowStartMilliseconds (152)"
400-415: "Field Length = 8 bytes"
416-431: "Element ID = flowEndMilliseconds (153)"
432-447: "Field Length = 8 bytes"
```

IPv6: `Template ID = 257`, `sourceIPv6Address`(27)/`destinationIPv6Address`(28) at 16 bytes in place of the IPv4 IEs; otherwise unchanged.

#### Flow-end template

Used only for the final record of a HW-learned flow. It has no flow key, no counters and no timestamp, so one template (`Template ID = 258`) serves IPv4 and IPv6. It carries only the flow id and the end reason:

```mermaid
---
title: Flow-end template (Template ID = 258)
---
packet-beta
0-15: "Set ID = 2"
16-31: "Set Length = (8 + 2*4) = 16 bytes"
32-47: "Template ID = 258"
48-63: "Number of Fields = 2"
64-79: "Element ID = flowId (148)"
80-95: "Field Length = 8 bytes"
96-111: "Element ID = flowEndReason (136)"
112-127: "Field Length = 1 byte"
```

The templates can grow with vendor IEs without a new Template ID; a new ID is only needed for an alternate field combination.

#### Example data records

```mermaid
---
title: Data Set layout for Template ID = 256 (generic)
---
packet-beta
0-15: "Set ID = 256 (matches the Template ID it was built from)"
16-31: "Set Length = (4 + 64 + vendor counters) bytes"
32-95: "Data 1: flowId"
96-127: "Data 2: sourceIPv4Address"
128-159: "Data 3: destinationIPv4Address"
160-175: "Data 4: sourceTransportPort"
176-191: "Data 5: destinationTransportPort"
192-199: "Data 6: protocolIdentifier"
200-223: "Data 7: paddingOctets"
224-287: "Data 8: packetDeltaCount"
288-351: "Data 9: octetDeltaCount"
352-415: "Data 10: droppedPacketDeltaCount"
416-479: "Data 11: flowStartMilliseconds"
480-543: "Data 12: flowEndMilliseconds"
```

Worked example — three successive snapshots of the same flow, one IPFIX message:

```mermaid
---
title: Example IPFIX message, Template ID = 256, three successive snapshots of one flow
---
packet-beta
0-15: "Version = 0x000a"
16-31: "Message Length = 220 bytes"
32-63: "Export Timestamp = 1735274402"
64-95: "Sequence Number = 1"
96-127: "Observation Domain ID = 0"
128-143: "Set ID = 256"
144-159: "Set Length = 68 bytes"
160-223: "flowId = 4242"
224-255: "sourceIPv4Address = 10.0.0.5"
256-287: "destinationIPv4Address = 10.0.0.10"
288-303: "sourceTransportPort = 51000"
304-319: "destinationTransportPort = 443"
320-327: "protocolIdentifier = 6 (TCP)"
328-351: "paddingOctets = 0x000000"
352-415: "Snapshot 1 packetDeltaCount = 120"
416-479: "Snapshot 1 octetDeltaCount = 15360"
480-543: "Snapshot 1 droppedPacketDeltaCount = 0"
544-607: "flowStartMilliseconds = 1735274400000"
608-671: "Snapshot 1 flowEndMilliseconds = 1735274400500"
672-687: "Set ID = 256"
688-703: "Set Length = 68 bytes"
704-767: "flowId = 4242"
768-799: "sourceIPv4Address = 10.0.0.5"
800-831: "destinationIPv4Address = 10.0.0.10"
832-847: "sourceTransportPort = 51000"
848-863: "destinationTransportPort = 443"
864-871: "protocolIdentifier = 6 (TCP)"
872-895: "paddingOctets = 0x000000"
896-959: "Snapshot 2 packetDeltaCount = 118"
960-1023: "Snapshot 2 octetDeltaCount = 15104"
1024-1087: "Snapshot 2 droppedPacketDeltaCount = 0"
1088-1151: "flowStartMilliseconds = 1735274400000"
1152-1215: "Snapshot 2 flowEndMilliseconds = 1735274401000"
1216-1231: "Set ID = 256"
1232-1247: "Set Length = 68 bytes"
1248-1311: "flowId = 4242"
1312-1343: "sourceIPv4Address = 10.0.0.5"
1344-1375: "destinationIPv4Address = 10.0.0.10"
1376-1391: "sourceTransportPort = 51000"
1392-1407: "destinationTransportPort = 443"
1408-1415: "protocolIdentifier = 6 (TCP)"
1416-1439: "paddingOctets = 0x000000"
1440-1503: "Snapshot 3 packetDeltaCount = 125"
1504-1567: "Snapshot 3 octetDeltaCount = 16000"
1568-1631: "Snapshot 3 droppedPacketDeltaCount = 2"
1632-1695: "flowStartMilliseconds = 1735274400000"
1696-1759: "Snapshot 3 flowEndMilliseconds = 1735274401500"
```

- Three 68-byte Data Sets back-to-back after one 16-byte header: `Message Length = 220 bytes`.
- Key fields repeat unchanged each snapshot (RFC 7011); only the counters and the flow end time change per interval.

Worked example — the flow-end record of a HW-learned flow (idle timeout), one IPFIX message:

```mermaid
---
title: Example IPFIX message, Template ID = 258, flow-end record
---
packet-beta
0-15: "Version = 0x000a"
16-31: "Message Length = 29 bytes"
32-63: "Export Timestamp = 1735274403"
64-95: "Sequence Number = 2"
96-127: "Observation Domain ID = 0"
128-143: "Set ID = 258"
144-159: "Set Length = 13 bytes"
160-223: "flowId = 4242"
224-231: "flowEndReason = 1 (idle timeout)"
```

- One 13-byte Data Set after the 16-byte header: `Message Length = 29 bytes`. The consumer closes `flowId = 4242` and finalizes the totals it accumulated from the periodic records.

## Cleanup semantics

Stated as a semantic contract, not a prescribed mechanism:

- **HW-learned flows — idle reclaim.** A HW-learned flow idle for longer than the bound profile's `SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_AGING_TIME` must eventually be reclaimed. An `AGING_TIME` of 0 disables idle reclaim. The flow-end record's `flowEndReason` indicates idle timeout. The detection interval and mechanism are implementation-defined.
- **HW-learned flows — capacity exhaustion.** When the implementation cannot admit a new flow because per-flow capacity is exhausted, behavior follows the bound profile's `SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_OVERFLOW_POLICY`. Under `REJECT_NEW` (the default, and currently the only defined policy), the new flow is not learned, existing flows continue unchanged, and `SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_FAILURES` is incremented so operators can observe the rejection rate.
- **HW-learned flows — auto-learn disable.** When `SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE` transitions to `SAI_NULL_OBJECT_ID` (or the bound profile object is removed), the implementation stops autonomously identifying new flows. The handling of HW-learned flows that were already being tracked at that moment is implementation-defined.
- **Operator-configured flows — operator-driven.** Flows exist as long as their defining ACL entries exist. Removal of an ACL entry (or clearing its `ACTION_TAM_OBJECT` action) ends that flow's monitoring; no flow-end record is defined for operator-configured flows. They do not age; the operator owns their lifetime.
- **Tel_type destruction.** When the application removes the FLOW tel_type object, all state the implementation was maintaining for that tel_type must be released. Whether a final-record burst precedes destruction is implementation-defined; consumers must not depend on it.

## Sample workflow

The following sequences show HW auto-learn mode and operator-configured mode. The two modes are mutually exclusive: use either "Enable HW autonomous flow learning" or "Operator-configured flows" after the common setup, not both.

### Common setup — TAM report and tel_type

1. Create Transport and Collector objects (existing TAM machinery, not shown).

2. Create a report object (for example, of type `SAI_TAM_REPORT_TYPE_IPFIX`).

```
count = 0;
attr_list[count].id = SAI_TAM_REPORT_ATTR_TYPE;
attr_list[count].value.s32 = SAI_TAM_REPORT_TYPE_IPFIX;
count++;
attr_list[count].id = SAI_TAM_REPORT_ATTR_REPORT_MODE;
attr_list[count].value.s32 = SAI_TAM_REPORT_MODE_BULK;
count++;
attr_list[count].id = SAI_TAM_REPORT_ATTR_REPORT_INTERVAL;
attr_list[count].value.u32 = 500000;    /* emit cadence */
count++;
attr_list[count].id = SAI_TAM_REPORT_ATTR_REPORT_INTERVAL_UNIT;
attr_list[count].value.s32 = SAI_TAM_REPORT_INTERVAL_UNIT_USEC;    /* 500 ms */
count++;

rc = tam_api_p->create_tam_report(&tam_report_id, switch_id, count, attr_list);
```

3. Create a FLOW tel_type. The tel_type is the same regardless of how flows will be populated.

```
count = 0;
attr_list[count].id = SAI_TAM_TEL_TYPE_ATTR_TAM_TELEMETRY_TYPE;
attr_list[count].value.s32 = SAI_TAM_TELEMETRY_TYPE_FLOW;
count++;
attr_list[count].id = SAI_TAM_TEL_TYPE_ATTR_REPORT_ID;
attr_list[count].value.oid = tam_report_id;
count++;

rc = tam_api_p->create_tam_tel_type(&tam_tel_type_id, switch_id, count, attr_list);
```

4. Create a TAM telemetry object for the tel_type and the collector, put it in a TAM object, and bind that to the switch, as for COUNTER_SUBSCRIPTION telemetry (see `SAI-Proposal-TAM-stream-telemetry.md`).

```
count = 0;
attr_list[count].id = SAI_TAM_TELEMETRY_ATTR_TAM_TYPE_LIST;
attr_list[count].value.objlist.count = 1;
attr_list[count].value.objlist.list = &tam_tel_type_id;
count++;
attr_list[count].id = SAI_TAM_TELEMETRY_ATTR_COLLECTOR_LIST;
attr_list[count].value.objlist.count = 1;
attr_list[count].value.objlist.list = &tam_collector_id;
count++;

rc = tam_api_p->create_tam_telemetry(&tam_telemetry_id, switch_id, count, attr_list);

count = 0;
attr_list[count].id = SAI_TAM_ATTR_TELEMETRY_OBJECTS_LIST;
attr_list[count].value.objlist.count = 1;
attr_list[count].value.objlist.list = &tam_telemetry_id;
count++;
bind_point_types[0] = SAI_TAM_BIND_POINT_TYPE_SWITCH;
attr_list[count].id = SAI_TAM_ATTR_TAM_BIND_POINT_TYPE_LIST;
attr_list[count].value.s32list.count = 1;
attr_list[count].value.s32list.list = bind_point_types;
count++;

rc = tam_api_p->create_tam(&tam_id, switch_id, count, attr_list);

/* Bind: read the TAM objects already bound to the switch, append this one, set the list back. */
attr.id = SAI_SWITCH_ATTR_TAM_OBJECT_ID;
attr.value.objlist.count = MAX_TAM_OBJECTS;
attr.value.objlist.list = tam_obj_list;
rc = switch_api_p->get_switch_attribute(switch_id, 1, &attr);

tam_obj_list[attr.value.objlist.count++] = tam_id;
rc = switch_api_p->set_switch_attribute(switch_id, &attr);
```

5. Set `SAI_TAM_TEL_TYPE_ATTR_STATE` to `SAI_TAM_TEL_TYPE_STATE_CREATE_CONFIG`, then query the IPFIX templates the implementation will use. The existing `SAI_TAM_TEL_TYPE_ATTR_IPFIX_TEMPLATES` attribute returns the FLOW-mode record templates once the configuration has been generated.

```
attr.id = SAI_TAM_TEL_TYPE_ATTR_IPFIX_TEMPLATES;
attr.value.u8list.list = template_buf;
attr.value.u8list.count = sizeof(template_buf);

rc = tam_api_p->get_tam_tel_type_attribute(tam_tel_type_id, 1, &attr);
```

### Enable HW autonomous flow learning

6. Create a `SAI_TAM_FLOW_AUTO_LEARN_PROFILE` object and bind it to the switch. This is independent of any FLOW tel_type — it is a switch-wide capability that, once bound, causes the implementation to autonomously identify flows.

```
count = 0;
attr_list[count].id = SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_AGING_TIME;
attr_list[count].value.u32 = 10;        /* 10 s idle timeout */
count++;

rc = tam_api_p->create_tam_flow_auto_learn_profile(&tam_flow_auto_learn_profile_id, switch_id, count, attr_list);

attr.id = SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE;
attr.value.oid = tam_flow_auto_learn_profile_id;
rc = switch_api_p->set_switch_attribute(switch_id, &attr);
```

7. Periodically read the profile's learn-failure count to observe rejection rate.

```
attr.id = SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_FAILURES;
rc = tam_api_p->get_tam_flow_auto_learn_profile_attribute(tam_flow_auto_learn_profile_id, 1, &attr);
/* attr.value.u64 = cumulative count of rejected learn attempts */
```

8. To disable HW auto-learn later, unbind the profile by setting the switch attribute back to `SAI_NULL_OBJECT_ID` (optionally followed by removing the profile object). The handling of currently-tracked HW-learned flows at that moment is implementation-defined.

```
attr.id = SAI_SWITCH_ATTR_TAM_FLOW_AUTO_LEARN_PROFILE;
attr.value.oid = SAI_NULL_OBJECT_ID;
rc = switch_api_p->set_switch_attribute(switch_id, &attr);
```

### Operator-configured flows

To monitor specific flows the operator defines (only while HW auto-learn is not enabled):

9. Create an ACL table with `SAI_ACL_ACTION_TYPE_TAM_OBJECT` in its allowed action list.

```
count = 0;
action_list[0] = SAI_ACL_ACTION_TYPE_TAM_OBJECT;
attr_list[count].id = SAI_ACL_TABLE_ATTR_ACL_ACTION_TYPE_LIST;
attr_list[count].value.s32list.list = action_list;
attr_list[count].value.s32list.count = 1;
count++;
/* ... other standard ACL table attributes (stage, bind points, match fields) ... */

rc = acl_api_p->create_acl_table(&acl_table_oid, switch_id, count, attr_list);
```

10. Add ACL entries, each with the `TAM_OBJECT` action pointing at the TAM object. Each such entry defines one monitored flow.

```
count = 0;
attr_list[count].id = SAI_ACL_ENTRY_ATTR_TABLE_ID;
attr_list[count].value.oid = acl_table_oid;
count++;
attr_list[count].id = SAI_ACL_ENTRY_ATTR_FIELD_SRC_IP;
attr_list[count].value.aclfield.enable = true;
attr_list[count].value.aclfield.data.ip4 = 0x0a000001;
attr_list[count].value.aclfield.mask.ip4 = 0xffffffff;
count++;
/* ... other match fields defining this flow ... */

attr_list[count].id = SAI_ACL_ENTRY_ATTR_ACTION_TAM_OBJECT;
attr_list[count].value.aclaction.parameter.oid = tam_id;
attr_list[count].value.aclaction.enable = true;
count++;

rc = acl_api_p->create_acl_entry(&acl_entry_oid, switch_id, count, attr_list);
```

The ACL entry's action tells the implementation "monitor this flow under the referenced TAM object's policy." Removing the entry (or clearing its action) ends that flow's monitoring; no flow-end record is emitted for operator-configured flows.

## Capability and availability

- Support for the FLOW tel_type and the auto-learn profile is discoverable with the existing `sai_query_attribute_capability()`.
- No new CRM or availability attribute is added, because the number of flows an implementation can hold is implementation-specific. Rejected learn attempts are exposed by `SAI_TAM_FLOW_AUTO_LEARN_PROFILE_ATTR_FAILURES`.

## Composition with existing TAM machinery

- The FLOW tel_type binds through existing TAM machinery (`SAI_TAM_ATTR_TELEMETRY_OBJECTS_LIST` on the parent TAM object, bound at `SAI_TAM_BIND_POINT_TYPE_SWITCH` by default). No new bind-point type is introduced.
- Operator-configured flows use `SAI_ACL_ENTRY_ATTR_ACTION_TAM_OBJECT`, which already exists in `saiacl.h`. No new ACL attribute or action type is introduced by this proposal.
- The FLOW tel_type coexists with the existing event-side flow telemetry (`SAI_TAM_EVENT_TYPE_FLOW_STATE / _WATCHLIST / _TCPFLAG`). The two paths are independent and composable.
- `SAI_TAM_TELEMETRY_TYPE_COUNTER_SUBSCRIPTION` is unchanged; it continues to serve object-counter telemetry (PORT / QUEUE / BUFFER_POOL / INGRESS_PRIORITY_GROUP).