# Clonerd Error Catalog

Consumer-facing index of diagnostic codes emitted by `wellmanifest/clonerd` in [`standard/conformance.py`](../standard/conformance.py).

## Profile & JSON Validation Codes

| Code | Exception | Source | Condition |
|---|---|---|---|
| `CLONERD-PROFILE-001` | `ValueError` | [`standard/conformance.py:30`](../standard/conformance.py#L30) | Duplicate JSON key in input document |
| `CLONERD-PROFILE-002` | `ValueError` | [`standard/conformance.py:175`](../standard/conformance.py#L175) | Invalid presentation input |
| `CLONERD-PROFILE-003` | `TypeError`, `ValueError` | [`standard/conformance.py:337-343`](../standard/conformance.py#L337) | Presentation fixture mismatch |
| `CLONERD-PROFILE-004` | `ValueError` | [`standard/conformance.py:36-42`](../standard/conformance.py#L36) | Non-finite JSON constant or float (`NaN`, `Infinity`) |
| `CLONERD-PROFILE-005` | `ValueError` | [`standard/conformance.py:56-62`](../standard/conformance.py#L56) | Lone UTF-16 surrogate in JSON input |

## Input / File Safety Codes

| Code | Exception | Source | Condition |
|---|---|---|---|
| `CLONERD-IO-001` | `ValueError` | [`standard/conformance.py:81-131`](../standard/conformance.py#L81) | Symlinked JSON input path rejected |
| `CLONERD-IO-002` | `ValueError` | [`standard/conformance.py:73-135`](../standard/conformance.py#L73) | Expected regular JSON file or inode changed during open |
| `CLONERD-IO-003` | `ValueError` | [`standard/conformance.py:137-146`](../standard/conformance.py#L137) | JSON input file exceeds 1 MiB limit |

## Environment & Endpoint Codes

| Code | Exception | Source | Condition |
|---|---|---|---|
| `CLONERD-ENV-001` | `ValueError` | [`standard/conformance.py:281`](../standard/conformance.py#L281) | Simulator mode requires a device endpoint |
| `CLONERD-ENV-002` | `ValueError` | [`standard/conformance.py:198-297`](../standard/conformance.py#L198) | Expected an origin without secrets or API path |
| `CLONERD-ENV-003` | `ValueError` | [`standard/conformance.py:305`](../standard/conformance.py#L305) | Simulator endpoint must stay on loopback |
| `CLONERD-ENV-004` | `ValueError` | [`standard/conformance.py:308`](../standard/conformance.py#L308) | Service endpoint requires HTTPS |
| `CLONERD-ENV-005` | `ValueError` | [`standard/conformance.py:322`](../standard/conformance.py#L322) | Simulator services require separate cookie hostnames |
| `CLONERD-ENV-006` | `ValueError` | [`standard/conformance.py:310`](../standard/conformance.py#L310) | Service endpoint cannot target loopback, unspecified, or link-local addresses |

## See Also

- Documentation index: [`docs/README.md`](../docs/README.md)
- Repository overview: [`README.md`](../README.md)
