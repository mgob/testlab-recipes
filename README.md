# Test Lab recipes

How each app on [testlab.sourcemirrors.org](https://testlab.sourcemirrors.org) was installed and measured.

**Think a number is wrong?** [Open an issue](https://github.com/mgob/testlab-recipes/issues) with the app's name and what you expected. Disputed numbers are run again, never edited.

This is a published copy: changes are made in the lab's own repository and copied here.

## What is in a recipe

| File | Holds |
| --- | --- |
| `recipe.yaml` | Where the install file came from, every change made to it and why, how the lab tells the app is ready, and notes on what the numbers leave out |
| `compose.yaml` | The project's own Compose file with those changes, and images pinned by digest |
| `LICENSE.upstream` | The license the project publishes that file under |
| `images.txt` | Only where the Compose file cannot be republished: the images that were run, pinned by digest |

The rule is to change as little as possible, and never to tune an app for a lower number.

Passwords and keys in these files are placeholders or the projects' own examples. Do not use them for anything real.

## Running one

The values under `env` in `recipe.yaml` belong in a `.env` file next to `compose.yaml`. Then:

```bash
docker compose up -d
```

These files are for measuring an app on a throwaway machine, not for running it in earnest. For that, follow the project's own instructions at the `source` address.

Where the Compose file is not included, take it from the `source` address and apply the `changes` in `recipe.yaml`.

## Licenses

Two kinds of license apply here:

- **What this lab wrote is under the [MIT License](LICENSE):** this README, the recipe for the empty baseline, each `images.txt`, and each `recipe.yaml` apart from the values under `env`, which mostly come from the projects.
- **Each other `compose.yaml` stays under its project's own license,** listed below, with the text in `LICENSE.upstream` next to it. The MIT License does not cover those files.

Names and trademarks belong to their owners, and no project here endorses this lab.

| Recipe | Compose file's license |
| --- | --- |
| [Worker baseline (empty stack)](recipes/_baseline) | MIT, this lab's own |
| [Actual](recipes/actual) | MIT |
| [AdGuard Home](recipes/adguard-home) | not included: its documentation repository states no license |
| [AnythingLLM](recipes/anythingllm) | MIT |
| [Apache Airflow](recipes/apache-airflow) | Apache-2.0 |
| [Apache Superset](recipes/apache-superset) | Apache-2.0 |
| [Appsmith](recipes/appsmith) | Apache-2.0 |
| [Appwrite](recipes/appwrite) | BSD-3-Clause |
| [ArchiveBox](recipes/archivebox) | MIT |
| [Budibase](recipes/budibase) | GPL-3.0 |
| [Caddy](recipes/caddy) | MIT |
| [changedetection.io](recipes/changedetection.io) | Apache-2.0 |
| [Chatwoot](recipes/chatwoot) | MIT |
| [Cloudreve](recipes/cloudreve) | not included: its Docker Compose repository states no license |
| [code-server](recipes/code-server) | MIT |
| [Directus](recipes/directus) | not included: its documentation repository states no license |
| [drawDB](recipes/drawdb) | AGPL-3.0 |
| [Ente](recipes/ente) | AGPL-3.0 |
| [ERPNext](recipes/erpnext) | MIT |
| [Frigate](recipes/frigate) | MIT |
| [Gitea](recipes/gitea) | Apache-2.0 |
| [Glance](recipes/glance) | not included: its template repository states no license |
| [Halo](recipes/halo) | not included: its documentation repository states no license |
| [Hasura](recipes/hasura) | Apache-2.0 |
| [Home Assistant](recipes/home-assistant) | not included: its documentation is CC BY-NC-SA 4.0, which rules out commercial use |
| [Homepage by gethomepage](recipes/homepage-by-gethomepage) | GPL-3.0 |
| [Hoppscotch Community Edition](recipes/hoppscotch-community-edition) | MIT |
| [Immich](recipes/immich) | AGPL-3.0 |
| [Infisical Community Edition](recipes/infisical-community-edition) | MIT |
| [Jellyfin](recipes/jellyfin) | not included: its documentation is CC BY-ND 4.0, which rules out sharing an edited copy |
| [Jitsi Meet](recipes/jitsi-meet) | Apache-2.0 |
| [Karakeep](recipes/karakeep) | AGPL-3.0 |
| [Kestra](recipes/kestra) | Apache-2.0 |
| [Kong Gateway](recipes/kong) | Apache-2.0 |
| [LobeHub](recipes/lobehub) | not included: its license needs a commercial agreement for distributing derivatives |
| [LocalAI](recipes/localai) | MIT |
| [Mattermost](recipes/mattermost) | Apache-2.0 |
| [MeiliSearch](recipes/meilisearch) | MIT |
| [Memos](recipes/memos) | not included: its website repository states no license |
| [Metabase](recipes/metabase) | AGPL-3.0 |
| [MindsDB](recipes/mindsdb) | Elastic-2.0 |
| [NGINX](recipes/nginx) | MIT |
| [Nginx Proxy Manager](recipes/nginx-proxy-manager) | MIT |
| [NocoDB](recipes/nocodb) | not included: its license allows distribution for non-commercial purposes only |
| [Novu](recipes/novu) | MIT |
| [ntfy](recipes/ntfy) | Apache-2.0 |
| [Odoo](recipes/odoo) | MIT |
| [Ollama](recipes/ollama) | MIT |
| [Open WebUI](recipes/open-webui) | not included: its documentation repository states no license |
| [Paperless-ngx](recipes/paperless-ngx) | GPL-3.0 |
| [Penpot](recipes/penpot) | MPL-2.0 |
| [PhotoPrism](recipes/photoprism) | AGPL-3.0 |
| [Pi-hole](recipes/pi-hole) | EUPL |
| [Plane](recipes/plane) | AGPL-3.0 |
| [Puter](recipes/puter) | AGPL-3.0 |
| [Reactive Resume](recipes/reactive-resume) | MIT |
| [Redash](recipes/redash) | BSD-2-Clause |
| [Rocket.Chat](recipes/rocket.chat) | MIT |
| [RSSHub](recipes/rsshub) | AGPL-3.0 |
| [SiYuan](recipes/siyuan) | AGPL-3.0 |
| [SRS](recipes/srs) | MIT |
| [Stirling-PDF](recipes/stirling-pdf) | not included: its documentation repository states no license |
| [Syncthing](recipes/syncthing) | MPL-2.0 |
| [ToolJet](recipes/tooljet) | not included: the file is published without a license |
| [Traefik](recipes/traefik) | MIT |
| [TriliumNext Notes](recipes/triliumnext-notes) | AGPL-3.0 |
| [Twenty](recipes/twenty) | AGPL-3.0 |
| [Typesense](recipes/typesense) | not included: its documentation repository states no license |
| [Umami](recipes/umami) | MIT |
| [Vaultwarden](recipes/vaultwarden) | AGPL-3.0 |
| [Wiki.js](recipes/wiki.js) | AGPL-3.0 |
