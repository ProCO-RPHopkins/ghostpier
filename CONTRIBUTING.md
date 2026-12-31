# Contributing

An especially useful contribution is a small, fictional delivery that exposes a behavior another developer can reproduce.

## During the initial preview

| Contribution | How to start |
| --- | --- |
| Bug report, use case or accessibility feedback | Open an issue. Explain the consequence for the person running the import. |
| Documentation, translation, sample data or a regression test | Small focused pull requests are welcome. Check existing work first. |
| Code fix | Start from an issue marked `ready for contribution`. Comment with your intended scope so work does not overlap. |
| Parser, connector, dependency, storage engine, public interface or workflow change | Discuss design, compatibility and maintenance cost in an issue before implementation. Wait for scope agreement. |

Review these limits after the first two preview milestones. Small corrections do not need a design proposal.

## Report a failure

Search open and closed issues before filing. Include the release, operating system, architecture, command or browser steps, test mode, expected outcome and actual outcome. Describe what happens on a second attempt. If a compiler or protocol tool is involved, include its version.

Use invented IDs, file names and endpoints. Never include live files, credentials, private keys, internal hostnames, screenshots of customer systems or unredacted logs. For a suspected security problem, use private vulnerability reporting on the repository's Security tab. Keep sensitive details out of public issues and pull requests.

## Submit a change

1. Work on a branch from the current default branch. Keep the change focused on one behavior.
2. Add a minimal failing example for a bug, then show that it passes after the fix. Cover failure and retry behavior where relevant.
3. Run the applicable checks in the README. For browser changes, test keyboard navigation and include before-and-after evidence using synthetic data. For format changes, test malformed input and equivalent behavior across supported interfaces.
4. Describe what changed, how to reproduce it and which checks you ran. Identify any checks you could not run. Link the related public issue where one exists.
5. Keep local settings, generated caches, machine paths and unrelated rewrites out of the diff. Include the source and reproduction instructions for generated project artwork.

Changes must pass the project's checks and review before merging. A new commit may trigger another review. Please respond to findings in the original pull request.

## Performance claims

Include the dataset generator, tool versions, build flags, hardware class, run count and memory use. Compare equivalent behavior and verify outputs first. Report variability and trade-offs. A faster run on one machine is evidence for that workload.

## Licensing

Submit only work you have permission to share under the project’s MIT license. Identify the source and license of third-party material.
