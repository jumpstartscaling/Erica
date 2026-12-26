# Erica source dossier

[Source revision](https://github.com/jumpstartscaling/Erica/commit/2784ebb698c3442eeee694e7bd15f4ef285a24d1) · GitHub ID 1273832138

This dossier describes the pinned source revision. Runtime behavior requires separate verification.

The [coverage ledger](coverage.json) maps 46 tracked paths at the checked commit. It contains 0 manifest or entry-point matches. Inventory groups describe file types. Behavioral review covers only the operations below.

- [Convert SQLite rows to dictionaries](https://github.com/jumpstartscaling/Erica/blob/2784ebb698c3442eeee694e7bd15f4ef285a24d1/backend/db.py#L61-L61) — The conversion preserves column names while making SQLite rows available as dictionaries.

## Review path

Start with the [Harris Matrix](HARRIS.md). Follow the [subsystem traces](SUBSYSTEMS.md) for context and the [Atlas](atlas.json) for structured evidence. Check the pinned source before citing a line. Refresh the ledger and anchors together when updating the revision.
