# Package metadata

Treat the README opening, `package.json.description` and `keywords` as one documentation surface.
Review them together whenever the package's responsibility changes.

## Package renames

When renaming an `@itrocks/*` package, update the corresponding GitHub repository description to match
`package.json.description`. Update the package's name, links and description in the it.rocks catalogue in `../www`,
relative to the application root. If `../www` cannot be found, tell the developer to update the catalogue.

## Description

Describe the existing public capability in one phrase, without a trailing full stop.
The first sentence after the README title must reproduce it exactly, adding only the full stop.
Put qualifications in a separate sentence.

Use present tense, a concrete subject and the defining environment only when relevant.
Avoid the package name, version claims, marketing adjectives and secondary feature lists.

## Keywords

Use unique, relevant search terms drawn from the package's capability, operations, platform and technologies.
Every `@itrocks/*` package must include `it.rocks` and at least one scope keyword in `package.json.keywords`:

- `backend` for backend packages.
- `front-end` for browser or user interface packages, including CSS-only packages.
- Both `backend` and `front-end` for packages covering both scopes.

Apply this rule systematically when creating a package or updating its scope.
Prefer 7–15 terms; relevance takes precedence over the count.
Use lowercase except established acronyms; sort alphabetically, ignoring case.
Do not add vague terms, dependency inventories or spelling variants merely to increase the count.

Parse the JSON and check description agreement, mandatory keywords, keyword uniqueness and ordering after editing.
