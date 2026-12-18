# Packages

Code shared across the applications in `apps/`: anything more than one app
would use. It lives inside `apps/` but is not an application: it is not
deployed on its own. If the project only has a single app, this folder doesn't
apply: delete it.

    ui/       components + design system
    types/    contracts, Zod schemas
    lib/      utilities, fetchers, auth client
    config/   eslint, tsconfig, tailwind preset
    db/       schema + migrations, if the database is shared

## Rules

**None of these folders exist until they're needed.** A file becomes a
folder once it has three siblings: create one when the first piece of
shared code needs it, not before.

**`db/` only applies if several apps use the same database.** If only one
app uses it, the schema and migrations live inside that app instead.
