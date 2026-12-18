# Apps

One folder per application. Each one is installed and deployed separately, and
has its own `README.md` and `CHANGELOG.md`.

    web/          website or web application
    landingpage/  standalone landing page
    mobile/       mobile application
    admin/        admin panel with its own codebase
    packages/     code shared across the apps; not an application

## Rules

**Name each folder by its role:** `web`, `api`, `admin`, `mobile`. Don't
repeat the project name, which is already in the parent folder.

**A framework with its frontend is a single application.** Laravel with React
built by Vite, for example, lives entirely in `web/`. An admin panel that is
part of that same application stays there too: `admin/` is for a panel with
its own codebase.

**`packages/` is the exception: it is not an application.** It is not deployed
on its own and has no `CHANGELOG.md`; it holds code that several apps use.
Details in `packages/README.md`.

**Delete the folders the project doesn't use**, and add them when the
application appears.

## Dependencies

Each application keeps its own build tooling: `package.json`, `composer.json`
and their lock files. Installed dependencies, such as `node_modules` and
`vendor`, are not versioned.
