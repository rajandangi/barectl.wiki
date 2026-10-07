# Barectl operator handbook

Barectl is an open-source, agentless dashboard for discovering and managing native Linux web servers over SSH. Run it on your computer or a private management host. Your managed servers remain ordinary Linux servers, independently manageable with their usual tools.

## Start here

1. Follow [Run locally](https://github.com/rajandangi/barectl#run-locally) to install Barectl, create your operator account and start the dashboard and worker.
2. Follow [Host your first PHP site](https://github.com/rajandangi/barectl/wiki/Host-your-first-PHP-site) to connect a server, prepare hosting, create a site and enable HTTPS.
3. Use the [Documentation index](https://github.com/rajandangi/barectl/wiki/Documentation-index) for detailed operation, recovery and contributor guides.
4. Read the [Roadmap](https://github.com/rajandangi/barectl/wiki/Roadmap) for available capabilities and planned work.

## What you can do today

- Register a server using an SSH alias already configured on the controller and collect read-only observations.
- Review and apply Nginx, PHP, MariaDB and PostgreSQL setup on Ubuntu 24.04 and 26.04.
- Create convention PHP sites with a dedicated Linux user, PHP-FPM pool and Nginx configuration.
- Add an optional MariaDB or PostgreSQL site database.
- Enable HTTPS with Certbot certificates, automatic renewal and an HTTP redirect.
- Review local operation history and inspect or recover partial changes.

Site creation serves a placeholder page. WordPress installation and Laravel deployment remain planned. See the [current implementation](https://github.com/rajandangi/barectl#current-status) and [published releases](https://github.com/rajandangi/barectl/releases).

## How to read the dashboard

The server is the source of truth. Overview shows recorded observations and their collection time. Refresh observations to see external changes; an old successful action does not prove the site's current health.

Server sections are **Overview**, **Sites**, **Setup**, **Activity** and **Advanced**. Each site has its own **Overview**, **Database**, **HTTPS**, **Activity** and **Advanced** sections. [Dashboard workflows](https://github.com/rajandangi/barectl/blob/main/docs/dashboard-workflows.md) explains their behavior.

## About this handbook

The Wiki provides navigation and walkthroughs. The repository's operational documents, specifications, architecture decisions and qualification records remain the maintained references. Review a guide against the version you run; qualification records identify tested revisions and limits.

Reviewed against published `main` at `f1f5f9c` on October 7, 2026. This is documentation review, not a new qualification run.
