# ADR-0034: Catalog Presentation Metadata and Artifact Lookup

**Status:** Proposed

**Date:** 2026-12-06

## Context

A catalog helps consumers choose artifacts before fetching them.
[ADR-0016](0016-displayname-optional.md) made entry `displayName` optional
and recommended omitting it when the artifact carries its own name.
[ADR-0018](0018-entry-field-authoritative-source-parity.md) proposed applying
that omission guidance to `description` and `version`.

The specification also discourages fetching artifacts solely to render
these values. Consumers that read catalogs on the fly may have no cached
artifact metadata to use. Following both recommendations can leave them
without the artifact's name, description, or version, even when the
artifact contains those values.
[Issue #140](https://github.com/Agent-Card/ai-catalog/issues/140) raises this
gap and asks whether explicit metadata lookup is permitted.

The omission guidance also conflicts with ARD's requirement for entry
`displayName`, as described in
[issue #113](https://github.com/Agent-Card/ai-catalog/issues/113).

## Decision

### Names and descriptions

Treat entry `displayName` and `description` as optional presentation
metadata chosen by the catalog operator. Names and descriptions are
expected to accurately portray the referenced artifacts. The operator may
copy, summarize, or adapt the artifact's metadata for its audience,
including when the artifact already provides these values.

For catalog listings, use an entry's name or description when supplied,
then artifact metadata already available to the consumer. If neither
provides a name, derive one from the entry's identifier; if neither
provides a description, render the entry without one. Presentation can
depend on context and trust: an artifact inspection view may use the
artifact's own metadata.

Trust Manifest signatures do not authenticate `displayName` or
`description` on their containing entry. A catalog signature covers those
fields; accepting it as the operator's endorsement requires catalog
authorization.

### Versions

Permit entry `version` whether or not the artifact declares its own release
version. This includes publishing a version for signed subject binding.
Require versions when listing multiple releases of the same `identifier`.

When the artifact declares its own release version, a present entry
`version` MUST equal that version. This consistency requirement applies
independently of signatures. Describe the version as indeterminate when
neither an entry version nor an artifact version is available to the
consumer.

### Metadata lookup

Permit fetching artifacts to resolve names, descriptions, or versions,
including in response to explicit user or application requests. Apply
Safe Fetching to these requests, including metadata retrieval that does
not perform trust verification.

Retain the recommendation to avoid automatic artifact retrieval solely
to render a catalog listing. Services that ingest artifacts should resolve
and cache metadata during ingestion for reuse when rendering.

## Rationale

Optional entry metadata lets publishers choose how much information a
catalog provides before artifact retrieval. Requiring these fields would
impose duplication on every publisher; discouraging them makes useful
listings depend on additional fetches or an ingestion service.

Names and descriptions can serve the catalog's audience through different
wording or emphasis. Their differences from artifact metadata can be
intentional. Version identifies a release and participates in catalog
uniqueness, selection, and signed subject binding, so contradictory version
claims are publishing errors.

Consumers browsing a catalog may want the catalog operator's chosen name
and description. When inspecting an artifact, they may want its own
metadata. The choice should depend on what the consumer is showing and
which source it trusts.

Metadata lookup serves tools without an ingestion stage. Its URLs and
responses present the same fetching risks as verification requests, so
Safe Fetching applies regardless of the request's purpose.

## Consequences

- Version agreement becomes a MUST rather than a SHOULD. Contradictory
  published versions are nonconformant even when their signatures verify.
  This is a requirement on published values; it does not require every
  consumer to fetch artifacts to check agreement.
- Metadata-only lookups become subject to Safe Fetching's HTTPS,
  destination, redirect, response-size, and timeout requirements, including
  rejection of private destinations.

## Relationship to Earlier ADRs

If accepted, this proposal would replace ADR-0016's omission guidance and
scope its presentation precedence to catalog listings. Its decision to
make `displayName` optional continues to apply.

It would replace ADR-0018's omission guidance for `description` and
`version`, scope description precedence to catalog listings, and strengthen
version agreement from SHOULD to MUST. Entry version retains its role in
uniqueness and catalog-level selection.
