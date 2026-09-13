# Backups

Local backups, organized by type and date. **Their contents are not
versioned**: only this README and the folders are, because backups contain real
data.

## Structure

    database/   database dumps
    files/      files uploaded by users

## File names

    YYYYMMDD-HHMM-{environment}-{name}.{ext}

    database/20260912-1430-dev-app.sql.gz
    database/20260912-1430-prod-app.sql.gz
    files/20260912-1430-prod-uploads.tar.gz

The date at the start keeps them sorted, just like `docs/sessions/` and `audits/`.

## Rules

**Development backups here; production backups off this machine.** This folder
lives on the same disk as the project: if the machine is lost, so are the
backups. Automate production backups to encrypted external storage, or use
your hosting provider's.

**Configuration files with secrets don't belong here.** Keep them in a password
manager.

**Don't rely on file extensions.** `.gitignore` excludes the whole folder,
because a file like `backup.sql.gz` doesn't match the `*.sql` rule.

**Restoring overwrites the target database.** When in doubt, restore into a new
database first and compare.
