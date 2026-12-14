# Adapters

An adapter reads one **platform family**, not one jurisdiction. Jurisdictions do not
have 20,000 systems. They buy from a handful of vendors.

## The two-program rule

Every adapter is two programs:

```
fetch-<jurisdiction>-<source>     network -> files.   Never touches the database.
ingest-<jurisdiction>-<source>    files -> records.   Never touches the network.
```

This is not style. A parser fix must never cost a re-crawl. One early adapter
downloaded to a temporary file deleted on exit, so 4,585 records were parsed from
documents that no longer existed, and when the parser was corrected the source was
gone.

Raw responses are kept. They are the only evidence of what the jurisdiction actually
said.

## The families

| Family | Transport | Notes |
|---|---|---|
| Accela Citizen Access | Plain GET per record, permit number as URL parameter | Many jurisdictions share one host. Serialize per host. See FIELD-MANUAL 1.1 |
| Tyler EnerGov | JSON search API, then detail calls | Paginate on the permit number key, never a date. See FIELD-MANUAL 6.2 |
| ArcGIS REST | Standard feature query | Watch for the 10,000 row cap |
| Socrata | Standard SODA query | |
| Document ingest | PDF, XLSX, CSV | The jurisdictions with no portal, and no commercial coverage either |

## Included here

Three adapters, chosen to span the hard cases rather than to be a complete set:

- **A JSON search API.** Pagination, result caps, sort key selection.
- **An HTML portal with no API.** Rate limiting, request multipliers, direct record
  addressing.
- **A monthly PDF.** No portal at all, address crosswalks, text extraction.

The remaining ten in the production system are the same patterns with different
configuration.

## Before writing a new one

See FIELD-MANUAL.md section 8. The short version:

1. Identify the **platform**, not the jurisdiction. Check the portal hostname. If an
   adapter exists for that platform, clone its transport.
2. Fetch one record plainly before assuming you need a browser.
3. Find out whether a bulk export exists, and whether it carries fields the detail
   page lacks. Often it does.
4. Find the **status column** before trusting any date column.
5. Read twenty raw records by hand.

## Two windows, declared explicitly

An adapter declares an incremental window and a backfill window separately, and
**fails to start if only one is declared.**

Falling back from one to the other produces either a two-year read every night or a
seven-day read during a backfill. Both failures are invisible: the run completes,
reports success, and the row counts look plausible.

The windows are genuinely different queries. On an application-date feed, a permit
applied for two years ago and issued last night is outside every short window, forever,
no matter what has happened since. That permit is exactly the one that matters for
measuring how long approval took.
