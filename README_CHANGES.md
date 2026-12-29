# Changes in node-red-contrib-vscp

Every change that goes into a release is listed here, newest release first.
Add each change under **Unreleased** when it is made. When a release is
tagged, rename **Unreleased** to the version and date, and start a new
**Unreleased** section above it.

## Unreleased

## v1.3.5 - 2026-12-29

- Leave old package files (*.tgz) out of the npm package; 1.3.4 included three
- Docs: link to the documentation at the top of the README
- package-lock.json: node-vscp-class 1.0.25 and node-vscp-type 1.0.24 (CLASS1.ENERGY_STATUS definitions)

## v1.3.4 - 2026-12-01

- can2vscp: CAN frames given as a string (`id#data`, `id##data`) gave an event
  with class, type and nickname 0, because the CAN id was not passed on.
- Help texts show the VSCP JSON event schema (`head`, `obid`, `timestamp_ns`,
  `class`, `type`, `guid`, `data`) and describe `timestamp_ns` as Unix time in
  nanoseconds, given as a string or BigInt. The legacy key names and the
  legacy `vscpDateTime` + `vscpTimeStamp` are still accepted.
- node-vscp ^1.3.3: events from can2vscp serialize to the VSCP JSON event
  schema (`JSON.stringify` threw on the BigInt `timestamp_ns`), JSON string
  payloads keep the precision of `timestamp_ns`, and `ev.class`/`ev.type` work.

## v1.3.3 - 2026-12-01

- VSCP dependencies updated to node-vscp ^1.3.1, node-vscp-class ^1.0.24 and
  node-vscp-type ^1.0.23.
- Replaced the external README logo with a locally included, attributed VSCP logo.
- Excluded local .codacy config from the npm package and git.
- Pinned ini to the latest compatible v6 release.
- Updated the package version.

## v1.3.2 - 2026-08-26
- Updated docs (c6989cd)
