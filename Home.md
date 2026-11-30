# TestImpact

A Gradle plugin that runs only the tests a change can reach.

This wiki holds the reference documentation. The [README](https://github.com/Aquatic-gg/TestImpact#readme) has the problem, the promise and the guarantees.

## Status

Early development. Every Test task of a project that applies the plugin runs only the selected classes; `mode = "off"` restores the stock behaviour. The `testImpactReport` task shows what would be selected. A red run is followed by a quick run of the failed classes and then a full run; see [Red runs](Modes-and-red-runs#red-runs).

## Pages

- [Getting started](Getting-started): installation, the one-line usage and what the console line means, requirements
- [Configuration](Configuration): the `testImpact` block
- [Modes and red runs](Modes-and-red-runs): `auto`, `full` and `off`; what happens after a failed run
- [How tests are selected](How-tests-are-selected): the dependency graph and the links bytecode cannot show
- [Full-run rules](Full-run-rules): every reason the whole task runs, and the history marker
- [Report and JSON schema](Report-and-JSON-schema): `testImpactReport` and the layout of `report.json`
- [Analysis cache](Analysis-cache): the class file cache and its limits
- [Recall and validation](Recall-and-validation): measuring that the selection never drops a failing test
- [Known gaps](Known-gaps): what the selection can miss
- [Troubleshooting](Troubleshooting): flaky tests, CI running everything, why a task ran in full
