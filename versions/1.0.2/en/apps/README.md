# Apps

One folder per application. Each one is installed and deployed separately, and
has its own `README.md` and `CHANGELOG.md`.

    web/          website or web application
    landingpage/  standalone landing page
    mobile/       mobile application
    admin/        admin panel with its own codebase

## Rules

**Name each folder by its role:** `web`, `api`, `admin`, `mobile`. Don't
repeat the project name, which is already in the parent folder.

**A framework with its frontend is a single application.** Laravel with React
built by Vite, for example, lives entirely in `web/`. An admin panel that is
part of that same application stays there too: `admin/` is for a panel with
its own codebase.

**Delete the folders the project doesn't use**, and add them when the
application appears.

## Dependencies

Each application keeps its own build tooling: `package.json`, `composer.json`
and their lock files. Installed dependencies, such as `node_modules` and
`vendor`, are not versioned.
