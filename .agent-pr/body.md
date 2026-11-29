## What

Two things, and the second is the one that matters.

**1. The tip is scrubbed.** Ten comments across seven files carried a
person's first name. They are now described instead of attributed:

- `app/hmi/routes.py` - four comments; the receivables worklist's
  header, the sentence that records where the feature came from, and
  the line that quotes the requirement. Each now says "the operator"
  or "the ask".
- `app/hmi/templates/_receivables_partial.html` and
  `app/hmi/templates/invoices.html` - the same header and the same
  attribution.
- `schema/migrations/2026-11-02_invoice_customer_id_nullable.sql` and
  `schema/migrations/2026-11-02_ocr_queue_expense_cascade.sql` - a
  reference to a branch named after the owner, which reads "on the
  deployed main and origin/main" now.
- `scripts/run_weekly_payroll.py` - the comment that records why the
  days/rate/net defaults changed.
- `tests/test_account_title.py` - a docstring that opened with the
  owner's name.

**2. The gate can now SEE that shape.** This is the part that stops it
happening again, and it is why this is a PR rather than a one-off edit.

`scripts/check_no_identifiers.py` reported **GREEN** on every one of
those trees. Two rules had been looking for a name and neither could
see these:

- the name-shaped rule matches **two** capitalised words, so a **lone**
  first name can never match it;
- the contact-keyword rule needs "CEO" or "Attn" **on the same line**,
  and a comment is not a contact.

So a comment that attributed an idea to a person by first name was
invisible to both. Two new rules match the SHAPE instead:

- a possessive capitalised word in front of an attribution noun
  ("X's ask", "X's change");
- a comment line that is a bare capitalised word followed by a colon
  ("X: ...").

Both run over the whole file rather than line by line, so an
attribution split across two comment lines is still seen.

## The allowlist, and why it is long

A rule that fires on every capitalised word in a comment is a rule
nobody reads, so the ordinary words that shape produces are named
explicitly: "Employee's", "Xero's", "Python's", "Usage:", "Note:",
"Date:", "Schedule:", "Portal:" and the rest. Every entry is a
product, a role, a language or a documentation heading - not a person.
**THE SOURCE OF THE GATE MUST NOT CARRY WHAT THE GATE REFUSES**, so
the self-test assembles its samples from parts and the gate's own
comments spell their examples as placeholders.

## Proven

- The new rules fire on the pre-scrub tree: **three findings** at
  `ce26bc5`, one per leak shape.
- The scrubbed tree is **GREEN** (195 tracked files, 0 findings).
- **Three mutations, each caught**: restoring the possessive
  attribution, restoring the bare-word attribution (with and without a
  quotation), and restoring the docstring attribution each fail the
  scan.
- Removing the rule body makes the **self-test fail** (2 failures).
- Full suite: **589 passed, 4 skipped**, live-prod counts unchanged
  (228 expenses, 23 invoices, 7 customers) and the business address
  intact.
- Secret scan green (tree + full history + commit messages).

## What this does NOT fix

The **history** still carries the names: a fresh clone of `main` has
them in 22 of its 68 commits, and `refs/pull/*` still serve them. A
tree rewrite cannot reach an unreachable commit - that needs the
history rewrite plus GitHub Support, which is a separate decision and
a separate piece of work.

This PR makes the **tip** clean and makes the gate blind to that
shape no longer. It does not make the repository's history clean.
