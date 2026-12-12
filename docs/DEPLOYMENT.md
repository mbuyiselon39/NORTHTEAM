# NorthTeam deployment guide

## Deployment model

NorthTeam is a full-stack Ruby on Rails and Angular application based on OpenProject. It is not deployable as a static Cloudflare Pages project.

A production deployment needs a persistent host or container platform and durable storage for PostgreSQL data and uploaded attachments. Depending on enabled features, it also needs a background worker, cache, collaborative-editing service, outbound email and a TLS reverse proxy.

## Use the supported deployment project

The development Compose file in this repository is not the production deployment stack. Its configuration explicitly points contributors to the separate official deployment repository.

1. Review the official [OpenProject Docker Compose installation guide](https://www.openproject.org/docs/installation-and-operations/installation/docker/).
2. Review the official deployment configuration at [opf/openproject-docker-compose](https://github.com/opf/openproject-docker-compose).
3. Select a supported stable release and use the matching deployment configuration and image tag. Do not assume the repository's `dev` branch is a production release.
4. Follow the deployment repository's current environment-variable and secret-generation instructions. Keep the environment file outside version control.
5. Configure a persistent PostgreSQL volume and persistent attachment/data volume.
6. Configure HTTPS and a public hostname at the reverse proxy. Cloudflare DNS/proxy can point to this origin if desired.
7. Configure SMTP and validate account invitations, notifications and password recovery before inviting a team.
8. Establish database and attachment backups, test restoration, and document the upgrade/rollback procedure.

Do not copy development defaults into production. In particular, do not use sample passwords, development secrets, disabled security checks or development-only service settings.

## Minimum production acceptance checks

- [ ] HTTPS works and HTTP redirects to HTTPS.
- [ ] NorthTeam application starts and health checks pass.
- [ ] PostgreSQL data and uploaded files survive container restarts.
- [ ] A project can be created and administered.
- [ ] Members, roles and project permissions behave as expected.
- [ ] Work packages can be created, assigned, updated and commented on.
- [ ] Boards, Gantt/timeline and calendars load and reflect saved work.
- [ ] Notifications and email delivery work.
- [ ] Background jobs run and failures are observable.
- [ ] Backup and restore have been tested.
- [ ] Logs, resource usage, uptime and security updates are monitored.

## Hosting limitation

Cloudflare Pages is suitable for static frontends, but it cannot run this Rails application or provide its required persistent PostgreSQL and attachment storage by itself. A separate origin host is required. No production deployment is claimed until that origin, domain, secrets and persistent storage have been provisioned and the acceptance checks above have passed.
