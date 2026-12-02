# VPS Configuration

# To deploy
1. `git clone https://github.com/kaldis-berzins/vps-configuration.git`
2. Get a Cloudflare API token with Edit zone DNS permissions for domain
3. Fill in `.env` using `.env.example`
4. `docker compose up`
5. `docker compose scale server=3` for redundancy
6. To check logs use `docker compose logs -f` or `docker compose logs --tail`

## PostgreSQL access

PostgreSQL is reachable by the application at `db:5432` on the Compose network.
Do not add a host `ports` mapping to `db`: publishing `5432:5432` exposes the
database on the VPS's network interfaces. Container-to-container connections do
not require a published port; see [Docker's networking documentation](https://docs.docker.com/compose/how-tos/networking/).

To apply the fix to an existing deployment, put the updated `compose.yaml` in the
existing deployment directory on the VPS, keeping its `.env` and Compose project
name, then run:

```sh
docker compose config --quiet
docker compose up -d --no-deps --wait db
docker compose ps db
```

This recreates the database container with its existing `postgres_data` volume
and briefly interrupts database connections. A simple `docker compose restart`
does not apply the port change. Do not run `docker compose down -v`, which deletes
the database volume.

The `PORTS` column must not contain a host mapping such as
`0.0.0.0:5432->5432/tcp` or `[::]:5432->5432/tcp`. A bare `5432/tcp` is container
metadata, not a published host port. Check the application after the database is
healthy; if it fails to reconnect, run `docker compose restart tmcdb`.

From another machine outside the VPS network, verify that the reported endpoint
no longer accepts connections:

```sh
nc -vz -w 5 89.167.7.168 5432
```

The connection should be refused or time out. Check the VPS's public IPv6 address
as well if one is assigned. If a connection still succeeds, check for other
containers or host services publishing/listening on port 5432.

For database administration, SSH into the VPS and use the container's client:

```sh
docker compose exec db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```
