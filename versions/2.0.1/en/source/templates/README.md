# Templates

Finished, reusable artifacts. The opposite of `sandbox/`.

    email/        HTML email templates
    components/   standalone reusable components
    pages/        complete page layouts

## What goes here and what doesn't

**Yes:** an email template ready to use, a component you will reuse across
projects or sections, a finished layout.

**No:** tests and variants, which go in `sandbox/`, or code that already lives
inside an application, which goes in `apps/`.

## How it differs from `apps/`

If an application uses the file directly, it belongs in `apps/`. This folder
holds the canonical reference version of a template, which is then adapted or
copied wherever it is needed.
