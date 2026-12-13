PoE Port SAI Enhancements


| Title       | PoE Port SAI Enhancements — Dynamic Allocation |
| ----------- | -------------------------------------------------- |
| Authors     | Daniela Murin, Shira Ezra, Liran Pollak, Gai Nachum (Marvell)                          |
| Status      | In review                                                    |
| Type        | Standards track                                              |
| Created     | 09/07/2026                                                   |
| SAI-Version | 1.19                                                         |


## Purpose

This document proposes **dynamic power allocation**, extending the base [SAI-Proposal-PoE.md](SAI-Proposal-PoE.md) API with the PoE port attributes needed for runtime power programming on top of the base PoE SAI.

The attribute definitions are in `inc/saipoe.h` and `inc/saitypes.h`. The C types below match those definitions.

**Perpetual PoE** is **not** a new SAI attribute. Keeping PD power across a control-plane restart is a **warm-boot / NOS** behavior only (see below).

## Overview

The base PoE SAI defines device, PSE, and port objects with admin state, power limits, priority, consumption, and status. That is sufficient for basic enable/disable and static configuration. It does not cover runtime power allocation: the NOS learns what a PD wants (e.g. via LLDP), programs a requested allocation, and reads back what the PSE actually allocated.

These extensions add **3 new PoE port attributes** in `saipoe.h` (and supporting types in `saitypes.h`) without changing the existing object model.

## Abbreviations


| Term     | Definition                              |
| -------- | --------------------------------------- |
| PSE      | Power Sourcing Equipment                |
| PD       | Powered Device                          |
| LLDP     | Link Layer Discovery Protocol           |
| AF/AT/BT | 802.3af, 802.3at, 802.3bt power classes |


## New attributes

All new attributes extend `sai_poe_port_attr_t` on `SAI_OBJECT_TYPE_POE_PORT`.

### Dynamic power allocation

The NOS sets a dynamic power request in milliwatts and reads back the hardware-reported allocation, plus a configurable negotiation source. The mechanism is **not tied to any single protocol**—the same attributes apply whether the request comes from operator policy, a platform agent, or LLDP.


| Attribute                                    | Access           | Semantics |
| -------------------------------------------- | ---------------- | --------- |
| `SAI_POE_PORT_ATTR_POWER_NEGOTIATION_SOURCE` | `CREATE_AND_SET` | Which mechanism drives negotiation (`sai_poe_port_power_negotiation_source_t`). |
| `SAI_POE_PORT_ATTR_POWER_DYNAMIC_REQUEST`    | `CREATE_AND_SET` | Requested allocation (mW). `@default internal`: min(port `SAI_POE_PORT_ATTR_POWER_LIMIT`, physical classification). After a set, the request is min(port `SAI_POE_PORT_ATTR_POWER_LIMIT`, the set milliwatt value). |
| `SAI_POE_PORT_ATTR_POWER_ALLOCATED`  | Read-only        | Hardware-granted active allocation (mW). |


**Contract (dynamic allocation):** `SAI_POE_PORT_ATTR_POWER_DYNAMIC_REQUEST` is the allocation the NOS asked for, in milliwatts. Its default is **internal**: min(port `SAI_POE_PORT_ATTR_POWER_LIMIT`, physical classification), not 0. After a set, the request is min(port `SAI_POE_PORT_ATTR_POWER_LIMIT`, the set milliwatt value). Until the NOS writes a request, switching the source to `DYNAMIC_REQUEST` keeps that default. `SAI_POE_PORT_ATTR_POWER_ALLOCATED` is the allocation the PSE actually granted, in milliwatts. The two are independent and may differ: the request is the intent, and the allocated value is what hardware applied. Which value `POWER_ALLOCATED` reports depends on `SAI_POE_PORT_ATTR_POWER_NEGOTIATION_SOURCE`. When the source is `PHYSICAL_CLASSIFICATION`, it reports the classification grant. When the source is `DYNAMIC_REQUEST`, it reports the grant that followed the dynamic request (or min(`POWER_LIMIT`, physical classification) if the request was never written).

#### Power negotiation source

Operator policy for `SAI_POE_PORT_ATTR_POWER_NEGOTIATION_SOURCE`. Selects which mechanism drives power negotiation on the port.

```
typedef enum _sai_poe_port_power_negotiation_source_t
{
    SAI_POE_PORT_POWER_NEGOTIATION_SOURCE_PHYSICAL_CLASSIFICATION,
    SAI_POE_PORT_POWER_NEGOTIATION_SOURCE_DYNAMIC_REQUEST,
} sai_poe_port_power_negotiation_source_t;
```


| Value                     | Meaning |
| ------------------------- | ------- |
| `PHYSICAL_CLASSIFICATION` | IEEE 802.3af/at/bt physical-layer classification determined the outcome |
| `DYNAMIC_REQUEST`         | Dynamic power request determined the outcome (e.g. LLDP or operator-programmed allocation) |


### Perpetual PoE — warm boot only

Keeping power to connected PDs across a control-plane restart ("perpetual PoE") is supported only on **warm boot** at the platform/NOS layer. Compliant PoE implementations preserve port delivery when the host follows the documented warm-restart sequence.

A **regular reboot or shutdown** does **not** support perpetual PoE — all PoE ports are powered down. 

## End-to-end example: LLDP power upgrade

```
/* 0. After link-up: HW classified the PD. LLDP must advertise that grant. */
attr.id = SAI_POE_PORT_ATTR_POWER_NEGOTIATION_SOURCE;
sai_poe_api->get_poe_port_attribute(poe_port_id, 1, &attr);
/* PHYSICAL_CLASSIFICATION */

attr.id = SAI_POE_PORT_ATTR_POWER_ALLOCATED;
sai_poe_api->get_poe_port_attribute(poe_port_id, 1, &attr);
/* e.g. 15400 mW from class — NOS puts this in the LLDP TLV it sends */

/* 1. Set POWER_DYNAMIC_REQUEST first (e.g. 10000 mW). The request
 *    becomes min(POWER_LIMIT, the set milliwatt value). Delivery
 *    stays on the classification grant. */
attr.id = SAI_POE_PORT_ATTR_POWER_DYNAMIC_REQUEST;
attr.value.u32 = 10000;
sai_poe_api->set_poe_port_attribute(poe_port_id, &attr);

/* 2. Switch negotiation source to apply the request. */
attr.id = SAI_POE_PORT_ATTR_POWER_NEGOTIATION_SOURCE;
attr.value.s32 = SAI_POE_PORT_POWER_NEGOTIATION_SOURCE_DYNAMIC_REQUEST;
sai_poe_api->set_poe_port_attribute(poe_port_id, &attr);

/* 3. Read back what hardware actually granted. */
attr.id = SAI_POE_PORT_ATTR_POWER_ALLOCATED;
sai_poe_api->get_poe_port_attribute(poe_port_id, 1, &attr);
/* e.g. 10000, or POWER_LIMIT if that is smaller */
```
