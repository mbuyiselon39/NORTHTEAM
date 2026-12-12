# NorthTeam upstream, branding and licence policy

NorthTeam is built from the OpenProject codebase. Its user-facing product identity is NorthTeam, while the underlying upstream project identity and legal notices must remain accurately attributed.

## What may be branded

Subject to technical and licence review, NorthTeam-specific work may update:
- Product name and descriptive copy shown to end users.
- NorthTeam logo, favicon, colors and other original brand assets.
- Browser title, application metadata and product-specific documentation.
- NorthTeam-owned deployment examples, environment labels and operational documentation.
- Email templates and notification presentation where supported by the application.

## What must not be removed or misrepresented

- OpenProject and other upstream copyright notices.
- The root GPL-3.0 licence and COPYRIGHT file.
- Existing source-file copyright headers and third-party licence notices.
- Required acknowledgements and notices for bundled assets and dependencies.
- Upstream provenance in project documentation and modified-source notices.

Do not perform a blind global replacement of the word "OpenProject". It appears in code identifiers, environment variables, database/configuration names, API contracts, migration history, dependencies, tests and legal notices. Replacing those strings can break compatibility and obscure provenance. Change user-visible branding through deliberate application-supported branding points, then run regression tests.

## Modification notice

NorthTeam modifications should be clearly identified in the relevant files and release documentation, with dates, while retaining the original notices. Distributions of modified GPL-covered code must comply with GPL-3.0, including source availability and licence obligations.

## Brand completion checklist

- [ ] Application login, navigation, page titles and help/about surfaces show NorthTeam where appropriate.
- [ ] Logo, favicon, loading states and empty states use approved NorthTeam assets.
- [ ] Email templates and notification content use NorthTeam naming where appropriate.
- [ ] Documentation and deployment examples use the NorthTeam product identity.
- [ ] Upstream legal notices, licence, third-party notices and code identifiers remain intact.
- [ ] Search results, metadata, accessibility labels and browser titles are reviewed.
- [ ] Full functional and security regression tests pass.
