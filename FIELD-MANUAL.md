# Field Manual

What is not in anybody's documentation.

Every entry below was learned by getting it wrong first, against a live government
system, usually at some cost. None of it is published anywhere else that I have been
able to find. That absence is the reason permit data normalization is currently a
commercial product rather than a public one: the first mile is six weeks of
reverse engineering, so everyone who completes it has an incentive to keep it.

---

## 1. Transport

### 1.1 A browser costs 10 to 15 times the requests, and that is what gets you banned

The instinct with a JavaScript-heavy government portal is browser automation. It is
almost always wrong for a detail page.

A browser-driven read of one record meant a global search, a redirect, and a wave of
postback calls to expand collapsed sections: **10 to 15 requests per record instead
of one.**

That multiplier banned two separate IP addresses in one afternoon, including a
residential one that had run continuously for two weeks without ever being limited.
It tripped within seconds regardless of delay, worker count or source address.

**It is not the delay. It is not concurrency. It is the request multiplier.**

The replacement was a single plain GET per record. It has since run for hundreds of
hours with no rate limiting at all.

### 1.2 The collapsed sections are already in the HTML

The expanders on these portals toggle CSS. The data is in the initial response. A
plain GET already contains the valuation, the parcel number, the licensed
professional and the rest. Clicking to expand fetches nothing new and costs a request
each time.

**Prove a page requires JavaScript before using a browser.** Fetch it plainly and look
for the fields first. A page is only proven to need a browser after a plain request
has been tried and shown to lack the data.

### 1.3 There is a legitimate use for a browser

Driving an export form. Some portals expose a bulk CSV export reachable only by
operating form controls. That is a handful of requests producing thousands of records,
which is the opposite trade from per-record browsing.

The rule is not "never use a browser". It is **never use a browser for a per-record
read.**

### 1.4 Read the response body before theorizing

Delay, worker count and source address were each changed and blamed in turn, across
three rounds of debugging, before anyone read what the server was actually returning.

The answer was in the body the whole time: a 398-byte rate limit page.

### 1.5 Several jurisdictions share one host

Platform vendors host many jurisdictions on one domain. Reading two of them
concurrently is one host seeing double the rate, and the ban applies to all of them.

**Group adapters by host, not by jurisdiction, and serialize within a group.**

### 1.6 Record identifiers are usually addressable directly

These portals typically accept the public permit number as a URL parameter:

```
/Cap/CapDetail.aspx?Module=Permits&altId=<permit_number>
```

No session, no internal identifiers, no search step. Check for this before building
anything that walks a result grid.

---

## 2. The export is often better than the page

Counterintuitive and worth checking first.

On one platform the detail page carries **no dates at all**, verified by scanning the
whole document. The result grid has exactly one date column with no indication of what
it means, which is what produced fabricated zero-day approval intervals on 2,765
records.

The CSV export carries that same date column **plus a status column, and the status is
the only thing that says what the date means.**

The export was not a convenience. It was the only correct source.

---

## 3. Telling paperwork from construction

Jurisdictions file administrative records in the same system as real permits: plan
reviews, standard plan approvals, deferred submittals, traffic control plans,
barricade permits. Treating them as construction inflates every count.

### 3.1 The mechanical test

A record is paperwork rather than a job when it has **no valuation and never reaches
an issued status.**

Measured across four jurisdictions, the separation is clean:

```
REAL CONSTRUCTION                      addressed   valued   issued
  Standard Plan Permit                      1984     1595      420
  New Standard Home                          959      910      959
  Standard Plan SFD                          619      608      611

PAPERWORK
  Standard Plan                               51        0        0
  Residential Single/Multi Standard Plan       0        0        5
  Standard Plan Review                         0        0        0
```

### 3.2 The same words mean different things in different jurisdictions

"Standard Plan" is real construction in three jurisdictions above and paperwork in
three others. **This is why classification rules must be scoped per jurisdiction.**
Rules written for one jurisdiction and applied globally were measured as misclassifying
177 real permits across six other jurisdictions.

### 3.3 An address alone does not make it real

The 51 addressed paperwork records above include four at a single address and two at
city hall: repeated plan submittals against one sample lot. Zero carry a valuation or
an issue date.

