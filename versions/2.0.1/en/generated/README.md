# Generated

Derivatives: anything produced **from something else** that can be produced
again.

## The rule

    Can it be produced again from something else?
      Yes  →  generated/
      No   →  source/

`source/` is authored and irreplaceable: lose the logo and you need the
designer again. `generated/` is derived: lose it and you generate it again.

The logo lives in `source/brand/`. The PNG exports of that logo, in different
sizes, live here.

Data that is part of a process goes elsewhere, in `data/`.

## What usually goes here

    screenshots
    PNG or JPG exports of SVG files
    images optimized or resized for the web
    PDF conversions
    rendered diagrams
    data extracts and reports

## Organization

One folder per job: each export, or each group of similar things, gets its own.
Nothing loose at the root. This is the exception to the three-siblings rule:
here the folder starts with the first one.

    generated/logo-png/
    generated/landing-screenshots/

## Size

It is versioned. If it ever fills up with heavy exports and the repository
grows too much, you can ignore it in `.gitignore`: everything here can be
regenerated, so nothing is lost.
