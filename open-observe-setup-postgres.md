# PostgreSQL to OpenObserve Observability Runbook

This runbook sets up PostgreSQL metrics, logs, and PostgreSQL-generated traces in OpenObserve using OpenTelemetry Collector and `pg_tracing`.

It assumes a RHEL/AlmaLinux-style host with PostgreSQL 16 installed under `/usr/pgsql-16`. Adjust paths/package names for other distros.

## Final Signal Routing

| Signal | Source | Collector receiver | OpenObserve stream |
| --- | --- | --- | --- |
| PostgreSQL metrics | OTel `postgresql` receiver | `postgresql` | `postgres-db` |
| PostgreSQL logs | Postgres log files | `file_log/postgresql` | `postgres-db` and `default` |
| PostgreSQL traces | `pg_tracing` OTLP HTTP export | `otlp` | `default` |
| App traces/logs | app OTLP SDKs | `otlp` | `default` |

Use placeholders for secrets:

```bash
OPENOBSERVE_ORG="default"
OPENOBSERVE_ENDPOINT="https://observe.blox-api.com/api/default/"
OPENOBSERVE_TOKEN="<basic-token-without-the-word-Basic>"
POSTGRES_LOG_STREAM="postgres-db"
TRACE_STREAM="default"
```

## 1. Install OTel Collector Contrib

The contrib distribution is required because it contains the PostgreSQL and file log receivers.

```bash
VERSION="0.151.0"
cd /tmp
curl -fsSLO "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v${VERSION}/otelcol-contrib_${VERSION}_linux_amd64.rpm"
curl -fsSLO "https://github.com/open-telemetry/opentelemetry-collector-releases/releases/download/v${VERSION}/opentelemetry-collector-releases_otelcol-contrib_checksums.txt"
grep "otelcol-contrib_${VERSION}_linux_amd64.rpm$" opentelemetry-collector-releases_otelcol-contrib_checksums.txt | sha256sum -c -
sudo dnf -y install "./otelcol-contrib_${VERSION}_linux_amd64.rpm"
```

## 2. Create PostgreSQL Monitoring Role

Generate a password and create a least-privilege role for metrics collection.

```bash
POSTGRESQL_PASSWORD="$(openssl rand -hex 32)"

sudo -u postgres psql -v ON_ERROR_STOP=1 <<SQL
SET password_encryption='scram-sha-256';
DO \$\$
BEGIN
  IF NOT EXISTS (SELECT FROM pg_roles WHERE rolname = 'otel_monitor') THEN
    CREATE ROLE otel_monitor WITH LOGIN PASSWORD '${POSTGRESQL_PASSWORD}';
  ELSE
    ALTER ROLE otel_monitor WITH LOGIN PASSWORD '${POSTGRESQL_PASSWORD}';
  END IF;
END
\$\$;
GRANT pg_monitor TO otel_monitor;
GRANT SELECT ON pg_stat_database TO otel_monitor;
SQL
```

Add local-only auth rules near the top of `pg_hba.conf`:

```text
# OpenTelemetry PostgreSQL metrics collector (local only)
local   all   otel_monitor   scram-sha-256
host    all   otel_monitor   127.0.0.1/32   scram-sha-256
host    all   otel_monitor   ::1/128        scram-sha-256
```

Reload PostgreSQL and test:

```bash
sudo -u postgres psql -Atqc "SELECT pg_reload_conf();"
PGPASSWORD="$POSTGRESQL_PASSWORD" psql -h 127.0.0.1 -U otel_monitor -d postgres -Atqc "SELECT count(*) FROM pg_stat_database;"
```

## 3. Configure Collector Secrets

Store secrets in an environment file, not in the YAML.

```bash
sudo mkdir -p /etc/otelcol-contrib
sudo tee /etc/otelcol-contrib/otelcol-contrib.env >/dev/null <<ENV
POSTGRESQL_PASSWORD=${POSTGRESQL_PASSWORD}
OPENOBSERVE_TOKEN=${OPENOBSERVE_TOKEN}
ENV
sudo chown root:root /etc/otelcol-contrib/otelcol-contrib.env
sudo chmod 0600 /etc/otelcol-contrib/otelcol-contrib.env
```

