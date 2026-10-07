# Roadmap

This page summarizes published capabilities and planned direction as of October 7, 2026. Milestone numbers describe scope, not delivery dates. See [published releases](https://github.com/rajandangi/barectl/releases), the [maintained roadmap](https://github.com/rajandangi/barectl/blob/main/ROADMAP.md) and [GitHub Issues](https://github.com/rajandangi/barectl/issues) for their owning records.

## Published milestones

| Milestone | Status | Scope |
| --- | --- | --- |
| 0.1: Connect and discover | Included in v0.2.0 | Register controller SSH aliases, verify host trust and reconstruct supported native server observations. |
| 0.2: Reviewed bootstrap | v0.2.0 published | Review and apply Nginx and PHP setup on Ubuntu 24.04 and 26.04, with native execution, coordination and outcome reconciliation. |
| 0.3: PHP sites | v0.3.0 published | Create PHP sites, prepare MariaDB/PostgreSQL engines and site bindings, and install HTTPS with Certbot renewal. |

Release publication does not qualify every environment or later revision. Consult the [v0.2 qualification record](https://github.com/rajandangi/barectl/blob/main/docs/v0.2-qualification.md), [v0.3 qualification record](https://github.com/rajandangi/barectl/blob/main/docs/v0.3-qualification.md) and each release's notes for evidence and remaining limits.

## Current follow-up work

Reviewed per-site PHP versions are tracked in [#236](https://github.com/rajandangi/barectl/issues/236). Its tickets cover source setup, explicit branch installation, native site reconstruction, database drivers and HTTPS integration, and operator-journey qualification. Treat this as work in progress until the relevant implementation, qualification and release records establish availability.

## Planned milestones

| Milestone | Planned scope |
| --- | --- |
| 0.4: WordPress | Installation and WP-CLI operations. |
| 0.5: Laravel | Git deployments, Composer, migrations, scheduler and workers. |
| 0.6: Backups and restore | Verified restore workflows before automated retention. |
| 1.0 | Documented upgrades, stable configuration contracts and recovery guarantees proven by integration tests. |

Other planned work includes saved SSH connection details, optional shared remote database support, native server history and job views, security auditing, fleet overview, CLI parity and tested team hosting with credential management. Priorities and specifications belong in Issues; these are not commitments to dates or release order.

## Requirements across milestones

The managed server remains the source of truth. Another authorized controller must reconstruct supported state without importing the previous controller's database. Servers remain independently manageable through standard Linux tools, without a Barectl agent or external control plane.

Barectl's private accounts, settings and audit records stay in its application database. Future accepted server operations and schedules must use native facilities or established packages and continue without a connected controller. See the [core philosophy](https://github.com/rajandangi/barectl#core-philosophy) and [architecture](https://github.com/rajandangi/barectl/blob/main/docs/architecture.md).

Email hosting, billing, reseller management, DNS hosting and container orchestration are outside the initial scope.
