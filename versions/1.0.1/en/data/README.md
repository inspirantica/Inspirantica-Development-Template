# Data

Data used in a process: imports, analysis, reports or loading information into
the application. **Its contents are not versioned** by default, because data is
often heavy or contains personal information. Only this README and the folders
are versioned.

If the project doesn't work with data, delete this folder.

## Structure

    raw/         original data, exactly as received
    processed/   cleaned, combined or transformed data

## Rules

**Never modify `raw/`.** If something needs fixing, fix it while processing
and put the result in `processed/`. That way you can always start again from
the original.

**`processed/` can be produced again from `raw/`.** Write down how: the script,
the tool or the steps. Without that, processed data becomes irreplaceable.

**It is not the same as `generated/`.** `generated/` holds standalone exports
and screenshots; `data/` holds data that is part of a process.

**It is not the application's database either.** Migrations live inside the
application, and dumps live in `backups/`.

## Versioning data

If the data is small and contains no personal information, you can version it:
remove the `data/` block from the root `.gitignore`.
