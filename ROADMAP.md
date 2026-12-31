# Product roadmap

**Test how a file delivery behaves when something goes wrong.** Start with a sample file and a failure scenario. Get a repeatable answer about what was accepted, what was held and what happened on retry.

The first question we want anyone to answer in a minute is *“If the importer stops after saving the records but before archiving the file, will the next run import them twice?”*

This is an outcome-based plan. Milestones describe intended behavior. A capability counts as shipped when a tagged release includes it, its documentation and a reproducible example.

## Now · Rehearse a delivery

### 0.1 — Run locally

- Run a complete simulation with built-in sample data, no server, no credentials and no network access.
- Try a missing file, an upload in progress, a late arrival, denied access, a temporary outage, a replay and an interrupted handoff.
- Read the sequence of events, the number of attempts, the import count and the final outcome in the terminal or as JSON. Omit raw records from reports by default.
- Exercise real file operations separately using an optional local OpenSSH helper.

**Done when** an interrupted simulation shows two polls, one simulated import and one archived file. A temporary file produces zero imports. The optional protocol suite demonstrates upload, rename, download and disposition with byte-for-byte checks. Each result identifies the kind of test that ran.

### 0.2 — Describe your own file

Use a versioned file definition to specify required fields, encoding, column names, fixed byte positions, types, allowed values and duplicate keys. Map CSV, fixed-width and JSON records to the same business rules. Include examples with quoted CSV, leading zeros, CRLF, multibyte text and malformed records.

**Done when** equivalent records across all three formats produce the same business decisions. A bad definition fails before the import starts. Each rejected record identifies the rule and location without exposing its value.

## Next · Make failures easy to understand

### 0.3 — Explore a run in the browser

Choose a sample or a local file, select its definition and pick a failure to simulate. Step through the delivery, see why a file was held, change a rule and run it again. Export a redacted report or copy a command that reproduces the scenario.

**Done when** the browser and command line agree on the reference cases, the core workflow is keyboard accessible and the browser can validate a local file offline. Display file-size limits before processing. Clearly identify simulations and protocol tests.

### 0.4 — Recover across restarts

Test batch manifests, completion markers, missing companion files and deadlines with a controllable clock. Persist delivery receipts and test interrupted writes, repeated deliveries and concurrent workers.

**Done when** terminating and restarting a worker at each documented boundary produces a consistent outcome. A matching replay cannot apply a second import to the test destination. Changed content under the same key is held for review. Document exactly which guarantees require destination support.

## Later · Measure scale and compatibility

| Area | Evidence needed to ship |
| --- | --- |
| Large files | Stream inputs within published memory limits. Report throughput, peak memory and temporary disk use on reproducible clean and malformed datasets. Test duplicates across chunk boundaries. |
| SFTP compatibility | Run the same delivery cases against an OpenSSH reference and a second implementation. Publish versioned results and describe any differences in file visibility, renaming or recovery. |
| History | Query failure counts, retries and rule changes across runs. Support retention and deletion. Keep raw file storage off by default. |
| Optional integrations | Offer narrow, read-only queries for analytics and assistants. Core validation and import decisions stay deterministic and work offline. |

## How to influence priorities

Open an issue with the workflow, an invented input and the outcome you expect. Include the smallest example that would let another person reproduce the result. Use the [contribution guide](CONTRIBUTING.md) before proposing a new format or connector.
