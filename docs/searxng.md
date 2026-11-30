# SearXNG

Privacy-respecting meta-search, with a custom plugin that drops AI-generated result noise.

- **URL:** http://omnidesk.tailb02e69.ts.net:8888
- **Bind:** `100.112.203.60:8888`
- **Compose:** `~/.services/searxng/docker-compose.yml`
- **Image:** `searxng/searxng` (`restart: unless-stopped`)
- **Config:** `~/.searxng/` (`settings.yml`, `ai-blocklist.yml`), mounted at `/etc/searxng`
- **Plugin:** `~/.services/searxng/plugins/ai_filter.py`
- **Other data:** anonymous Docker volume for `/var/cache/searxng`

The plugin, example config, and blocklist are documented in [`../searxng/README.md`](../searxng/README.md). `settings.yml` is gitignored (it contains a `secret_key`).

## Start / stop / update / logs

```bash
cd ~/.services/searxng
docker compose ps
docker compose logs -f --tail=100
docker compose restart
docker compose pull && docker compose up -d
```

After editing `~/.searxng/ai-blocklist.yml` or the plugin: `docker restart searxng`.

After a major image update, re-check the `plugins:` list in `settings.yml` against upstream `searx/settings.yml`. A `plugins:` block **replaces** the default list rather than merging.

The container runs as uid 977. If it cannot read config: `sudo chown -R 977:977 ~/.searxng`.

## Backup

```bash
sudo tar -czf "$HOME/searxng-config-$(date +%F).tar.gz" -C /home/suobset .searxng
# Also keep a copy of ~/.services/searxng/plugins/ai_filter.py (it is in git).
```

## Troubleshooting

**Blank page or 500 after an update.** `docker compose logs --tail=200 searxng`. Usually a settings typo or a plugin API change. Restore `settings.yml` from a known-good copy (there is an example at `searxng/config/settings.example.yml` in the repo — it has `CHANGE_ME` for `secret_key`; do not overwrite the live secret blindly).

**No results, or the AI filter is too aggressive.** Searching for AI-related terms disables the filter for that query. You can also turn it off under Preferences → General → "AI content filter". Unlabelled AI images on general sites are not caught; see the plugin README.

**`SEARXNG_BASE_URL` is `http://localhost:8888/`.** That is what the live compose uses. If asset URLs or the search form break when you visit via MagicDNS, change it to `http://omnidesk.tailb02e69.ts.net:8888/` in the live compose and `docker compose up -d`. Leave the published port bound to the tailnet IP.
