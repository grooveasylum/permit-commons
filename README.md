# Permit Commons

**An open specification and adapter stack for reading public building permit records,
in whatever shape the jurisdiction already publishes them.**

The jurisdiction changes nothing. We read what is already there.

---

## The problem

Every building in America is documented by a permit. Who is building, where, what it
cost, how long approval took. These are public records.

They are unreadable at any scale past one city.

There are roughly 20,000 permitting jurisdictions in the United States and each one
independently decides what a permit record is. Not only the fields. The *meaning* of
the fields. One city's single date column is an issue date for some records and an
application date for others, and the only way to tell is a separate status column.
Another city publishes no application date at all, so it can never contribute to a
measure of how long permits take. A third uses `2000-01-01` as a placeholder for
"unknown".

This is not a formatting problem. It is a semantics problem, and it is why permit
data is currently readable only by people who pay for it.

## This has been tried once

On July 15, 2015 eight civic technology companies launched **BLDS**, the Building and
Land Development Specification. Accela led it. Zillow, BuildFax, Socrata, SiteCompli,
DR-i-VE Decisions, Buildingeye and Civic Insight joined. Mark Headd, then Accela's
developer evangelist and formerly Philadelphia's Chief Data Officer, drove it.

About sixteen jurisdictions adopted it, including Boston, Seattle and San Diego
County. The specification was good: 61 fields, 11 of them required, deliberately few
so that compliance would be likely.

The timeline after that:

| Date | What happened |
|---|---|
| 2015-07-15 | BLDS 1.0 launches |
| 2016-04-01 | Last edit to the core permits specification |
| 2016-08-05 | Last edit to the wiki, of any kind |
| 2022-10-18 | Maintainer adds: *"this data standard is not being actively maintained"* |
| 2023-05-23 | Last commit to the repository |
| 2026-02-17 | Someone opens an issue asking how to classify a mixed-use building |
| | No reply. |

41 open issues. Zero pull requests. No releases. No fork. No successor.
`permitdata.org` now redirects to an unrelated host. The specification never left
draft status.

**It did not get killed. It was abandoned quietly and left standing, while cities
kept pointing at it.**

### Why it failed

BLDS was a *publishing* standard. It asked every jurisdiction to do extra work so that
everybody else would benefit. They declined, which was rational.

There were never any adapters. Nobody shipped the code that reads a city as it
already is.

Commercial aggregators then did exactly that work, privately, and sell access back to
the public records they normalized. That is a reasonable business and it is only
possible because the open version does not exist.

## What this is

The half BLDS never built.

1. **A specification.** A versioned permit record contract, with explicit semantics
   for the fields that actually diverge between jurisdictions, above all the dates.
   Mapped to BLDS 1.2 field names wherever they overlap, because the point is to
   revive that work rather than replace it.

2. **Adapters.** Open implementations against the platform families that jurisdictions
   actually run, not against individual cities. One Accela adapter reads every Accela
   jurisdiction. The per-jurisdiction work after that is configuration.

3. **A field manual.** The things that are not in anybody's documentation: transport
   patterns that survive rate limiting, why a browser gets an IP banned where a plain
   GET does not, how to tell a plan review from a real construction permit, what a
   missing date means.

4. **A published dataset**, archived where it outlives its maintainer.

## Current state

This repository is an extract from a working system, published as evidence while the
specification is written. It is not yet a general-purpose library.

Running in production today:

| | |
|---|---|
| Jurisdictions | 13, Phoenix metropolitan area |
| Permit records | 112,963 |
| Contractor records | 59,276 |
| Classifier rules | 838, in editable text files |
| Adapter families | 5 |

**Adapter families built and proven:**

| Family | Proven against | Reads |
|---|---|---|
| Accela Citizen Access | 8 jurisdictions | Any Accela jurisdiction |
| Tyler EnerGov | 2 jurisdictions | Any EnerGov jurisdiction |
| ArcGIS REST | 4 jurisdictions | Any ArcGIS-published feed |
| Socrata | 1 jurisdiction | Any Socrata open data portal |
| Document ingest (PDF, XLSX, CSV) | 4 jurisdictions | Jurisdictions with no portal at all |

The document adapter matters more than it looks. A jurisdiction with no portal has no
commercial solution either, because there is no margin in scraping a town that
publishes a monthly PDF.

## What is in this repository

```
SPEC.md                     the permit record contract
FIELD-MANUAL.md             what is not in anybody's documentation
BLDS.md                     the full history, with sources
lib/permits-lib.php         the normalizer: identity, merge policy, date floor
lib/chains.php              pipeline ordering and the two-window model
adapters/                   three representative adapters
rules/                      the classification rule format
```

Three adapters are included rather than thirteen, chosen to span the hard cases: a
JSON API with a search endpoint, an HTML portal with no API, and a monthly PDF.

**Not included:** subscriber management, billing, email delivery, outreach, any
credential. Those belong to the commercial product that funded this work and have no
place in a commons.

## On the commercial product

This work exists because of [Permit Lister](https://permitlister.com), a subscription
service that sells trade-matched permit leads to contractors. That product is a moat.
Its commercial value depends on other people not being able to read this data.

The specification and the adapters are the opposite, and separating them is the point.
The commons layer must not depend on any one company surviving, including mine. That
is specifically the failure that ended BLDS, whose specification belonged to eight
companies and no institution.

Everything here is open licensed and archived from the first release. If I stop,
somebody picks it up.

## Licence

Code: Apache 2.0. Specification and documentation: CC BY 4.0.

## Contact

mail@middlemaan.com
