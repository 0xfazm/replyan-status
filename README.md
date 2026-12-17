# Replyan status

The status page for Replyan, live at [status.replyan.com](https://status.replyan.com).

## Live Status: <!--live status--> **Waiting for the first check**

<!--start: status pages-->
<!--end: status pages-->

## How it works

- [Upptime](https://github.com/upptime/upptime) checks each endpoint in `.upptimerc.yml` every 5 minutes from GitHub Actions, outside our own servers. Results are committed to `history/` and `api/`.
- When a check fails, Upptime opens an issue labelled `status` and assigns it, so GitHub sends a notification. It closes the issue when the endpoint recovers. These issues are the incident history on the page.
- `site/` is the page itself. It reads `history/` and the issues in the visitor's browser, so it shows new results without a rebuild. The **Deploy status page** workflow publishes it to GitHub Pages when `site/` changes.

## Writing an incident note

Edit the title of the downtime issue to say what customers saw, for example "Slow WhatsApp and Instagram delivery". The page shows the issue's title.

## Scheduling maintenance

Open an issue from the **Maintenance Event** template with the start and end times in UTC. The page shows it until it ends.

## Changing the workflows

Only `uptime.yml`, `response-time.yml` and `summary.yml` come from the Upptime template (v1.46.5). Its template-update workflows are removed so they can't overwrite this setup. To upgrade, copy those three files from a newer Upptime release.
