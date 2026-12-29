# Engineering standards

## Protect the input

Document CRS, axis order, units, bands, precision and NoData conventions. Reject ambiguous inputs with a useful explanation. Write generated data to a separate location. Test cancellation, low disk space, read-only sources and safe retries.

## Test the result

Check pixel values or geometries against a small known example before timing a workflow. Test in a clean profile on each supported application line. Record OS, application, Python, GDAL, PROJ, dependency versions and exact commands.

## Publish evidence

Record dataset provenance, license, checksum, workload, storage and cache policy. Retain raw observations, failed runs and variability. Distinguish preprocessing from repeated use. Compare the same output at the same resolution. Describe the conditions under which a result may change.

## Release deliberately

Confirm redistribution rights for code, dependencies and example data. Publish installation and rollback instructions, known limitations, a changelog and checksums for named artifacts. Use a project-specific license and a tagged source revision. Keep draft names and unverified benchmarks out of release announcements.
