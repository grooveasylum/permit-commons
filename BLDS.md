# BLDS: what happened

A sourced history of the only open standard for building permit data in the United
States, and why this project exists.

Every claim below is verifiable from a primary source. Dates come from commit
history, wiki revision history and contemporaneous trade press. Where something could
not be verified it is marked as such.

---

## The launch

**July 15, 2015.** Eight civic technology and real estate companies announced the
**Building and Land Development Specification**, version 1.0, on GitHub.

| | |
|---|---|
| Convened by | Accela |
| Driven by | Mark Headd, Accela developer evangelist, formerly Chief Data Officer of Philadelphia |
| Participants | Accela, Zillow, BuildFax, Socrata, SiteCompli, DR-i-VE Decisions, Buildingeye, Civic Insight |

Nine jurisdictions committed at announcement: San Diego County, Alameda CA, Deschutes
County OR, Bernalillo County NM, Chattanooga TN, Tampa FL, Fort Worth TX, Seattle WA
and Boston MA.

The ambition was explicit. The comparison drawn at the time was to transit data: that
BLDS could do for construction what a common format had done for transportation.

Headd at launch: *"was more of a beginning than anything else."*

## The design

Six CSV files: permits, permit history, contractors, permit-contractor, inspections,
publication info.

The core permits dataset defined **61 fields**: 11 required, 22 recommended, 28
optional. Either an application date or an issue date was required.

The required set was deliberately small. From contemporaneous coverage: *"The standard
keeps required fields to a minimum, making compliance by governments more likely."*

That was sound reasoning and it was not the problem.

The problem was named at launch, by the people building it: *"The hard part is getting
a whole bunch of people with a bunch of definitions to agree on a common definition."*

## The timeline

| Date | Event | Source |
|---|---|---|
| 2015-07-15 | BLDS 1.0 announced | GovTech, Route Fifty |
| 2015-2016 | Adoption grows to roughly 16 jurisdictions | Open Data Standards Directory |
| **2016-04-01** | **Last edit to the core permits specification** | Wiki revision history |
| 2016-08-05 | Last wiki edit of any kind | Wiki revision history |
| 2017-06-26 | Listed in the Open Data Standards Directory, stage: Draft | Directory entry |
| 2020-10-14 | Repository README edited, a dead service badge removed | Commit c62f127 |
| **2022-10-18** | **Marked unmaintained** | Commit 1e68a18 |
| 2023-05-23 | Last commit to the repository | Commit history |
| **2026-02-17** | **Issue #85 opened, asking how to classify a mixed-use building. No reply.** | Issue tracker |

The deprecation notice, verbatim:

> NOTE - this data standard is not being actively maintained, and is provided for
> informational purposes to those interested in building permit standards.

## The state of it now

| | |
|---|---|
| Version | 1.2 |
| Development stage | **Draft.** It never left draft. |
| Open issues | 41 |
| Closed issues | 40 |
| Pull requests | 0 |
| Releases | 0 |
| Forks | 7 |
| Successor | None found |
| permitdata.org | Redirects to an unrelated host |

Jurisdictions ever named as adopters or providers: Alameda CA, Bernalillo County NM,
Bend OR, Boston MA, Boulder CO, Chattanooga TN, Deschutes County OR, Fort Worth TX,
Framingham MA, Omaha NE, Raleigh NC, Reno NV, San Diego CA, Seattle WA, Tampa FL, and
one listed as "Charlotte, FL" which is probably Charlotte County FL.

**Whether any of them still publishes in BLDS format has not been verified.** It would
require checking each portal individually and is worth doing.

## The shape of the failure

The specification stopped being edited **eight months after launch**. The notice saying
so was added **six years and six months later**.

That gap is the whole story. BLDS was not cancelled, superseded or voted down. It was
abandoned quietly and left standing, while cities kept pointing at it and new people
kept arriving to use it. Somebody arrived in February 2026, ten and a half years after
launch, with a legitimate question about a real building, and there was nobody home.

## Why it failed

**BLDS was a publishing standard.** It described what a jurisdiction should emit.

That asks roughly 20,000 independent jurisdictions each to do additional work, on
their own budget, so that other people can benefit. Sixteen said yes. The rest
reasonably declined, and there was never a mechanism that did not require them.

**There were never any adapters.** The repository contains a specification and a
website. It does not contain, and never contained, code that reads an Accela instance,
or a Tyler instance, or a monthly PDF, and produces BLDS output. Every jurisdiction
that wanted to comply had to build that themselves, and so did every consumer who
wanted to read a jurisdiction that had not.

So the cost of participation stayed high for everyone on both sides, and the standard
had no way to grow except by persuasion.

## What filled the vacuum

Commercial aggregators built exactly the adapters BLDS lacked, privately, and sell
access to the normalized result. One advertises more than 3,600 jurisdictions and 217
million permit records, delivered through an API and cloud data warehouses.

This is a reasonable business. It is only possible because the open version does not
exist.

The public record of what is built in America is now most easily read by paying a
private company for it.

## What this project does differently

**It is a reading standard, not a publishing standard.** The jurisdiction does
nothing. The adapters read what is already published, in whatever shape it is already
in.

**The adapters are the deliverable.** A specification without adapters asks everyone to
do the hard part themselves, which is the thing that failed. Adapters are grouped by
platform rather than jurisdiction, because jurisdictions do not have 20,000 systems,
they buy from a handful of vendors. One Accela adapter reads every Accela jurisdiction.

**The field knowledge is published.** The reason nobody contributes an adapter today is
that the first mile is weeks of undocumented reverse engineering. See FIELD-MANUAL.md.

**It is designed to survive its maintainer.** BLDS belonged to eight companies and no
institution, and when those companies' priorities moved, there was nobody whose job it
was. Everything here is open licensed and archived independently from the first
release.

## On continuing rather than replacing

This specification maps to BLDS 1.2 field names wherever they overlap. The 2015 work
was good and the people who did it were right about the problem. What they were
missing was not a better field list.

Open issue #85, from February 2026, is still open. Answering it is part of the work.

---

## Sources

- GovTech, "9 Localities Commit to Open Data Standard for Construction, Building Permits," July 15, 2015
- Route Fifty, "Your Local Government Can Help Make a Permitting Data Standard Better," July 21, 2015
- github.com/open-data-standards/permitdata.org, commit and issue history, read December 6, 2026
- The project wiki, Core Permits Dataset Requirements, last revised April 1, 2016
- Open Data Standards Directory, BLDS entry, publisher-updated August 4, 2016

*Compiled December 6, 2026.*
