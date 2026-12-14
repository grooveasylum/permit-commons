# The Permit Record Specification

**Version 0.1, draft.** Extracted from a system holding 112,963 records from 13
jurisdictions across 5 platform families. Every rule below was forced by a real
source that violated the obvious assumption.

Field names map to **BLDS 1.2** where they overlap. BLDS names are given in the
`BLDS` column so that a jurisdiction already publishing BLDS can be read without
translation, and so that this specification is a continuation of that work rather
than a competitor to it.

---

## 1. Design rules

These come before the field list because they decide what the field list means.

### 1.1 The jurisdiction changes nothing

A jurisdiction is never asked to publish differently. This specification describes
what a reader produces, not what a publisher emits. BLDS inverted this and sixteen
cities were as far as it got.

### 1.2 Capture every field the source publishes

Every adapter stores the complete source record alongside the normalized one. A field
that looks useless at read time is a field the classifier cannot use later.

This is not theoretical. One jurisdiction publishes `project_name`, which for 339
records was the only place the string identifying them as plan reviews rather than
real construction appeared. The description said "Single Family Residence". The
project name said `"... - STND PLAN"`. The data was captured and ignored, and 339
records carried the wrong classification until somebody read the raw record.

### 1.3 Missing means null, never synthesized

If a jurisdiction does not publish an application date, the application date is null.
It is not the issue date. It is not the record creation date.

One adapter wrote a results-grid date into both `applied_date` and `issued_date`,
fabricating a zero-day approval interval on 1,348 records. Those records looked like
the fastest permitting in the country.

### 1.4 Separate fetching from parsing

An adapter is two programs. The first takes the network and writes files. The second
takes files and writes records. It is never one program.

A parser fix must never cost a re-crawl. One early adapter downloaded to a temporary
file deleted on exit, so 4,585 records were parsed from documents that no longer
existed and could not be re-parsed when the parser was corrected.

### 1.5 Provenance is mandatory

Every normalized record retains the raw source record and the jurisdiction it came
from. Normalization is lossy and reversible only if the original survives.

---

## 2. Record identity

**This is the hardest part of the specification and the most expensive to get wrong.**

### 2.1 The key is the jurisdiction plus the permit number

```
canonical_key = <jurisdiction>:<permit_number>
```

### 2.2 Why not address plus date

The intuitive key is normalized address plus issue date. It fails in both directions
simultaneously, and it fails silently.

**Collapse.** Several permits at one address on one day merge into a single record.
Measured across 13 jurisdictions: **4,958 records destroyed.** One jurisdiction's
record held eleven different permit numbers. One city accounted for 3,500 of them.

**Split.** One permit covering several addresses becomes several records. 68 groups.
One tenant improvement existed twice because it listed both the building address and
a suite address.

**Cross-contamination**, which is the one nobody predicts. A collapsed record does not
only lose the absorbed permits. It starts reporting *their* values. One record was
storing another permit's application date, which made that jurisdiction's approval
intervals look fabricated. They were not. They were a different permit's intervals.

### 2.3 Before adopting the key for a jurisdiction, prove it

Four properties, each measured against real data, not assumed:

1. Permit numbers are unique within the jurisdiction
2. No records merge across jurisdiction boundaries
3. No temporary-to-final number pairings exist
4. A fully linked jurisdiction collapses zero records on the proposed key

### 2.4 Migration is a separate, ordered operation

Existing records must be re-keyed *before* the adapter is switched. Switching first
means the next read computes a new key, finds no match against the old one, and
inserts a duplicate of every record in that jurisdiction.

---

## 3. Dates

Dates are where jurisdictions diverge most and where comparison lives or dies.

### 3.1 The four dates

| Field | BLDS | Meaning |
|---|---|---|
| `applied_date` | `AppliedDate` | Application received by the jurisdiction |
| `issued_date` | `IssuedDate` | Permit issued, work may begin |
| `finaled_date` | `CompletedDate` | Final inspection passed |
| `expires_date` | *none* | Permit lapses if unused |

BLDS requires either `AppliedDate` or `IssuedDate`. So does this.

### 3.2 A single date column is not a date

Several platforms publish one date column whose meaning depends on a separate status
column. `Date` plus `Status = Issued` is an issue date. The same column with
`Status = Submitted` is an application date.

**An adapter that reads the date column without the status column produces fiction.**
This is the single most common error and it is invisible in the output, because the
records look complete.

### 3.3 Feeds filter on different dates, and this decides your read window

- **Issued-date feeds.** A permit applied for in 2024 and issued yesterday is caught
  by a short window.
- **Applied-date feeds.** The same permit is **missed permanently**, because its
  application date sits outside the window no matter what has happened since.

A permit can sit in review for 18 months. Therefore an adapter declares two windows
explicitly, an incremental one and a backfill one, and **refuses to run if only one is
declared.** Falling back from one to the other produces either a two-year read every
night or a seven-day read during a backfill, and both failures are invisible.

### 3.4 Records with no issue date are data, not noise

A permit applied for and not yet issued is the entire input to any measure of
permitting duration. It is never filtered out.

Of 112,963 records held, **15,019 are applied and not yet issued**, and 7,761 were
applied for before the current year, reaching back to 2016.

### 3.5 Guard client-side, not with a query window

A source-side window constrains only the column it names. A request for
`issued_date >= X` returns rows carrying any application date at all. Windows also
depend on a caller passing the right flag, so a backfill re-admits what the window
excluded. A client-side guard does not.

---

## 4. Core fields

