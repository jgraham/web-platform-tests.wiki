Contact: [James Graham](james@hoppipolla.co.uk)

Web-platform-tests maintains the list of all testcases, and associated metadata in a large JSON file which is read when running tests to determine which test cases exist and their properties. This JSON file is generated from data in the test files itself. For example tests are determined to be of the `testharness` type if they include a `<script src="/resources/testharness.js">` element.

At present this generated JSON file is checked in to the Gecko repository (mozilla-central). Developers are responsible for updating it when modifying tests. In order to avoid reading every file for each update, the manifest also contains hashes of the on-disk files. However this makes the update situation worse as any file change should now be accompanied by a metadata update. In practice we don't require this, but it creates confusion when a developer updates the manifest only to find changes relating to files they did not touch. In addition the large JSON file is a frequent source of merge conflicts that can create porblems landing patches.

In order to improve this situation, we would like to stop checking the manifest file in to mozilla-central, and instead have continuous-integration builds upload the manifest file, and arrange for a recent manifest file to be downloaded and updated when the test harness is invoked. In addition we would like to explore approaches that would make the manifest update faster e.g. using more parallelism or rewriting key performance bottlenecks in Rust.

## Project breakdown

* Add a task on [TaskCluster](https://docs.taskcluster.net/) that uploads the MANIFEST.json file as an artifact. This could be a single task or something that fits into an existing task; the tradeoffs of each approach will be examined.
* Add code to the [wptrunner](http://wptrunner.readthedocs.io/en/latest/) test harness to download the artifact from the previous step that's the closest match for the current tree. This must work with both mercurial and git clones of mozilla-central and could reuse some of the logic used for artifact builds. Some heuristics will be required to decide when any existing MANIFEST.json should be updated and when a more recent one should be downloaded.
* Ensure that the downloaded artifact can be used for the test runs rather than the committed one. This will likely involve refactoring some of the wptrunner code to account for the fact that the downloaded manifest will no longer be in the same place as the test expectation data.
* Update tooling like `mach wpt-manifest-update` to work with the downloaded manifest rather than the in-tree one. ([mach](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/mach) is a command dispatcher available in mozilla-central)
* Once the above is working, and assuming it doesn't represent a serious performance loss, remove the committed MANIFEST.json from the tree.
* Profile the manifest generation to determine where the possible performance wins are. Note that some issues may be platform-specific (e.g. Windows has quite different performance characteristics to Linux/macOS) and profiling the CPython interpreter itself may be needed to fully understand the IO performance.
* Experiment with ways of improving the manifest generation performance, for example by using multiprocess to read multiple input files in parallel, by replacing the HTML parsing or filesystem operations with better-optimised Rust code, or by optimising the IO and filesystem access patterns.

## Suggestions for preparation

(Feel free to ask questions in #ateam on [irc.mozilla.org](https://wiki.mozilla.org/IRC). Here's an additional [guide to IRC at Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/QA/Getting_Started_with_IRC))

* Download the web-platform-tests from [GitHub](https://github.com/w3c/web-platform-tests) and ensure that you can run the tests. You don't have to run all the tests; interrupt the task after a few tests are successful.
* Read enough web-platform-tests [manifest generation](https://github.com/w3c/web-platform-tests/tree/master/tools/manifest) code to understand how the entries in the `MANIFEST.json` file are derived from the test files.
* Download the gecko source and ensure that you are able to make an [artifact build](https://developer.mozilla.org/en-US/docs/Mozilla/Developer_guide/Build_Instructions/Artifact_builds). The easiest way to do this is to clone mozilla-central, run `mach bootstrap`, choose "Firefox for Desktop Artifact Mode". There additional resources for setting up a gecko dev environment in this [new contributors guide](https://firefox-source-docs.mozilla.org/testing/marionette/marionette/NewContributors.html)
* Make sure you can run the web-platform-tests in your gecko repository as well: `mach wpt`. Try making a temporary change to any file under `testing/web-platform/tests` (or add a new file) and run `mach wpt-manifest-update` to see how `MANIFEST.json` changes.
* After you have the above repositories and environment set up, ask us (`jgraham` or `maja_zf`) on IRC if you can work on any "good first bugs" related to web-platform-tests. 