# Option codes are letters, not integers

The snapshot refers to Options by a short label (ADR-0004, ADR-0011) and both
rankers write one label per row in rank order. With integer labels `1..N`, a
rank position is always a valid label, so a model that writes its place
where the Option belongs produces a row the parser cannot tell from a right
one: the local model, Opus and GLM have each done it, and the sweep stored a Catalog
in alphabetical order as a ranking. **Options are labelled with letter codes
(`A`…`Z`, `AA`…), so a rank written as a code resolves to nothing, the reply
falls under the ranked-share bar and is refused.** The code replaces the
number everywhere the snapshot named one — candidates, Log and Rejection rows,
the candidate checklist — and both prompts call it the Option's code.

A model can still write the Catalog as a ranking another way: valid codes,
copied in the checklist's code order rather than its own (qwen4-35b, two
days in twenty on prompt v22, under a right brief). Letters can't catch
that, so **the app refuses a Prepared ranking of ten or more rows whose
codes run in Catalog order** (`inCatalogOrder` in `lib/prepared-note.ts`)
and keeps the last good note; a shorter list is let through, since a real
ranking of a few Options can fall in that order. The backtest's
`catalogOrder` flag is the same function and still scores such a day.

## Considered options

- **Keep integers and cross-check each row against a name column.** This was
  v10–v13. The name column grew its own defects (shared names, `|` in a name,
  unmatched names leaking into the rationale) and a four-column row defeated
  the check anyway; each new reply shape needed a new parser branch.
- **Keep integers and offset them (`101..`).** Disjoint only while the Catalog
  stays under 100, and a model that drops a digit is back in the collision.
- **A rank column of its own**, so the rank has a home. Reintroduces
  column-position parsing, which is what failed.