## 4. Enable PostgreSQL Logs

These settings are reload-only and do not require a PostgreSQL restart.

```bash
sudo -u postgres psql -v ON_ERROR_STOP=1 <<'SQL'
ALTER SYSTEM SET log_connections = 'on';
ALTER SYSTEM SET log_disconnections = 'on';
ALTER SYSTEM SET log_lock_waits = 'on';
ALTER SYSTEM SET log_statement = 'ddl';
ALTER SYSTEM SET log_min_duration_statement = '500ms';
ALTER SYSTEM SET log_autovacuum_min_duration = '1000ms';
ALTER SYSTEM SET log_temp_files = '0';
ALTER SYSTEM SET log_checkpoints = 'on';
ALTER SYSTEM SET log_file_mode = '0640';
SELECT pg_reload_conf();
SQL
```

Grant the collector read access to Postgres log files. This keeps the data directory mostly locked down while allowing the `otelcol-contrib` user to tail logs.

```bash
sudo usermod -a -G postgres otelcol-contrib
sudo chmod g+x /var/lib/pgsql /var/lib/pgsql/16 /var/lib/pgsql/data
sudo chmod g+rx /var/lib/pgsql/data/log
sudo find /var/lib/pgsql/data/log -maxdepth 1 -type f -name 'postgresql-*.log' -exec chmod g+r {} +
```

## 5. Collector Config

Create `/etc/otelcol-contrib/config.yaml`:

```yaml
receivers:
  postgresql:
    endpoint: 127.0.0.1:5432
    transport: tcp
    username: otel_monitor
    password: ${env:POSTGRESQL_PASSWORD}
    collection_interval: 30s
    tls:
      insecure: true
    connection_pool:
      max_idle_time: 10m
      max_lifetime: 0
      max_idle: 2
      max_open: 5

  otlp:
    protocols:
      grpc:
        endpoint: 127.0.0.1:4317
      http:
        endpoint: 127.0.0.1:4318

  file_log/postgresql:
    include:
      - /var/lib/pgsql/16/data/log/postgresql-*.log
    start_at: end
    include_file_path: true
    include_file_name: true

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 256
    spike_limit_mib: 64
  resource/postgresql:
    attributes:
      - key: service.name
        value: postgresql-16
        action: upsert
      - key: db.system.name
        value: postgresql
        action: upsert
  batch:
    timeout: 10s
    send_batch_size: 1024

exporters:
  otlp_http/openobserve_postgres:
    endpoint: https://observe.blox-api.com/api/default/
    headers:
      Authorization: "Basic ${env:OPENOBSERVE_TOKEN}"
      stream-name: postgres-db
    compression: gzip
    timeout: 30s
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

  otlp_http/openobserve_traces:
    endpoint: https://observe.blox-api.com/api/default/
    headers:
      Authorization: "Basic ${env:OPENOBSERVE_TOKEN}"
      stream-name: default
    compression: gzip
    timeout: 30s
    retry_on_failure:
      enabled: true
      initial_interval: 5s
      max_interval: 30s
      max_elapsed_time: 300s

extensions:
  health_check:
    endpoint: 127.0.0.1:13133

service:
  extensions: [health_check]
  pipelines:
    metrics/postgresql:
      receivers: [postgresql]
      processors: [memory_limiter, resource/postgresql, batch]
      exporters: [otlp_http/openobserve_postgres]
    traces/otlp:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/openobserve_traces]
    logs/otlp:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp_http/openobserve_traces]
    logs/postgresql:
      receivers: [file_log/postgresql]
      processors: [memory_limiter, resource/postgresql, batch]
      exporters: [otlp_http/openobserve_postgres, otlp_http/openobserve_traces]
```

Notes:

