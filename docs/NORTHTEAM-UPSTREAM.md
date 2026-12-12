# NorthTeam branding and upstream attribution

NorthTeam is an independent modified distribution built from the OpenProject codebase. NorthTeam's product identity and new features are layered onto the upstream application without removing or disguising the original source provenance.

## Source identifiers and compatibility

Preserve upstream technical identifiers exactly, including Ruby namespaces, Rails engines, gem/package names, module names, database and migration history, API paths and schemas, environment variables, OAuth/SCIM/MCP identifiers, integration names, build metadata and upstream repository references. These are compatibility and provenance markers, not user-facing brand copy. Do not run a blind global replacement of "OpenProject".

NorthTeam branding belongs in user-facing product surfaces: the wordmark, favicon, browser/page titles, email presentation, default theme, dashboard labels and selected user-facing English copy. A product label may say NorthTeam while its underlying Ruby namespace or API identifier remains unchanged.

## Copyright and licence

The root `COPYRIGHT` file retains the original OpenProject GmbH, ChiliProject Team and Redmine/Jean-Philippe Lang notices. It also contains a separate NorthTeam modification notice for NorthTeam-specific changes. This notice does not transfer, replace or diminish any upstream or third-party copyright.

The root `LICENSE` remains the unmodified GNU General Public License version 3 text. Preserve all source-file copyright headers, third-party licence notices, icon/font attributions and required acknowledgements. Clearly identify NorthTeam modifications in distributed versions and comply with GPLv3 requirements, including providing corresponding source when required.

## Dashboard and calendar

The personal `/my/page` route remains the existing grid-backed dashboard implementation; its user-facing label is NorthTeam Dashboard. The overview shortcuts link to existing Projects, Work packages and Calendars modules. Users retain the upstream grid widgets, including the Calendar widget, and their existing customization and persistence behavior.

The global and project calendar routes remain the existing Calendar module routes. The dashboard does not duplicate calendar data or introduce mock metrics.

## Independence

NorthTeam is an independent product identity and is not represented as endorsed by the OpenProject Foundation or OpenProject GmbH.
