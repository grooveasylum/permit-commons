# Classification rules

Rules are **text files**, not schema migrations. Edit the file, re-run the loader.

```
rules/_global.txt        work language shared across jurisdictions
rules/<jurisdiction>.txt that jurisdiction's own vocabulary
```

## Format

```
keyword: traffic control plan (temp)
not_a_lead: yes
priority: 200
notes: lane closure, 501 records, zero issued

keyword: sfr-custom in subdivision
events: new_residential
priority: 50
trades: landscape, turf, fence, solar, roofing, electrical
```

`events:` and `trades:` take comma-separated lists. A permit accumulates the union of
every matching rule's trades.

## Scope is decided by the string's nature, not its match count

A keyword matching only one jurisdiction today is still **global** if it is ordinary
English. "story residence" matches one jurisdiction now, but if another writes it
tomorrow it should fire.

A keyword is **scoped** when it is local vocabulary. A jurisdiction's internal
residential prefix means nothing anywhere else, and firing it globally is a false
positive waiting for another jurisdiction to reuse the letters.

Measured: rules written for one jurisdiction and left global would have
misclassified **177 real permits across six other jurisdictions.**

## Matching semantics differ by rule type, deliberately

| Type | Matching |
|---|---|
| Trade and event rules | Word boundary, applied only where the keyword's own edge is a word character |
| Exclusion rules | Raw substring, no boundary. Minimum 8 characters, enforced by the loader |

The boundary condition matters. An unconditional trailing `\b` can never match a
keyword ending in punctuation, because it demands a word character after the final
`)`. That silently killed nine rules across four jurisdictions. See FIELD-MANUAL.md
section 5.

## Precedence

```
1. priority DESC       explicit
2. jurisdiction over global
3. id ASC              stable
```

Exclusion rules sit above jurisdiction trade rules deliberately.

**The trade loop does not stop at the first match.** It runs every matching rule and
unions the trades, so priority does not rank trades. It decides which event is
recorded and which exclusion rule claims a record.

## Exact-scope rules

A rule may declare that it fires only on an exact match of the whole description, and
that its trades **replace** rather than union.

Both halves are required. Exact matching alone still unions, so a short repair permit
keeps the full new-build bundle and merely gains two more trades. Replacing alone
strips legitimate multi-trade permits that happen to contain the phrase.

Measured effect where correctly applied: 17.1 trades down to 2.0 on the records that
should carry two, while 563 genuinely long permits kept their average of 10.6.

## Checking rules without writing

```
load-classifier-rules.php --check     hit count per rule, writes nothing
load-classifier-rules.php --dry       diff, writes nothing
```

**The checker must share the engine's matching code.** A checker with its own
implementation reported 1,270 matches for a rule that had never fired once.
