# Inspirántica Templates — Development

[Español](README.es.md)

A directory structure for development projects: the applications, their
documentation, source material, data, generated files and backups, each in its
own place.

Repository: <https://github.com/inspirantica/Inspirantica-Development-Template>

## Contents

    versions/
    ├── 1.0.0/
    ├── 1.0.1/
    ├── 1.0.2/
    ├── 1.0.3/
    ├── 1.0.4/
    ├── 2.0.0/
    ├── 2.0.1/
    └── 2.0.2/
        ├── en/    template in English
        └── es/    template in Spanish

Each version is a complete template, ready to copy. Both languages share the
same folders and file names; only the text is translated.

The latest version is the first entry in [CHANGELOG.md](CHANGELOG.md).

## Which version does a project use?

It is shown at the top of the project's `README.md`:

    > Template: **Inspirántica Templates — Development 2.0.2** (en)

The language in parentheses tells you which folder to compare against, for
example `versions/2.0.2/en/`.

## Updating a project

1. Check the version at the top of the project's `README.md`.
2. Read the [changelog](CHANGELOG.md) entries after that version. Each entry
   lists the paths that were added, changed or removed.
3. For each changed file, compare three copies: yours, the one in
   `versions/<your version>/` and the one in `versions/<latest version>/`.

| Did the template change it? | Did you edit it? | What to do |
|---|---|---|
| No | — | Nothing |
| Yes | No | Take the new file |
| Yes | Yes | Review both changes by hand |

4. Update the version line in the project's `README.md`.

## Versioning

- **Major** (2.0.0): something was moved, renamed or removed. Existing
  projects need to be reorganized.
- **Minor** (1.1.0): something was added. Existing projects keep working.
- **Patch** (1.0.1): wording or a rule changed; the structure did not.

Every version is released in both languages at the same time.