**R** = required, **S** = recommended, **O** = optional.

| Field | BLDS 1.2 | | Notes |
|---|---|---|---|
| `source` | `Jurisdiction` | R | Jurisdiction slug, stable |
| `permit_number` | `PermitNum` | R | As the jurisdiction publishes it |
| `applied_date` | `AppliedDate` | R* | *One of applied or issued |
| `issued_date` | `IssuedDate` | R* | |
| `address` | `OriginalAddress1` | R | Verbatim from source |
| `normalized_address` | *none* | R | Derived, for matching only, never authoritative |
| `city` | `OriginalCity` | R | |
| `state` | `OriginalState` | R | |
| `zip` | `OriginalZip` | S | |
| `work_description` | `Description` | S | Free text, the primary classification signal |
| `permit_type` | `PermitType` | S | Jurisdiction vocabulary, not normalized |
| `sub_type` | `PermitTypeDesc` | O | |
| `work_class` | `WorkClass` | O | |
| `status` | `StatusCurrent` | S | Jurisdiction vocabulary |
| `estimated_cost` | `EstProjectCost` | S | |
| `parcel_number` | `PIN` | S | Assessor parcel identifier |
| `lat` / `lng` | `Latitude` / `Longitude` | O | Only if the source states them. See 6.2 |
| `square_feet` | `TotalSqFt` | O | |
| `finaled_date` | `CompletedDate` | O | |
| `expires_date` | *none* | O | |
| `fee` | `Fee` | O | |
| `contractor_name` | `ContractorCompanyName` | S | |
| `contractor_license` | `ContractorLicNum` | S | |
| `applicant_name` | *none* | S | See 5 |
| `owner_name` | *none* | S | See 5 |
| `project_name` | *none* | O | Often load-bearing. See 1.2 |
| `source_detail_url` | `Link` | S | |
| `raw` | `ExtraFields` | R | Complete source record |

The implementation carries 112 columns. The excess is jurisdiction-specific and
belongs in `raw`. This list is what a reader can rely on.

---

## 5. Three parties, not one

A permit names up to three distinct parties and conflating them is a correctness bug.

| Party | Who |
|---|---|
| **Owner** | The titleholder of record |
| **Applicant** | Whoever filed. Often a permit expediter or a builder |
| **Contractor** | Whoever performs the work |

They are routinely different people. One jurisdiction's `owner_name` holds the
*applicant*, a homebuilder, while the assessor holds the actual titleholder. Agreement
between a city's owner field and the county's was **26.3%**, and the county was right.

An adapter that maps all three to one field destroys the distinction permanently.

---

## 6. Enrichment

### 6.1 Local joins before network calls

Where a public parcel roll is available in bulk, load it once and join locally. The
alternative is one network call per record for data that could have been a join.

Ordering matters more than it appears. Running jurisdiction-level enrichment *before*
a county join means every enricher sees an empty owner field and fetches a page for a
value the county would have supplied from local data. Measured: two jurisdictions held
17,336 parcel numbers and 7,448 owner names fewer than they should have, purely
because of step order.

### 6.2 Do not geocode to assign a parcel

Address-to-coordinate geocoding placed **357 of 2,079 records on the wrong parcel**,
a 17% error rate, and every error was silent and plausible.

Use the jurisdiction's stated parcel number. Where it does not state one, use the
county's own address crosswalk. One jurisdiction went from 69.1% to 87.5% parcel
coverage by using the city's published crosswalk instead of geocoding.

---

## 7. Classification

Classification is downstream of this specification and deliberately separate, but the
storage shape is part of it.

| Concept | Shape | Means |
|---|---|---|
| Trades | set | Which trades the scope of work requires |
| Events | set | What kind of job it is |
| Audience | scalar | Residential, commercial or unknown |

**All three are sets or scalars by nature, and storing a set as a scalar is a bug.**
A permit requires many trades. Storing one destroys the rest.

**Unknown is published, with its reason.** A reader may have information we do not.
Dropping records we could not classify silently shrinks the dataset and hides the
gap.

Rules live in editable text files scoped per jurisdiction, never in schema migrations.
Vocabulary is local: the same phrase means real construction in one jurisdiction and
paperwork in another.

---

## 8. What this specification does not do

- It does not define a permit workflow. Jurisdictions have systems for that.
- It does not require any jurisdiction to publish anything.
- It does not normalize jurisdiction vocabulary into a controlled list. `permit_type`
  is preserved verbatim. Mapping to a controlled vocabulary is a separate, lossy layer
  and belongs above this one, which is where BLDS put its `*Mapped` fields.
- It does not claim completeness. It claims that what it contains was forced by real
  data.

---

## 9. Open questions

Honest gaps, listed because a specification that hides them is not usable.

1. **Controlled vocabulary.** BLDS defined `PermitClassMapped` and `WorkClassMapped`
   and the last open issue on that repository, filed February 2026 and never
   answered, asks how to classify a mixed-use building. The question is still open.
2. **Inspections and status history.** BLDS defined both. This implementation stores
   status history and does not yet specify it.
3. **Multi-address permits.** A permit covering a corridor or several parcels is
   stored with one primary address and the rest in a secondary table. Not yet
   specified.
4. **Jurisdiction identifiers.** Slugs are currently local strings. They should
   probably be Census GEOIDs.
5. **Versioning policy.** Not yet defined.

---

*Mapped against BLDS 1.2, which stopped being edited on 2016-04-01 and was marked
unmaintained on 2022-10-18. See BLDS.md.*
