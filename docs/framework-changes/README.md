# Framework changes

Apply [package versioning](#package-versioning) as soon as the first file of a package is modified.

Read the affected package's README and local instructions, then select the applicable conventions:

- Stylesheets: [SCSS and assets](architecture/scss-and-assets.md).
- Source or tests: [coding conventions](../framework-usage/coding-conventions.md).
- Markdown: [documentation conventions](documentation/markdown.md).
- README: [README content](documentation/readme.md).
- Package name, description or keywords: [package metadata](documentation/package-metadata.md).
- Adding dependencies: [framework reuse and extension](architecture/framework-reuse.md).
- Dependency configuration documentation: [dependency documentation](documentation/dependencies.md).
- Architecture or integration contract: select the relevant [architecture guide](architecture/README.md).

For a new package, read [structure and build](architecture/package-structure-and-build.md),
[boundaries](architecture/package-boundaries.md), [reuse](architecture/framework-reuse.md),
README content and package metadata. Read coding conventions only if adding source.

A local implementation change preserving existing contracts does not require architecture reading.

For setup, rebuilds, dependency reviews and releases, see [development tools](development-tools.md).
The full dependency audit is optional: consider it before a major release or run it at the developer's request.

## Package versioning

When modifying a framework package, update its `package.json` version as soon as the first file is changed.

- Increment the patch number for backwards-compatible changes, including new features, fixes and documentation.
- Increment the minor number for breaking changes, including in `0.x`. For a substantial backwards-compatible
  feature, use a minor increment only when Baptiste Pillot explicitly requests it.
- Change the major number only when Baptiste Pillot has explicitly decided on the new major version. If proposing a
  major change, inform him and wait for his decision before changing the number.

First inspect `git diff HEAD -- package.json` in that package's repository, covering staged and unstaged changes.
Compare the working version with `HEAD`. Keep an increment that follows the rules above or a version already
published for these changes. If a pending change to the major number has no explicit approval, flag it to
Baptiste and leave that version entry as found until he decides.
Otherwise, increment the required component from the `HEAD` version and reset lower components to zero.
Do not increment again for each file or follow-up change within the same pending development.

Reassess the level when the scope changes. For example, with `1.2.3` at `HEAD`, adding an optional parameter
that preserves existing behaviour gives `1.2.4`. If the parameter becomes required before release, use `1.3.0`.

### npm version exclusions

Before assigning a version in a listed series, check the row for that package. This applies even when Baptiste Pillot
explicitly requests a version listed as excluded, such as `1.0.0`. Start at the higher of the requested version and
the first release shown for that series, then increment the patch number past any further versions already published
for the package. Check npm before assigning the version. Previously published numbers stay reserved after removal
from the registry under the [npm unpublish policy](https://docs.npmjs.com/policies/unpublish/).

| Package                     | Series | Excluded patch numbers | First release |
| --------------------------- | ------ | ---------------------- | ------------- |
| `@itrocks/data-path`        | `1.0`  | `0–1`                  | `1.0.2`       |
| `@itrocks/fastify`          | `1.0`  | `0`                    | `1.0.1`       |
| `@itrocks/framework`        | `1.0`  | `0–3`                  | `1.0.4`       |
| `@itrocks/framework`        | `1.3`  | `0`                    | `1.3.1`       |
| `@itrocks/framework`        | `1.4`  | `0–1`                  | `1.4.2`       |
| `@itrocks/framework`        | `1.5`  | `0–2`                  | `1.5.3`       |
| `@itrocks/framework`        | `1.6`  | `0–1`                  | `1.6.2`       |
| `@itrocks/framework`        | `1.9`  | `0–2`                  | `1.9.3`       |
| `@itrocks/framework`        | `2.0`  | `0`                    | `2.0.1`       |
| `@itrocks/framework`        | `3.0`  | `0`                    | `3.0.1`       |
| `@itrocks/framework`        | `3.1`  | `0`                    | `3.1.1`       |
| `@itrocks/home`             | `1.0`  | `0, 2–3, 5, 7–11`      | `1.0.12`      |
| `@itrocks/list-filter`      | `1.0`  | `0–1`                  | `1.0.2`       |
| `@itrocks/request-response` | `1.0`  | `0`                    | `1.0.1`       |

Once npm confirms publication of the first release shown or a higher patch in the same series, remove that row
from the handbook. Keep the rows for the package's other series until they reach their own first release.
