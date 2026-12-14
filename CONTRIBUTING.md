# Contributing

The useful contribution is **an adapter for a platform family, or a configuration for
a jurisdiction on a family that already has one.**

## Adding a jurisdiction to an existing family

Usually configuration, not code. Check the portal hostname first. If an adapter
already exists for that platform, you need the endpoint, the record types, and the
local vocabulary for the rules file.

Please include:

1. The platform and hostname
2. Which dates the feed filters on, and the status column that gives them meaning
3. Whether a bulk export exists
4. A count from the source to reconcile against
5. Twenty raw records you have read by hand

That last one is not a formality. Every rule in FIELD-MANUAL.md exists because
somebody skipped it.

## Adding a new platform family

Read FIELD-MANUAL.md section 8 first, then sections 1 and 2. They will save you the
weeks they cost to learn.

## Reporting a semantics problem

If a jurisdiction's data means something different from what the specification
assumes, that is the most valuable issue you can file. Include the jurisdiction, the
field, what the specification expects, what the source actually does, and how many
records are affected.

**A count matters more than an example.** An exception affecting four records and one
affecting forty thousand need different answers.

## On numbers

Claims in this repository carry the query or the source that produced them. Please
keep that habit. A number without a way to re-measure it is a rumour, and this is a
project about data quality.
