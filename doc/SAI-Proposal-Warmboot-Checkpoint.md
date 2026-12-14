# SAI Proposal: On-Demand Warmboot Checkpoint and Readiness


| Field   | Value                                                          |
| ------- | -------------------------------------------------------------- |
| Title   | SAI Attributes for On-Demand Warmboot Checkpoint and Readiness |
| Authors | Gokul CG (Marvell)                                             |
| Status  | Draft                                                          |
| Type    | Standards Track                                                |
| Created | 2026-07-29                                                     |
| Updated | 2026-12-04                                                     |


## Problem statement

### Current SAI warmboot flow

The existing SAI warmboot mechanism is designed around a graceful, planned restart sequence:

```
1. Set SAI_SWITCH_ATTR_RESTART_WARM = TRUE   (signal warm restart intent)
2. Call sai_remove_switch()                  (triggers state export)
3. Reboot / restart the SAI process
4. Call sai_create_switch() with
   SAI_SWITCH_ATTR_WARM_RECOVER = TRUE       (triggers state import)
```

This flow works correctly for **planned, graceful restarts** where the control plane has foreknowledge of the restart event and can execute an orderly shutdown.

### Graceful-only state persistence

The state export is triggered exclusively inside `sai_remove_switch()`. **State is only saved if the control plane reaches that step in an orderly manner.**

In practice, control planes fail in ways that prevent orderly shutdown:

- **Process crash** — the SAI process terminates abnormally before `sai_remove_switch()` is called.
- **System crash or kernel panic** — the entire OS crashes without executing any cleanup.
- **Power loss or hardware failure** — the supervisor card loses power or is forcibly removed (OIR).
- **Watchdog-triggered reboot** — a hardware or software watchdog resets the CPU without invoking any software shutdown path.

In all of these cases, the SAI warmboot state file may never be written, leaving the system with no state to recover from.

### Unusable or missing checkpoints

Even when a checkpoint file exists, it may not be safe to recover from. A checkpoint may be truncated or corrupted, written by an incompatible SAI/SDK version, captured against a different hardware or pipeline profile, or simply absent.

The NOS needs the recovery attempt to **fail deterministically with a specific reason** rather than a partial restore of SAI state from a bad checkpoint, so it can cleanly fall back to cold boot.

### Warmboot on a different control-plane entity (HA)

Modern high-availability platforms deploy redundant control-plane entities (dual supervisors, redundant route processors, or equivalent):

- A standby control-plane entity runs in parallel, ready to take over.
- On failure of the active entity, the standby assumes control.
- **Recovery (warmboot import) occurs on the standby**, a separate node with its own OS, file system, and memory.
- The standby has no direct access to the active entity's local file system or memory.

The current SAI warmboot design assumes the **same entity** exports and later imports the state. In dual-supervisor HA, the standby must import from a checkpoint replicated by the active supervisor.


## Overview

This document proposes extensions to `sai_switch_attr_t` that make SAI warmboot robust in real deployments. They apply to **same-control-plane** process restart as well as high-availability (HA) platforms. The attributes are **motivated for external PHY** (for example [HMUX](hmux/HMUX-Overview.md) dual-supervisor switchover). Implementations that do not support them return `SAI_STATUS_NOT_SUPPORTED`.

