# NCMG — All-in-One Deployment

A single, self-contained stack: database (with demo data baked in) + full app.
Deploy on any machine with Docker; the DB auto-restores and every service
auto-connects over the internal Docker network. No manual dump/restore, no
hardcoded IPs.

## Deploy

```bash
# 1. (first time only) pull images
docker compose pull

# 2. set the host the browser will use (edit .env)
#    PUBLIC_HOST=<this machine's LAN IP>   # or leave localhost for a laptop demo

# 3. up
docker compose up -d
```

Open the UI at `http://<PUBLIC_HOST>/` (port 80). API on `:7071`.

## What's inside

| Service        | Image                     | Port  | Notes                                  |
|----------------|---------------------------|-------|----------------------------------------|
| db             | `msmani/ncmg-db:demo`     | 5438  | TimescaleDB, **demo data baked in**    |
| backend        | `msmani/ncmg:v56`         | 7071  | auto-connects to `db`                  |
| frontend       | `yogesan/ncmg-local:v.0.6`| 80    | Angular UI                             |
| websocket      | `msmani/ncmgso:v1`        | 8080  |                                        |
| datainjection  | `msmani/ncmgdi:v14`       | —     | needs external MongoDB for live feed   |
| redis          | `redis`                   | —     |                                        |
| emqx           | `emqx/emqx`               | 1883  | MQTT broker (+ dashboard 18083)        |

DB login: `yantra` / `Y@ntra24x7`, database `devncmg`.

## Notes

- **Demo data**: 1000 components + ~4900 transactions, plus a curated mix on
  2026-06-01 and ~240 transactions across May 2026. Restored automatically the
  first time the `db` volume is empty.
- **Reset the DB** to the baked demo state: `docker compose down -v` then up.
- **External MongoDB (MTLINKi)**: `datainjection`/`websocket` reference it for
  live ingestion. It is NOT bundled. Set `MONGO_HOST` in `.env` if you have one;
  otherwise those services run but won't ingest (the rest of the app is fine).

## Rebuilding the DB image (after changing the data)

```bash
# from a running source DB, refresh the dump then rebuild + push
pg_dump ... | gzip > db-init/ncmg_demo.sql.gz
docker build -f Dockerfile.db -t msmani/ncmg-db:demo .
docker push msmani/ncmg-db:demo
```
