# AWS deployment

The API and analysis service also run on AWS, as an alternative to the Render setup in `render.yaml`.

```
Internet --HTTPS--> EC2 (t4g.small, Docker Compose)
                      caddy     :80/:443  Let's Encrypt certificate, reverse proxy
                      api       :4000     Express API (not published)
                      analysis  :8000     FastAPI service (not published; reachable only from api)
                         |
                         v
                    RDS PostgreSQL 17 + pgvector (private; accepts connections only from the EC2 security group)
```

- The analysis service connects as `analysis_ro`, a role with `SELECT` only. The API uses the owner role and runs
  Prisma migrations when it starts.
- The EC2 security group allows SSH from one IP address only, and ports 80 and 443 from anywhere.
- The site address is `<ip-with-dashes>.sslip.io`, so Caddy can get a certificate without a registered domain.

## Files on the server (not in git)

In `deploy/aws/`:

| File | Contents |
|---|---|
| `.env` | `SITE_ADDRESS=3-24-163-202.sslip.io` |
| `api.env` | `DATABASE_URL` (RDS, `?sslmode=require`), `ANALYSIS_TOKEN`, `SUPABASE_URL`, `AUTH_JWT_SECRET`, `CORS_ORIGINS` |
| `analysis.env` | `INTERNAL_TOKEN` (same value as `ANALYSIS_TOKEN`), `DATABASE_URL` (as `analysis_ro`), `GEMINI_API_KEY`, model settings |

## Deploy or update

```sh
cd /opt/sourcemark/repo && git pull
cd deploy/aws && docker compose up -d --build
```

## Read-only role (run once, as the RDS master user)

```sql
CREATE ROLE analysis_ro LOGIN PASSWORD '...';
GRANT CONNECT ON DATABASE sourcemark TO analysis_ro;
GRANT USAGE ON SCHEMA public TO analysis_ro;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analysis_ro;
ALTER DEFAULT PRIVILEGES FOR ROLE sourcemark IN SCHEMA public GRANT SELECT ON TABLES TO analysis_ro;
```

## Copying data from Supabase

1. Run migrations against RDS first, so the schema comes from Prisma rather than from the Supabase dump.
2. Dump the data: `pg_dump "$SUPABASE_URL" --data-only --schema=public --exclude-table=public._prisma_migrations --no-owner --no-privileges -f data.sql`
3. Load it in one transaction, with foreign key triggers paused for the session:
   `(echo 'SET session_replication_role = replica;'; cat data.sql) | psql "$RDS_URL" --single-transaction -v ON_ERROR_STOP=1 -f -`
