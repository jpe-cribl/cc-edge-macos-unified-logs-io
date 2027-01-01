# Changelog

## [0.1.1](https://github.com/jpe-cribl/cc-edge-macos-unified-logs-io/compare/v0.1.0...v0.1.1) (2027-01-01)


### Bug Fixes

* **ci:** follow Cribl v0 and provide a default pack route ([29fa5bd](https://github.com/jpe-cribl/cc-edge-macos-unified-logs-io/commit/29fa5bd5545929a7427a3732d8c2bac5ec38cfb3))

## 0.1.0

- Adds the `macos_unified_logs` pipeline. It drops launchd events whose
  text does not match a lifecycle phrase, then sets `index` to `os` and
  `sourcetype` to `macos:unified_log` on every remaining event.
- Adds the route that sends `datatype=='macos-unified-log'` events to that
  pipeline.
- Adds fixtures for lifecycle and non-launchd events, and the pack-structure
  validator and test harness.
