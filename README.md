# GhostPier

**A virtual destination for testing file transfers.**

GhostPier is an open-source project in [Blood](https://github.com/anomalyco/blood) for rehearsing SFTP delivery workflows on your own machine. The first goal is to let you test an import before you have a server, credentials or a partner on the other end.

[Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

> **Pre-release** — The example below describes the first acceptance test. There is no installable release yet.

## Would a retry import the same file twice?

A supplier drops off `inventory.csv`. Your importer saves the records, then stops before it can archive the file. The next time it checks the inbox, the file is still there.

| Step | What happens | Expected result |
| --- | --- | --- |
| First poll | A complete file arrives. The importer validates it and saves the records with a receipt. | One import |
| Interruption | The importer stops before moving the file to the archive. | The file stays in the inbox |
| Second poll | The importer recognizes the receipt for this delivery and finishes the move. | One archived file, no duplicate import |

**2 polls · 1 simulated import · 1 archived file**

Change the scenario and the expected outcome changes. A file still being uploaded should wait. A complete file with a missing required field should report the record and rule that failed. Neither should reach the import step.

## What GhostPier will test

- **Delivery** — Model missing, late, partial and duplicate files with repeatable events.
- **Contents** — Apply common rules to CSV, fixed-width and JSON records.
- **Recovery** — Show what happened on each attempt and which action a retry took.

The default simulation will run offline. A separate optional OpenSSH test will exercise file operations over local pipes. Neither mode verifies a remote server's credentials, host keys, firewall or production configuration.

## Why Blood?

Blood lets functions declare which services they need. GhostPier can use that boundary to supply a simulated clock and inbox, then replay the same failure without waiting for a scheduled job. The goal is to share one set of validation rules between the command line and a future browser interface.

Blood is still evolving. The first release will pin the tested compiler version and include a reproducible example.

## Bring a failure case

What is the smallest delivery that broke an import for you? Describe it with invented data, what should happen on the first attempt and what should happen on retry. See the [contribution guide](CONTRIBUTING.md) before opening an issue. Report vulnerabilities [privately](SECURITY.md).
