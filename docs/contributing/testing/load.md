---
sidebar_custom_props:
  access: bitwarden
---

# Load Tests

Load tests show how the Bitwarden server performs under traffic. They measure latency, which is how
fast the server responds, and availability, which is how often it returns errors. A test either
validates reliability under expected traffic or finds problems and limits under unusual traffic.

The tests are [k6](https://grafana.com/docs/k6/latest/) scripts in the server repository. The
[load test README](https://github.com/bitwarden/server/tree/main/perf/load) explains how to run them
and how to add one.

## What we want from a load test

- Each test has a purpose from k6's
  [test types](https://grafana.com/docs/k6/latest/testing-guides/test-types/): smoke, average-load,
  stress, soak, spike or breakpoint. A new test starts as a smoke test.
- Checks validate status codes and returned data while the test runs. Thresholds set the pass or
  fail criteria, such as an error rate and a p95 latency limit.
- Load is modeled as virtual users or as requests per second, whichever matches the traffic being
  tested.
- Every request has a name, so its metrics can be compared across runs.
- Load numbers and thresholds are checked in with the test, so any run can be reproduced from its
  commit. Changes to them are deliberate and reviewed.
