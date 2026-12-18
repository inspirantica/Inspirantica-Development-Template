# Decisions

One document per significant decision: what was chosen, which other options
existed and what consequences it brings. It explains, months later, why the
project is the way it is.

It follows the *Architecture Decision Records* (ADR) format, in its lightweight
[MADR](https://adr.github.io/madr/) variant.

## File names

    NNNN-title-with-dashes.md

    0001-choose-database.md
    0002-store-files-off-the-server.md

The number is sequential and never reused.

## What deserves a record

A decision that would be costly to reverse or that someone might question
later: a technology, an external service, a way to organize the code or a
scope limit. Small changes go in the changelog.

## Rules

**An accepted decision is never rewritten.** If it changes, write a new one and
only update the status of the old one: "superseded by 0007". That keeps the
history of why the decision changed.

**A decision records a moment; it does not bind the future.** It was made with
what was known then and for that version of the project. Being written down
does not keep it in force: if conditions changed, write a new one.

**Keep it short.** One page is usually enough. Write it for whoever comes next,
even if that person is you.

## Template

    # NNNN — Title

    - Status: proposed | accepted | superseded by NNNN | deprecated
    - Date: YYYY-MM-DD

    ## Context
    The problem and the factors that shape the decision.

    ## Considered options
    - Option A
    - Option B

    ## Decision
    What was chosen and why.

    ## Consequences
    What becomes easier and what becomes harder. All of them, not just the good ones.
