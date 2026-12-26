# Erica source dossier

[Source revision](https://github.com/jumpstartscaling/Erica/commit/2784ebb698c3442eeee694e7bd15f4ef285a24d1) · GitHub ID 1273832138

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 46 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Convert SQLite rows to dictionaries](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L61-L61) — The conversion preserves column names while making SQLite rows available as dictionaries.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.

## Source review and commands

The [machine-readable review](atlas.json) records the same links and commands under `source_review`. The links below open the source directories at the reviewed commit.

- [Convert SQLite rows to dictionaries](https://github.com/jumpstartscaling/Erica/tree/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend) · [line 61](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L61-L61)

### Verification skills

Repository identification, Git tree reconciliation, Dossier verification, Exact-line source review, Harris evidence tracing. Run the following read-only checks from the repository root with the source revision available. Compare the tree with `6f2fb8f9e5a03007699e289102f49256f6cabc87` and the count with 46 tracked entries.

```sh
# Confirm the reviewed tree
git rev-parse 2784ebb698c3442eeee694e7bd15f4ef285a24d1^{tree}
# Count tracked entries
git ls-tree -r -z --name-only 2784ebb698c3442eeee694e7bd15f4ef285a24d1 | python3 -c "import sys; print(sys.stdin.buffer.read().count(bytes([0])))"
# Read convert sqlite rows to dictionaries
git show 2784ebb698c3442eeee694e7bd15f4ef285a24d1:backend/db.py | nl -ba | sed -n '59,63p'
# Check the dossier JSON
python3 -m json.tool docs/dossier/atlas.json >/dev/null && python3 -m json.tool docs/dossier/coverage.json >/dev/null
```
