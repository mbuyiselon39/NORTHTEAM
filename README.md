# NorthTeam

**Plan together. Deliver with confidence.**

NorthTeam is a project, portfolio, work and team collaboration platform built from the OpenProject community codebase. It brings project administration, work packages, agile boards, Gantt planning, calendars, roadmaps, time tracking, reporting and team collaboration into one self-hosted workspace.

> **Upstream and licence notice:** NorthTeam is currently based on OpenProject. The upstream source, copyright notices, contributor attributions and GNU General Public License version 3 (GPL-3.0) terms remain applicable. NorthTeam branding does not imply that the OpenProject Foundation or OpenProject GmbH endorses NorthTeam.

## NorthTeam capabilities

The upstream platform provides the operational foundation for:

- **Projects and portfolios** - project workspaces, hierarchy, project administration and configurable workflows.
- **Work packages** - tasks, milestones, bugs, statuses, priorities, relations, custom fields and assignees.
- **Agile delivery** - boards and iterative planning for supported agile workflows.
- **Planning and scheduling** - Gantt charts, calendars, timelines, versions and roadmaps.
- **Team collaboration** - comments, notifications, meetings, wikis, forums, news and document collaboration.
- **Governance and access** - roles, permissions, memberships and project-level access controls.
- **Time and cost management** - time tracking, cost reporting and budgeting capabilities available in the selected edition.
- **Insights and reporting** - project overviews, work-package queries and reporting.

These capabilities are supplied by the upstream application. NorthTeam-specific branding and customizations are being applied in a controlled way; this repository should not be treated as a completed rebrand until the application UI, assets, emails, metadata and deployment have all been verified.

## Repository and development

- Repository: https://github.com/mbuyiselon39/NORTHTEAM
- Current default branch: `dev`
- Upstream project: https://github.com/opf/openproject
- Deployment guidance: [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)
- Upstream, licensing and branding policy: [docs/NORTHTEAM-UPSTREAM.md](docs/NORTHTEAM-UPSTREAM.md)

This is a full Ruby on Rails and Angular application, not a static Vite/React site. Use the supported OpenProject development environment and version-matched dependencies. The development `docker-compose.yml` in this repository is for contributor workflows; it deliberately indicates that the production deployment Compose project has moved.

## Production deployment

NorthTeam requires a persistent application environment. At minimum, plan for the Rails web application, background worker, PostgreSQL database, persistent attachment storage, cache, collaboration service where enabled, HTTPS reverse proxy, backups and monitoring.

**Cloudflare Pages alone cannot host this application.** Cloudflare may be used for DNS and proxying to a separately hosted origin, but it does not replace the required Rails runtime, database or persistent storage. See [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) before provisioning infrastructure.

## Security and operations

- Do not commit production secrets, database credentials, encryption keys or SMTP credentials.
- Use unique strong secrets and restrict database/network access.
- Configure HTTPS, secure cookies, mail delivery, backups, retention and restore testing.
- Keep the application and deployment configuration on a supported, compatible release.
- Review the upstream security advisories and apply security updates promptly.

## Licence and attribution

The upstream OpenProject code is licensed under **GNU GPL version 3**. Preserve the root `LICENSE`, `COPYRIGHT`, source-file copyright headers, third-party notices and applicable attribution. If you distribute a modified version, comply with the GPL requirements, including making the corresponding source available and marking NorthTeam modifications appropriately.

NorthTeam-specific changes must not remove or overwrite upstream legal notices. Refer to [COPYRIGHT](COPYRIGHT) and [LICENSE](LICENSE).
