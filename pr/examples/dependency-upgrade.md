# Worked example: a dependency upgrade that fixes a read failure

Adapted from [connector PR #115](https://github.com/y-scope/clp-plugin-presto-connector/pull/115).
These are two ways to write the **Description** for the same diff. Neither is a template.

## Before: organized by edits

> This PR upgrades CLP from `a91e5f71` to `d2d6beef` to support archive format v0.7.0.
>
> * **API changes:** Open `ArchiveReader` through its constructor, pass it to `SchemaMatch`, and
>   replace `get_ordered_matching_nodes` with a separate `Projection` for each output column.
> * **Dependencies:** Add opentelemetry-cpp, protobuf, and xxHash. Update log-surgeon, remove GSL,
>   and install fast_float as `FastFloat`.
> * **Build:** Install Rust and `libarchive-devel` in the dependency image.

This tells us where the work went. It doesn't tell us who needs the upgrade, why the old reader
fails, or why we resolve each column separately.

## After: organized by what the reviewer needs to understand

> Presto can't read the archives produced by Spider in our cloud deployment. Spider writes clp-s
> archive format v0.7.0, but the connector's reader only supports formats through v0.5.x.
>
> Starting with v0.6.0, clp-s stores an additional count for each node in the schema tree. The old
> reader doesn't expect that field and fails while reading the tree.
>
> This PR upgrades the connector's CLP dependency to read both v0.7.0 and older archives. Building
> the Velox connector from source now also requires a Rust toolchain and the LibArchive development
> package.
>
> One change to the projection API affects how we return query results. The new API tells us which
> nodes matched the projection, but not which output column each node belongs to. We therefore
> resolve each column separately to preserve the column order requested by the query.

## Why the second version works

* **Lead with the failure.** The archive versions explain the incompatibility. The commit hashes
  identify revisions but don't explain why a user needs the fix.
* **Keep the design choice.** Without the API constraint, resolving each column separately looks
  like unnecessary work. That's a useful question for a reviewer to examine.
* **Address compatibility.** Readers with older archives need to know whether they can still query
  them after upgrading.
* **Cut the inventory, not the consequences.** People building from source need to know about Rust
  and LibArchive, not every transitive dependency pin.

For a stacked PR, a short NOTE can explain why this revision is an intermediate stop and which PR
must land next. For validation, compare the same query before and after the upgrade. A row count
alone doesn't show that the requested columns came back in order.