- `otlp_http` is the current component name. `otlphttp` works as an alias in some collector versions but is deprecated.
- The exporter endpoint should be the org base endpoint with a trailing slash: `https://observe.blox-api.com/api/default/`.
- Do not set the shared endpoint to `/traces`; the collector appends `/v1/traces`, `/v1/logs`, and `/v1/metrics` automatically.
- We found `observe.blox-api.com:5081` for OTLP gRPC unreachable from the host, so this setup uses OTLP HTTP.

## 6. Systemd Override

Create `/etc/systemd/system/otelcol-contrib.service.d/10-openobserve-env.conf`:

```ini
[Service]
EnvironmentFile=/etc/otelcol-contrib/otelcol-contrib.env
ExecStart=
ExecStart=/usr/bin/otelcol-contrib --config=/etc/otelcol-contrib/config.yaml --feature-gates=+receiver.postgresql.separateSchemaAttr
```

Start the collector:

```bash
sudo systemctl daemon-reload
sudo systemctl enable otelcol-contrib
sudo systemctl restart otelcol-contrib
sudo systemctl status otelcol-contrib --no-pager
```

Expected listeners:

```text
127.0.0.1:4317  OTLP gRPC receiver
127.0.0.1:4318  OTLP HTTP receiver
127.0.0.1:13133 health check
```

The receiver is intentionally localhost-only. If remote app servers need to send to this collector, expose it with firewall allow-listing and receiver auth, or have apps send directly to OpenObserve.

## 7. Install `pg_tracing`

`pg_tracing` generates PostgreSQL server-side spans. It supports PostgreSQL 14, 15, and 16, and requires `shared_preload_libraries`, so a PostgreSQL restart is required.

Install build dependencies:

```bash
sudo dnf -y install git gcc make libcurl-devel redhat-rpm-config percona-postgresql16-devel
```

Build and install:

```bash
sudo mkdir -p /usr/local/src
cd /usr/local/src
sudo rm -rf pg_tracing-v0.1.3
sudo git clone --depth 1 --branch v0.1.3 https://github.com/DataDog/pg_tracing.git pg_tracing-v0.1.3
cd pg_tracing-v0.1.3
sudo env PATH=/usr/pgsql-16/bin:$PATH make clean
sudo env PATH=/usr/pgsql-16/bin:$PATH make
sudo env PATH=/usr/pgsql-16/bin:$PATH make install
```

Confirm PostgreSQL sees it:

```bash
sudo -u postgres psql -d postgres -Atqc "SELECT name, default_version FROM pg_available_extensions WHERE name='pg_tracing';"
```

## 8. Enable `pg_tracing`

Set `shared_preload_libraries`. Preserve whatever is already present.

Example final line that worked on this host:

```text
shared_preload_libraries = 'pg_stat_statements,pg_stat_monitor,pg_wait_sampling,pg_tracing'
```

You can set it manually in `postgresql.auto.conf` or via a carefully quoted `ALTER SYSTEM`. Back up the file first:

```bash
sudo cp -a /var/lib/pgsql/16/data/postgresql.auto.conf "/var/lib/pgsql/16/data/postgresql.auto.conf.bak.$(date +%Y%m%d%H%M%S)"
sudo sed -i "s/^shared_preload_libraries.*/shared_preload_libraries = 'pg_stat_statements,pg_stat_monitor,pg_wait_sampling,pg_tracing'/" /var/lib/pgsql/16/data/postgresql.auto.conf
sudo chown postgres:postgres /var/lib/pgsql/16/data/postgresql.auto.conf
sudo systemctl restart postgresql-16
```

After restart, confirm settings are visible:

```bash
sudo -u postgres psql -Atqc "SHOW shared_preload_libraries;"
sudo -u postgres psql -Atqc "SELECT count(*) FROM pg_settings WHERE name LIKE 'pg_tracing.%';"
```

Now configure `pg_tracing` export settings. Some of these require another restart because the OTLP worker starts at server startup.

