# Framework usage

Read the [framework README](../../../framework/README.md) for application setup and configuration,
then the owning package's README for the feature being used.

Read only the conventions needed by the task:

- Application source: [coding conventions](coding-conventions.md).
- New business views, object forms and structured modal content: [structured business views](structured-views.md).
- HTML syntax, fragments and front-end assets:
  [templates and targets](../framework-changes/architecture/html-templates-and-targets.md).
- Markdown: [documentation conventions](../framework-changes/documentation/markdown.md).
- Framework extension or integration: select the relevant [architecture
guide](../framework-changes/architecture/README.md).

Keep application overrides in application configuration. Import public package entries or exported subpaths;
do not depend on another package's private implementation.

## Implementing application features

Use the [framework reuse guide](../framework-changes/architecture/framework-reuse.md) to choose dependencies and
install them as part of implementing the feature. Wire the feature into the application yourself. Declare its routes,
access rules and requested menu entries in `config.yaml`. Keep machine-specific settings and credentials in
`local.yaml`, ignored by Git.

When adopting a standard package, follow its integration guide and remove starter placeholders that override
the requested behaviour the package provides.

## Menu and action icons

Give new menu blocks and actions a compact SVG icon with a `0 0 24 24` view box. Reuse a matching icon when available
and keep the visible text label.

- For a menu block titled `Address book`, set its heading's background image on
  `body > .app.menu > ul > li.address-book > h3`. The menu derives the class from the block title. Load the compiled
  stylesheet through `container.styleSheets` in `config.yaml`.
- For an action, give `ActionFlow` or `setAction` the compiled stylesheet URL in `css`. Associate the SVG with the
  action name using the [action icon selectors](../framework-changes/architecture/scss-and-assets.md).

## First database setup

Use the application's existing data source if configured. When a feature first needs database storage and there is
no configured data source:

1. Ask whether you may set up a MySQL database and install MySQL if needed.
2. Propose a database name based on the application and ask the user to accept it or supply another. Use the chosen
   database name as the proposed MySQL account name and ask the user to accept it or supply another.
3. Create the database and a dedicated account. Give the account all privileges on the application database
   (`GRANT ALL ON <database>.*`). Configure the data source and its credentials in the application's `local.yaml`.

If you lack access to install or configure MySQL, give the user the steps for the part that requires their access.
Finish setting up the application once the database and account are available.