1. **On-demand checkpoint** — `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` is a NOS-chosen `sai_uint64_t` save ID. On a running switch, `set(N)` (`N != 0`) persists warmboot state without `sai_remove_switch()`. At warm `sai_create_switch()`, the same attribute is the **expected** blob ID (validate only; it does not take a new snapshot). `get` returns the last **committed** ID (`0` if none).
2. **Checkpoint status** — `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS` reports either persisted-checkpoint health on a **running** switch or the **latched outcome** of the last warm `sai_create_switch()` on this instance (see [Checkpoint status semantics](#checkpoint-status-semantics)); mandatory when profile policy `cold` is supported.

Well-run HA designs should **rarely** hit invalid or missing checkpoints (checkpoint on config change plus sync). Invalid checkpoint handling remains defined for robustness; normal failover paths restore SAI state from the checkpoint on the standby.

### Requirements

1. **Non-destructive save** — state save must be possible without calling `sai_remove_switch()`, leaving the switch in normal forwarding operation.
2. **On-demand save** — the NOS or orchestration layer must be able to initiate a save at any time (periodically, before maintenance, or on a config-change event), supplying a unique non-zero ID for that save.
3. **Recoverable state** — a subsequent `sai_create_switch()` with `SAI_SWITCH_ATTR_WARM_RECOVER=TRUE` must be able to restore SAI state from the checkpoint (`SAI_SWITCH_ATTR_WARM_RECOVER` semantics).
4. **Checkpoint restore scope** — restore SAI state as of the last committed checkpoint. Optionally, non-zero `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` at warm create (HA standby) verifies the blob ID matches that value (the same ID the HA active used in `set`).
5. **No data-plane impact during checkpoint** — the save must not tear down the switch, reset the forwarding pipeline, or stop forwarding. The checkpoint is a point-in-time snapshot; configuration changes during an in-flight save appear only after the next successful commit.
6. **Deterministic recovery result** — a warm-recovery attempt against an invalid or missing checkpoint must fail (or self-heal per profile policy) with a specific, machine-readable reason, never a partial restore of SAI state.
7. **Non-disruptive warm boot** — `SAI_SWITCH_ATTR_WARM_RECOVER=TRUE` must not trigger a hardware reset or re-init of the forwarding pipeline.
8. **Discoverability** — optional attributes must be detected with `sai_query_attribute_capability()` after a switch object exists; they must not be inferred from operation success alone.
9. **HA roles** — HA **active** / **standby** terminology is defined in [HMUX Overview](hmux/HMUX-Overview.md#terminology-ha-active-and-ha-standby). Replicating the checkpoint blob and ID between supervisors is a platform/NOS responsibility.


## New SAI changes

This proposal adds the following to the SAI API:

| Change | Name |
| ------ | ---- |
| Switch attribute | `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` |
| Switch attribute | `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS` |
| Enum type | `sai_warm_boot_checkpoint_status_t` |
| Status code | `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` |
| Profile key | `SAI_KEY_WARM_BOOT_ON_INVALID_CHECKPOINT` (`abort` default, or `cold`) |

Two new `sai_switch_attr_t` values are backed by one enum type, one typed `sai_create_switch()` status code, and one optional profile key so restore of SAI state from the checkpoint on the HA standby is deterministic.


## Explain the new SAI changes

### `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT`

```c
/**
 * @brief On-demand checkpoint: set unique ID to save, get last committed ID
 *
 * The NOS must use a unique non-zero ID for each save. Repeating the last
 * committed ID is an error.
 *
 * @type sai_uint64_t
 * @flags CREATE_AND_SET
 * @default 0
 */
SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT,
```

The NOS chooses the save ID and passes it as this attribute value. The NOS **MUST** use a unique non-zero ID for every save.

| Call | Meaning of `N` |
| ---- | -------------- |
| `set(N)` with `N != 0` on a running switch | Start a checkpoint **tagged** with unique ID `N`. The ID is stored in the blob. Repeating the last committed ID is an error. |
| `set(0)` | No-op: does not start, cancel, or change a save; does not change `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS`. |
| `create_switch(..., SAI_SWITCH_ATTR_WARM_RECOVER=TRUE, N)` with `N != 0` | **Do not** take a snapshot. Verify the blob to restore from has ID `N`. |
| `create` with `N = 0` | Skip ID verification. |
| `get` | Last **committed** ID (`0` if no checkpoint has been committed). Do not return an in-flight `N` while `STATUS` is `IN_PROGRESS`. |

`set()` returns when the operation is **accepted**; poll `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS` until it is not `SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS` to detect completion. Persistence may be synchronous or asynchronous (implementation-defined). There is **no** SAI notification for checkpoint completion.

The last committed checkpoint remains the recoverable snapshot until a new save has completed and is available. A failed or in-progress write MUST NOT replace or delete that last good snapshot.

**Uniqueness:** the NOS MUST pass a **new** non-zero `N` for every save. Repeating the current committed ID is **not valid** and MUST return an error (`SAI_STATUS_INVALID_ATTR_VALUE`). Uniqueness across retries and peers is a NOS responsibility.

### `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS`

```c
/**
 * @brief Checkpoint persistence status or latched warm-create outcome.
 *
 * @type sai_warm_boot_checkpoint_status_t
 * @flags READ_ONLY
 */
SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS,
```

The NOS obtains this value only via `get_switch_attribute()` (poll). This proposal does not define a switch notification callback for checkpoint save or readiness.

`SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` at default `0` (idle) does **not** imply a particular `STATUS`. `STATUS` is the health of the last committed blob (or latched warm-create outcome), independent of the last `set(0)`.

#### Checkpoint status semantics

`SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS` is one attribute with **two contexts** (not two stored states on one switch):


| Context                    | When                                                                                   | What `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)` reports                                                                                                                                                                                                                                                                                                 |
| -------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Checkpoint persistence** | Running switch (taking checkpoints)                                                    | Health of the **last committed** on-disk checkpoint (`SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID`, `SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS`, `SAI_WARM_BOOT_CHECKPOINT_STATUS_NOT_FOUND`, …).                                                                                                                                                                     |
| **Warm create outcome**    | After successful `sai_create_switch(..., SAI_SWITCH_ATTR_WARM_RECOVER=TRUE)` on **this** instance | **Latched** result of that create: `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID` if SAI state was restored from the checkpoint. With profile policy `cold`, any other enumerator means restore from the checkpoint was refused and this create used cold fallback; the value is the **cause**. Held until the next successful `set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT)` with `N != 0` on this instance. With policy `abort`, create fails and there is no switch object (see below). |


**Example (ID mismatch):** A running switch may still see `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID` for its stored blob while `sai_create_switch()` with a wrong `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` returns `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` without a partial restore of SAI state.

`SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS` applies to **checkpoint save** on the running switch, not to warm `create_switch()` completion.

#### Enum values

With policy `cold`, `STATUS != SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID` after a successful create means fallback; the enumerator is the cause.


| Enumerator | Typical context |
| ---------- | ----------------- |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID` | Last committed checkpoint is healthy, or last warm create restored SAI state from the checkpoint. |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_NOT_FOUND` | No checkpoint on storage, or policy `cold` create found no blob to restore from. |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_INVALID` | Running switch: snapshot is not valid or not current; take a new checkpoint. |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS` | Running switch: asynchronous checkpoint save. |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_CHECKSUM_MISMATCH` | Restore from the checkpoint refused: integrity check failed (policy `cold`). |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_VERSION_INCOMPATIBLE` | Restore from the checkpoint refused: version mismatch (policy `cold`). |
| `SAI_WARM_BOOT_CHECKPOINT_STATUS_PROFILE_MISMATCH` | Restore from the checkpoint refused: hardware or pipeline profile mismatch (policy `cold`). |

**Policy `abort`:** `sai_create_switch()` returns `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` for every refuse reason (missing blob, checksum, version, profile, or ID mismatch). No switch object is created, so `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)` is not available. The API error is **not** differentiated by cause. Fine-grained reason is **implementation log only**.

#### Checkpoint completion

- `set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT, N)` with `N != 0` may complete persistence synchronously or asynchronously.
- SAI does not signal checkpoint save completion through an event or notification attribute. The NOS MUST poll `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)`.
- NOS MUST NOT treat `SUCCESS` from `set` as “checkpoint committed.” Poll until the value is `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID`. Replicate blob + `N` only after `VALID`.
- Until that new snapshot is committed and available, the previous checkpoint remains the recoverable database.

### `sai_warm_boot_checkpoint_status_t`

```c
/**
 * @brief Attribute data for #SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS
 */
typedef enum _sai_warm_boot_checkpoint_status_t
{
    SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_NOT_FOUND,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_INVALID,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_CHECKSUM_MISMATCH,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_VERSION_INCOMPATIBLE,
    SAI_WARM_BOOT_CHECKPOINT_STATUS_PROFILE_MISMATCH,

} sai_warm_boot_checkpoint_status_t;
```

Only `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID` after a successful warm create indicates SAI state was restored from the checkpoint. Any other latched value after policy `cold` means this create used cold fallback and names the cause.

### Checkpoint ID behavior

- The NOS supplies a unique `N` on `set`; SAI stores `N` inside the warmboot checkpoint blob with SAI state.
- **Save:** `set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT, N)`, poll until `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID`. `get` after `VALID` returns `N`. For HA, replicate blob + `N` if a peer will import.
- **Restore:** `create_switch` with `SAI_SWITCH_ATTR_WARM_RECOVER=TRUE` and `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT=N` verifies the blob. `N = 0` skips the check.
- **Mismatch:** non-zero create `N` that does not match the stored checkpoint → `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` (policy `abort`).
- After SAI state is restored from the checkpoint, `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT)` is that checkpoint ID until this instance later `set`s a new unique non-zero ID.
- Before a planned warm reboot, a unique checkpoint `N` should be taken.

### `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID`

When `sai_create_switch(..., SAI_SWITCH_ATTR_WARM_RECOVER=TRUE)` is attempted against a checkpoint that is not usable, and profile policy is `abort` (default), the call returns this **single** status instead of a partial restore of SAI state:

```c
#define SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID ...
```

The same status is used for missing blob, checksum mismatch, version incompatibility, profile mismatch, and ID mismatch. The create error is **not** split by reason. Implementation **logs** may include the fine-grained cause. No switch object is created, so the NOS cannot `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)`. The NOS typically re-invokes `create_switch` for **cold boot**.

### `SAI_KEY_WARM_BOOT_ON_INVALID_CHECKPOINT`

Because `profile_get_value` is available **before** any switch object exists, the NOS may declare what SAI should do if warm recovery finds an invalid checkpoint:

```
SAI_KEY_BOOT_TYPE                         = 1        (warm)
SAI_KEY_WARM_BOOT_ON_INVALID_CHECKPOINT   = abort | cold   (default: abort)
```


| Policy            | On invalid checkpoint, `create_switch` …                           | Data plane | Returned to NOS                                                                                                                                  |
| ----------------- | ------------------------------------------------------------------ | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `abort` (default) | does not create; returns `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` | untouched  | One error for all refuse reasons; cause is **log only**. NOS typically re-calls **cold** boot or a matching `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT`. |
| `cold`            | falls back to cold boot and reprograms hardware                    | disrupted  | `SAI_STATUS_SUCCESS`; NOS **MUST** `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)`: `VALID` means SAI state was restored from the checkpoint; **any other value** means cold boot and is the cause. |


Policy `cold`, when explicitly configured, **does** fall back to cold boot as in the table above. Implementations that support policy `cold` **MUST** also implement `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS`: that create returns `SAI_STATUS_SUCCESS`, so `get(STATUS)` is the only portable way for the NOS to tell “SAI state restored from the checkpoint” from a disrupting cold boot.

If the profile key is **absent** or has an unrecognized value, SAI MUST default to `abort`. A missing or mistyped key must not silently reprogram hardware. `abort` leaves the data plane untouched so the NOS can inspect the checkpoint (present, corrupt, ID mismatch, and similar) and then choose a corrected warm create or an explicit cold boot.

### Invalid or missing checkpoint (exception path)

When `sai_create_switch(..., SAI_SWITCH_ATTR_WARM_RECOVER=TRUE)` cannot restore SAI state from the persisted checkpoint:

- Policy `abort`: the call fails with `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID`. No switch object is created. The fine-grained reason is implementation log only.
- Policy `cold`: the same create call still succeeds (`SAI_STATUS_SUCCESS`) but as a **cold boot** (fresh switch, hardware reprogrammed). The NOS must `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)`: `VALID` means SAI state was restored from the checkpoint; any other value means this create used cold boot and names why the checkpoint was not used.

### Feature discovery

```c
sai_attr_capability_t cap;
sai_status_t st;

st = sai_query_attribute_capability(switch_id, SAI_OBJECT_TYPE_SWITCH,
        SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT, &cap);
st = sai_query_attribute_capability(switch_id, SAI_OBJECT_TYPE_SWITCH,
        SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS, &cap);
```

There is **no** pre-init switch-attribute query for checkpoint contents; the HA standby relies on the typed `sai_create_switch()` result.


## Interaction with existing attributes

| Existing attribute             | Interaction                                                                                                      |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| `SAI_SWITCH_ATTR_RESTART_WARM` | Independent. `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` does not imply a planned restart. Before a planned warm reboot, a unique checkpoint `N` should be taken. |
| `SAI_SWITCH_ATTR_PRE_SHUTDOWN` | Planned warm shutdown: serialize state and leave the CPU port active for a following `sai_remove_switch()`. `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` saves and **continues** forwarding; it is not a shutdown step. |
| `SAI_SWITCH_ATTR_WARM_RECOVER` | Unchanged for checkpoint recovery. At create, `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT` is expected blob ID only. |
| `SAI_KEY_BOOT_TYPE`            | Coexists. `SAI_KEY_WARM_BOOT_ON_INVALID_CHECKPOINT` refines warm-boot behavior when the checkpoint is unusable.  |
| `SAI_SWITCH_ATTR_RESTART_TYPE` | Unchanged. New checkpoint attributes do not alter restart-type semantics.                                        |

**Backward compatibility:** Existing warmboot (`SAI_SWITCH_ATTR_RESTART_WARM`, `SAI_SWITCH_ATTR_WARM_RECOVER`, `sai_remove_switch()` export) is unchanged. New attributes are optional extensions; callers that do not use them see no behavior change. Unsupported attributes return `SAI_STATUS_NOT_SUPPORTED`.


## Use cases

### Dual-supervisor HMUX (checkpoint sync)

1. HA active: `set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT, N)` on configuration change (`N` unique, non-zero); poll `SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS` until `SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID`.
2. Platform replicates checkpoint blob and `N` to the HA standby.
3. HA standby: `sai_create_switch(SAI_SWITCH_ATTR_WARM_RECOVER=TRUE, SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT=N)` restores SAI state from the checkpoint; on failure, cold boot per profile policy.

### Problem coverage


| Problem | How the new attributes address it |
| ------- | ----------------------------------- |
| State lost on ungraceful failure | Periodic or event-driven checkpoint; recover from last good snapshot. |
| State only saved at `sai_remove_switch()` | Checkpoint decoupled from switch removal. |
| HA active unsure checkpoint is healthy | `get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)` on the running switch. |
| Bad checkpoint on HA standby | Policy `abort`: `SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID` (reason in logs only). Policy `cold`: `SUCCESS` and `get(STATUS) != VALID` (value is the cause). No partial restore of SAI state. |
| Warmboot on a different supervisor | Replicate checkpoint from active; standby restores SAI state from the checkpoint. |
| HA standby without shared FS | Blob + NOS save ID `N` from `set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT)`; same attribute at standby create. |


## NOS workflow

Dual-supervisor (HMUX) checkpoint sync is in [HMUX Overview](hmux/HMUX-Overview.md#checkpoint-on-active-preferred).

### Boot decision flow

```
Running switch:
    on NOS configuration change:
        set(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT = N)   /* N unique, != 0 */
        poll SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS until not SAI_WARM_BOOT_CHECKPOINT_STATUS_IN_PROGRESS
        expect SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID

Warm recover (sai_create_switch with SAI_SWITCH_ATTR_WARM_RECOVER=TRUE):
    rc = create_switch(SAI_SWITCH_ATTR_WARM_RECOVER=TRUE, SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT=N)
        /* N = 0 skips ID check */
    if rc == SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID:
        /* abort: no switch object; reason is implementation log only */
        create_switch(... cold ...)
    else if rc == SUCCESS:
        get(SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS)
        /* VALID = SAI state restored from the checkpoint;
           any other value = policy cold boot, value is the cause */
```

### Code examples

**Trigger a checkpoint**

```c
sai_attribute_t attr;
attr.id        = SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT;
attr.value.u64 = 1001;   /* NOS-chosen unique ID; 0 is a no-op */
sai_switch_api->set_switch_attribute(switch_id, &attr);
```

**Readiness on a running switch**

```c
sai_attribute_t attr;
attr.id = SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS;
sai_switch_api->get_switch_attribute(switch_id, 1, &attr);

if (attr.value.s32 == SAI_WARM_BOOT_CHECKPOINT_STATUS_VALID) {
    /* checkpoint is usable for a later warm recover */
}
```

**Standby restore from checkpoint**

```c
/* Profile: SAI_KEY_BOOT_TYPE = "1"
 *         SAI_KEY_WARM_BOOT_ON_INVALID_CHECKPOINT = "abort" (default) or "cold"
 *
 * attrs_warm includes SAI_SWITCH_ATTR_WARM_RECOVER=true
 * and SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT=N (0 skips ID check)
 */
sai_status_t rc = sai_switch_api->create_switch(&switch_id, n_attrs, attrs_warm);

if (rc == SAI_STATUS_WARM_BOOT_CHECKPOINT_INVALID) {
    /* abort: no switch_id; reason is log only (not encoded in rc) */
    sai_switch_api->create_switch(&switch_id, n_attrs, attrs_cold);
} else if (rc == SAI_STATUS_SUCCESS) {
    sai_attribute_t st;
    st.id = SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT_STATUS;
    sai_switch_api->get_switch_attribute(switch_id, 1, &st);
    /* VALID = SAI state restored from the checkpoint; else policy cold, st.value.s32 is the cause */
}
```

**Graceful maintenance (unchanged)**

```c
attr.id = SAI_SWITCH_ATTR_RESTART_WARM;
attr.value.booldata = true;
sai_switch_api->set_switch_attribute(switch_id, &attr);
sai_switch_api->remove_switch(switch_id);
/* reboot */
sai_switch_api->create_switch(&switch_id, n_attrs, attrs_with_warm_recover);
```

**HMUX checkpoint sync**

```c
sai_attribute_t ckpt;
ckpt.id        = SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT;
ckpt.value.u64 = 1001;
sai_switch_api->set_switch_attribute(active_switch_id, &ckpt);
/* poll STATUS until VALID; replicate blob + 1001 */

attrs_warm[k].id = SAI_SWITCH_ATTR_WARM_RECOVER;
attrs_warm[k].value.booldata = true;
attrs_warm[k+1].id = SAI_SWITCH_ATTR_WARM_BOOT_CHECKPOINT;
attrs_warm[k+1].value.u64 = 1001;   /* expected blob ID; not a new save */
sai_status_t rc = sai_switch_api->create_switch(&switch_id, n_attrs, attrs_warm);
```