```bash
sudo -u postgres psql -d postgres -v ON_ERROR_STOP=1 <<'SQL'
ALTER SYSTEM SET compute_query_id = 'on';
ALTER SYSTEM SET pg_tracing.max_span = '10000';
ALTER SYSTEM SET pg_tracing.track = 'all';
ALTER SYSTEM SET pg_tracing.sample_rate = '0.05';
ALTER SYSTEM SET pg_tracing.max_parameter_size = '1024';
ALTER SYSTEM SET pg_tracing.otel_endpoint = 'http://127.0.0.1:4318/v1/traces';
ALTER SYSTEM SET pg_tracing.otel_naptime = '2000';
ALTER SYSTEM SET pg_tracing.otel_service_name = 'postgresql-16';
ALTER SYSTEM SET pg_tracing.otel_connect_timeout_ms = '1000';
SQL

sudo systemctl restart postgresql-16
```

Create extension objects in every database where you want the helper views/functions:

```bash
sudo -u postgres psql -Atqc "SELECT datname FROM pg_database WHERE datallowconn AND NOT datistemplate ORDER BY datname;" |
while read -r db; do
  sudo -u postgres psql -d "$db" -v ON_ERROR_STOP=1 -c "CREATE EXTENSION IF NOT EXISTS pg_tracing;"
done
```

## 9. Smoke Tests

### Collector Health

```bash
sudo systemctl is-active otelcol-contrib
sudo journalctl -u otelcol-contrib --since "5 minutes ago" --no-pager
```

### PostgreSQL Metrics

```bash
PGPASSWORD="$POSTGRESQL_PASSWORD" psql -h 127.0.0.1 -U otel_monitor -d postgres -Atqc "SELECT count(*) FROM pg_stat_database;"
```

### PostgreSQL Logs

Generate a slow query log:

```bash
sudo -u postgres psql -Atqc "SELECT pg_sleep(0.65);"
sleep 10
sudo grep -h "duration: .*SELECT pg_sleep" /var/lib/pgsql/data/log/postgresql-*.log | tail
```

Check OpenObserve:

- Org: `default`
- Stream: `postgres-db` or `default`
- Search for `SELECT pg_sleep`
- Filter by `service.name = postgresql-16`

### Synthetic Collector Trace

This proves collector trace ingestion/export works.

```bash
TRACE_ID="$(openssl rand -hex 16)"
SPAN_ID="$(openssl rand -hex 8)"
START_NS="$(date -u +%s%N)"
END_NS="$((START_NS + 150000000))"
MARKER="otel_trace_smoke_$(date -u +%Y%m%d%H%M%S)"

cat >/tmp/otel_trace_smoke.json <<JSON
{
  "resourceSpans": [{
    "resource": {
      "attributes": [
        {"key": "service.name", "value": {"stringValue": "collector-smoke"}}
      ]
    },
    "scopeSpans": [{
      "scope": {"name": "manual-smoke"},
      "spans": [{
        "traceId": "${TRACE_ID}",
        "spanId": "${SPAN_ID}",
        "name": "${MARKER}",
        "kind": 1,
        "startTimeUnixNano": "${START_NS}",
        "endTimeUnixNano": "${END_NS}"
      }]
    }]
  }]
}
JSON

curl -sS -H "Content-Type: application/json" --data-binary @/tmp/otel_trace_smoke.json http://127.0.0.1:4318/v1/traces
echo "$MARKER"
```

### PostgreSQL-Generated Trace

This proves `pg_tracing` is producing spans and exporting to the collector.

```bash
sudo -u postgres psql -d postgres -Atqc "SELECT pg_tracing_reset();"

TRACE_ID="$(openssl rand -hex 16)"
PARENT_ID="$(openssl rand -hex 8)"
MARKER="pg_tracing_query_$(date -u +%Y%m%d%H%M%S)"

sudo -u postgres psql -d postgres -Atqc "/*traceparent='00-${TRACE_ID}-${PARENT_ID}-01'*/ SELECT '${MARKER}'::text AS actual_query_visible;"

sleep 8
sudo -u postgres psql -d postgres -Atqc "SELECT processed_traces || '|' || processed_spans || '|' || otel_sent_spans || '|' || otel_failures FROM pg_tracing_info();"
echo "$TRACE_ID"
echo "$MARKER"
```

