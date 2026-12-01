# Engine API -- EIP-8288 inclusion-list integration

This extension combines [EIP-8288 dependency proofs](./eip-8288.md) with [FOCIL inclusion checking](./bogota.md). It applies when both features and their inclusion-list interaction are activated, without requiring either feature to activate first. Method versions are provisional until that fork is selected.

The core EIPs must define the inclusion-list proof container, its commitment and transaction coverage rules for the active transaction format. This API transports that proof; it does not define how proof-frame claims map to dependencies.

## Constants

| Name | Value |
| - | - |
| `MAX_IL_PROOF_BYTES` | `uint64(1310720) = 5 * 2**18` |

This is the provisional EIP-8288 inclusion-list proof limit. The committee size, transaction byte limit and omission-claim limit are unchanged from [Bogota](./bogota.md#constants).

## Structures

### InclusionListV1

One applicable inclusion list and its associated proof:

- `transactions`: `Array of DATA` - exact transaction bytes, retaining their order and duplicates, as in [PayloadAttributesV5](./bogota.md#payloadattributesv5).
- `inclusionProof`: `DATA|null` - the SSZ-serialized core inclusion-list proof container, including its claimed dependencies, or `null` if unavailable. It is at most `MAX_IL_PROOF_BYTES` bytes. The CL passes the authenticated bytes unchanged, including a proof that fails decoding or verification.

An `inclusionLists` array contains exactly `INCLUSION_LIST_COMMITTEE_SIZE` objects, in committee-position order. A position without an applicable list is `{transactions: [], inclusionProof: null}`. A member occupying several positions supplies the same list and proof at each position.

### PayloadAttributesV6

This structure extends [PayloadAttributesV5](./bogota.md#payloadattributesv5), replacing `inclusionLists` with `Array of InclusionListV1`.

## Inclusion checking and building

1. Evaluate each list's proof coverage under EIP-8288 at the payload's fork. A missing or invalid proof provides no coverage; it does not discard the list or excuse its transactions that require no proof coverage.
2. Apply EIP-7805's candidate selection, per-list budget filling and omission claims to the original transaction lists. Do not filter entries by proof coverage before filling a list's budget. A proof-dependent candidate can impose an obligation only through a position at which it is both admitted and covered.
3. Evaluate hypothetical inclusion with the covered dependencies satisfied. Inclusion checking MUST finish before `engine_newPayloadV8` returns `VALID`; the boolean verdict applies to that call's lists and omission claims. An unsatisfied list does not make the execution payload `INVALID`.

Payload building uses the same rules and returns only verified omission claims. Valid inclusion-list proofs MAY contribute to the block aggregate, using EIP-8288's composition and discard rules.

## Methods

### engine_newPayloadV8

* method: `engine_newPayloadV8`
* params:
  1. `executionPayload`: [ExecutionPayloadV5](./eip-8288.md#executionpayloadv5).
  2. `expectedBlobVersionedHashes`: `Array of DATA`, 32 Bytes.
  3. `parentBeaconBlockRoot`: `DATA`, 32 Bytes.
  4. `executionRequests`: `Array of DATA`.
  5. `inclusionLists`: `Array of InclusionListV1`.
  6. `omissionClaims`: `Array of OmissionClaimV1`, as in [Bogota](./bogota.md#omissionclaimv1).
* timeout: 6s
* result: [PayloadStatusV2](./bogota.md#payloadstatusv2).

Follow [engine_newPayloadV7](./eip-8288.md#engine_newpayloadv7) for execution and block-proof validation, and [engine_newPayloadV6](./bogota.md#engine_newpayloadv6) for inclusion checking and omission claims, with these changes:

- Require this integration to be active at the payload's timestamp; otherwise return `-38005: Unsupported fork`.
- Validate the `InclusionListV1` array shape, applying the existing per-list transaction byte limit before deduplication. A non-null `inclusionProof` must be `DATA` within the proof byte limit. Failures return `-32602: Invalid params`.
- Apply the inclusion rules above. Well-formed bytes that fail transaction decoding, dependency decoding or proof verification do not cause an RPC error. A local verifier failure cannot be treated as an invalid proof or a completed inclusion verdict.

`inclusionListSatisfied` is the completed boolean verdict when execution is `VALID`, and `null` otherwise. Forkchoice responses remain execution-only.

### engine_getPayloadV9

* method: `engine_getPayloadV9`
* params:
  1. `payloadId`: `DATA`, 8 Bytes.
* timeout: 1s
* result: the [engine_getPayloadV8](./eip-8288.md#engine_getpayloadv8) result with `omissionClaims: Array of OmissionClaimV1` added.

Follow `engine_getPayloadV8` and [engine_getPayloadV7](./bogota.md#engine_getpayloadv7)'s omission-claim rules, requiring this integration to be active at the built payload's timestamp. The payload and claims MUST satisfy the build's inclusion-list obligations.

### engine_forkchoiceUpdatedV6

* method: `engine_forkchoiceUpdatedV6`
* params:
  1. `forkchoiceState`: [ForkchoiceStateV1](./paris.md#forkchoicestatev1).
  2. `payloadAttributes`: [PayloadAttributesV6](#payloadattributesv6)`|null`.
  3. `custodyColumns`: `DATA|null`, 16 Bytes.
* timeout: 8s
* result: the execution-only response of [engine_forkchoiceUpdatedV5](./bogota.md#engine_forkchoiceupdatedv5).

Follow `engine_forkchoiceUpdatedV5`, replacing the payload attributes with `PayloadAttributesV6`. Attribute validation uses the list-shape and size checks above, returning `-38003: Invalid payload attributes` on failure, and requires this integration to be active at the attributes' timestamp. Invalid proof contents are handled by the inclusion rules, not rejected as invalid attributes.

### engine_getInclusionListV2

* method: `engine_getInclusionListV2`
* params: []
* timeout: 1s
* result: [InclusionListV1](#inclusionlistv1).

Follow [engine_getInclusionListV1](./bogota.md#engine_getinclusionlistv1)'s transaction-selection and byte-limit rules. The returned proof MUST cover any selected transaction that requires proof coverage under the core inclusion-list rules; otherwise omit that transaction. Return `inclusionProof: null` if none of the selected transactions requires coverage.

## Previous methods

Once this integration activates, earlier payload submission and retrieval methods cannot express all required inputs or results and MUST return `-38005: Unsupported fork` for those payload timestamps. Earlier forkchoice methods reject non-null attributes for those timestamps; head updates retain their existing behavior. Historical payload-body retrieval and proof retention are unchanged.