### 3.4 Keep paperwork in the dataset

Mark it, do not delete it. It is a real record the jurisdiction published, with a
number, a date and a status. Filter at presentation, never at read.

---

## 4. Walk the whole signal hierarchy

The failure pattern is stopping at the first signal.

If the permit type is not unambiguous, read the description. Then the sub type, the
project name, the address, the parcel, the valuation, the status, the dates, the
contractor licence class. Keep going until it is unambiguous or you have run out of
signals, and then record it as unknown.

Three cases that looked like they needed a human ruling, each resolved by reading one
more field:

| Type says | Next signal says | Actually |
|---|---|---|
| Single or multi family | "2024 IRC REVIEW FOR STANDARD PLAN" | Plan review |
| New residential group home | "Name Change", "update to 9 residents" | Licensing action |
| "Single Family Residence" | 288 of 339 have no address, none issued, none valued | Plan review |

**Nobody can do this by hand at scale. That is the entire argument for the
infrastructure.**

---

## 5. Text matching has semantics, and they must agree

### 5.1 A trailing word boundary cannot follow punctuation

A regular expression of the form `\bKEYWORD\b` fails permanently when the keyword ends
in punctuation, because the trailing boundary demands a word character after the final
`)`.

Nine active rules across four jurisdictions matched **nothing, ever**. They looked
correct. They had plausible names.

### 5.2 The thing that hid it was the test tool

The rule checker used correct matching. The classifier did not. The checker reported
1,270 matches for a rule that had never once fired.

**If matching semantics change in the engine, change the checker in the same commit.**
A validator that does not share the engine's matching code is not a validator.

### 5.3 State the semantics per rule type

Different rule types legitimately need different matching. Exclusion rules may want
raw substring matching with no boundary. Trade rules want boundaries. Write it down,
because a reader cannot infer it and will assume wrongly.

---

## 6. Numbers that are lying to you

### 6.1 A round number is a silent row cap

Exactly 10,000 or exactly 5,000 rows returned is never a coincidence. It is the
platform's undocumented result limit. Paginate, or narrow the query until counts stop
landing on round numbers.

### 6.2 Sort key choice can silently truncate a result set

On one platform, paginating sorted by a date field returns an incomplete set, because
records sharing a timestamp have no stable order across pages. Sorting by the permit
number key returns everything.

**Paginate on a unique, stable, totally ordered field.** Never on a date.

### 6.3 Placeholder dates

`2000-01-01`, `1900-01-01`, and dates in the future are source typos that no validator
caught. One jurisdiction publishes a permit dated a year ahead. Range-check at read
time and store the original in the raw record either way.

### 6.4 A script's own output is not evidence

A script grades itself on input it selected. Reconcile counts against the source, not
against the log line the script printed about itself.

---

## 7. Operational rules

### 7.1 Never route a test through a resource you cannot replace

A residential connection used as a fallback for one jurisdiction with no other path
was burned validating a hypothesis about a server. It had never been limited in two
weeks of use.

### 7.2 Hash check every deployment before a long run

An eight-hour read against a stale copy of a script is eight hours gone. Compare
checksums, not timestamps.

### 7.3 Syntax check before deploying

Trivial, routinely skipped, and the failure mode is a cron job that reports success
while writing nothing.

### 7.4 A scheduled job is not a successful one

Check what it wrote, not that it ran. The most expensive failures in this project all
reported success.

### 7.5 Arguments are split on whitespace

A literal `"--apply --repair"` passed as a single string arrives as one argument,
option parsing sees neither flag, and the step runs, reports success, and writes
nothing.

---

## 8. What to do before writing any adapter

1. **Identify the platform, not the jurisdiction.** Check the portal hostname. If an
   adapter already exists for that platform, clone its transport and change the
   configuration.
2. **Fetch one record with a plain GET.** Look for the fields before assuming you need
   a browser.
3. **Find out whether a bulk export exists**, and whether it carries fields the detail
   page lacks.
4. **Find the status column** before trusting any date column.
5. **Count the records the source claims to have**, and compare it to what you
   received. Watch for round numbers.
6. **Read the raw record for twenty permits by hand.** Every rule in this manual
   exists because somebody did not.
