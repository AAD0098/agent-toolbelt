---
name: json-output-compatibility
description: Review CLI or API JSON output changes for script compatibility by comparing old and new sample output, checking removed fields, type changes, and absent-vs-null keys. Use when modifying `--json` CLI commands or machine-consumed JSON responses, separate from configuration file compatibility.
---

# JSON output compatibility

## Steps

1. **Capture baseline and candidate output.** Inspect the diff (`git diff <base>...<head>`) and run or extract representative JSON samples from both the base branch and your branch. Focus strictly on stdout/response JSON consumed by scripts—do not mix this with config file schema changes.
2. **Compare structure and field types.** Diff the JSON keys and value types at every nesting level:
   - Flag **removed or renamed keys** (scripts indexing `data["field"]` or `.field` fail immediately).
   - Flag **type changes** (e.g., `"42"` string to `42` int, single object to array, scalar to object, or narrowed enum strings).
   - Flag **CLI stream leaks** (warnings or progress text printed to `stdout` instead of `stderr` break `json.loads` / `jq`).
3. **Distinguish absent keys from `null`.** Check whether downstream consumers differentiate `key not in obj` from `obj[key] is None` (e.g., `jq 'has("error")'` vs `.error == null`):
   - Changing an always-present nullable field (`"error": null`) to omitted (`{}`) breaks callers that index the key directly.
   - Changing an omitted optional field to `"error": null` breaks truthiness or `has()` checks if scripts treat key presence as an error.
4. **Checklist before approving.**
   - [ ] Top-level shape (object vs array) is unchanged.
   - [ ] No existing keys were removed, renamed, or retyped.
   - [ ] Nullable fields keep consistent `null` vs omitted semantics.
   - [ ] Additive fields use optional/default-safe names and don't alter existing exit codes or `stdout` purity.
5. **Identify the smallest regression test.** Write or name the minimal unit/contract test that parses the JSON output and asserts key presence (`"field" in data`), exact value types (`isinstance(...)`), and `null` vs absent behavior.

## Example (Before / After)

```json
// Before (base)
{"status": "ok", "count": 3, "error": null}

// Breaking change: "count" retyped to string, "error" omitted instead of null
{"status": "ok", "count": "3"}

// Compatible change: preserve existing keys/types, add new fields additively
{"status": "ok", "count": 3, "error": null, "warnings": []}
```

## Output

Report:
- **Changed endpoints/commands** and sample outputs compared.
- **Breaking changes** (removed/renamed keys, type changes, absent-vs-`null` shifts) with the smallest fix.
- **Smallest regression test** to catch the breakage, and **Verdict: compatible / breaking**.