Expected:

```text
processed_traces > 0
processed_spans > 0
otel_sent_spans > 0
otel_failures = 0
```

## 10. Query Text Behavior

`pg_tracing` sends normalized query text and parameters separately.

Example local span output:

```text
Select query | SELECT $1::text AS actual_query_visible | 'actual_query_visible_20260502033315'
Planner      | Planner
ExecutorRun  | ExecutorRun
Result       | Result
```

You will not get a fully interpolated SQL string as the span name. This is normal and safer. The span operation contains normalized SQL, while the `parameters` field contains values up to `pg_tracing.max_parameter_size`.

To adjust parameter visibility:

```sql
ALTER SYSTEM SET pg_tracing.max_parameter_size = '1024';
SELECT pg_reload_conf();
```

Set it lower if query values may contain sensitive data.

## 11. Sampling

Current setup:

```text
pg_tracing.sample_rate = 0.05
pg_tracing.caller_sample_rate = 1
```

That means:

- About 5% of normal queries are traced.
- Queries with a sampled W3C `traceparent` are traced deterministically.

Force a trace using SQLCommenter:

```sql
/*traceparent='00-00000000000000000000000000000123-0000000000000123-01'*/ SELECT 1;
```

Increase global sampling only with care:

```sql
ALTER SYSTEM SET pg_tracing.sample_rate = '0.10';
SELECT pg_reload_conf();
```

`1.0` traces every query and can be expensive/noisy.

## 12. Troubleshooting

### Smoke traces show up but Postgres traces do not

Check:

```bash
sudo -u postgres psql -Atqc "SHOW shared_preload_libraries;"
sudo -u postgres psql -Atqc "SHOW pg_tracing.otel_endpoint;"
sudo -u postgres psql -d postgres -Atqc "SELECT * FROM pg_tracing_info();"
```

If `otel_endpoint` is blank, set it and restart PostgreSQL.

### Logs stop appearing

Postgres logs are event-driven. With this config, fast normal queries are not logged unless they are DDL, connections/disconnections, lock waits, temp files, checkpoints, autovacuum events, or slower than `500ms`.

Generate a known log:

```bash
sudo -u postgres psql -Atqc "SELECT pg_sleep(0.65);"
```

### Collector has export errors

```bash
sudo journalctl -u otelcol-contrib --since "10 minutes ago" --no-pager | grep -Ei 'Exporting failed|Permanent error|HTTP Status Code|401|403|404|500|error'
```

Common causes:

- Wrong OpenObserve org in endpoint.
- Missing trailing slash on endpoint.
- Token not valid for org/stream.
- Using `/traces` as the exporter endpoint base.
- Trying gRPC `:5081` when the host cannot reach that port.

### PostgreSQL fails after preload change

Restore the backed-up config and restart:

```bash
sudo cp -a /var/lib/pgsql/16/data/postgresql.auto.conf.bak.<timestamp> /var/lib/pgsql/16/data/postgresql.auto.conf
sudo chown postgres:postgres /var/lib/pgsql/16/data/postgresql.auto.conf
sudo systemctl reset-failed postgresql-16
sudo systemctl start postgresql-16
```

## References

- OpenTelemetry Collector releases: https://github.com/open-telemetry/opentelemetry-collector-releases
- PostgreSQL receiver docs: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/postgresqlreceiver
- File log receiver docs: https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/filelogreceiver
- `pg_tracing` GitHub: https://github.com/DataDog/pg_tracing
- `pg_tracing` PGXN docs: https://pgxn.org/dist/pg_tracing/0.1.1/doc/pg_tracing.html
