# Securing an installation: encrypting the traffic inside it

Everything that reaches an installation from outside is encrypted at its edge: the console and the
API behind the ingress or reverse proxy, the client SDKs' gRPC endpoint, Edge Nodes' link. Inside
the installation the services talk to each other over the cluster or Compose network. **Internal
TLS** encrypts that traffic too and authenticates both ends, so that a party inside the network can
neither read nor tamper with telemetry, commands or service tokens.

How this and the platform's other security controls map to IEC 62443-4-2, with the gaps, is in
[IEC 62443-4-2 self-assessment](iec-62443-4-2.md).

- [What internal TLS covers](#what-internal-tls-covers)
- [How it works](#how-it-works)
- [PostgreSQL and Redis](#postgresql-and-redis)
- [Switching it on with Helm](#switching-it-on-with-helm)
- [Switching it on with Docker Compose](#switching-it-on-with-docker-compose)
- [Workloads outside core](#workloads-outside-core)
- [The final step: refusing plaintext](#the-final-step-refusing-plaintext)
- [Bringing your own CA](#bringing-your-own-ca)
- [Checking that it works](#checking-that-it-works)
- [What it costs](#what-it-costs)
- [What is not covered yet](#what-is-not-covered-yet)

## What internal TLS covers

| Path | Without internal TLS | With internal TLS |
| --- | --- | --- |
| Core service ↔ core service (gRPC) | service token per call, plaintext | **mutual TLS**: each service presents its own certificate, the token is bound to it |
| Ingress / reverse proxy → admin-console API | plaintext inside the cluster | TLS to admin-console's certificate |
| Client SDKs' gRPC ingress → core services | plaintext inside the cluster | TLS to each service's certificate |
| Edge Nodes → edge-link | TLS (edge-link's own certificate) | unchanged; the same listener also serves the core |
| Core services → PostgreSQL | password, plaintext | TLS to PostgreSQL's certificate (`sslmode=verify-full`), then the password |
| Core services → Redis | password, plaintext | TLS to Redis's certificate (`rediss://`), then the password |
| Edge adapters, simulator, Integration Hub → core services (gRPC) | edge credential per call, plaintext | TLS to each service's certificate, then the edge credential |
| Edge adapters, simulator, Integration Hub → Redis / PostgreSQL | password, plaintext | TLS to the store's certificate, then the password |
| Edge workloads → admin-console's key set (HTTP) | plaintext | HTTPS to admin-console's certificate |
| Console (server side) → admin-console API, media server auth hook → admin-console | plaintext inside the cluster | HTTPS to admin-console's certificate |
| AI assistant (agent service) → admin-console (gRPC, key set) | agent credential per call, plaintext | TLS to admin-console's certificate, then the agent credential |
| admin-console, mission-autonomy → AI assistant (chat turns, AI nodes) | service token per call, plaintext | TLS to the agent service's own certificate, then the service token |
| Keycloak → its database (`keycloak-postgres`) | password, plaintext | TLS to the database's certificate (`sslmode=verify-full`), then the password |
| Core services → edge adapters, simulator, Integration Hub bridges (commands) | signed service token per call, plaintext | **mutual TLS** to the adapter's own certificate, then the service token |

Every core service keeps its plaintext port for the health probes and, until the
[final step](#the-final-step-refusing-plaintext), for callers that have not moved to TLS yet.

## How it works

One **internal certificate authority (CA)** per installation issues a certificate to every core
service (connector, live-data, remote-control, mission-autonomy, admin-console, edge-link) and to
the agent service, which runs the AI assistant. The
certificate names the service as its callers reach it (`connector-service`,
`connector-service.<namespace>.svc`, …) and is good for server and client authentication.

A service with `ZQNT_INTERNAL_TLS=true` serves its gRPC API over TLS 1.3 on
`ZQNT_INTERNAL_TLS_PORT` (default `8443`) with that certificate, asks every caller for a client
certificate and verifies a presented one against the CA, and dials the other core services over TLS
on the same port, presenting its own certificate. The files are read from
`/etc/zqnt/internal-tls/{tls.crt,tls.key,ca.crt}` (`ZQNT_INTERNAL_TLS_CERT`, `_KEY`, `_CA`) and
re-read every `ZQNT_INTERNAL_TLS_RELOAD_PERIOD` (default `10m`): a renewed certificate is picked
up by new connections without a restart. Private keys are PKCS#8 PEM.

A **platform service token** (what one core service sends another) is bound to the caller's
certificate once the final step is on: captured on the network or from a log, the token is
worthless without the key of the pod it was issued to. A person's token and an edge credential are
not bound to a certificate; their calls need TLS, not a client certificate.

## PostgreSQL and Redis

The same CA issues a server certificate to the installation's PostgreSQL and Redis, named as the
services reach them (`postgres-v2`, `redis-v2`; `postgres`, `redis` on Compose), and on Helm to
Keycloak's own PostgreSQL (`keycloak-postgres`), which Keycloak then reaches with
`sslmode=verify-full`. With
`ZQNT_INTERNAL_TLS=true` a core service connects to PostgreSQL with `sslmode=verify-full` on both
of its pools (the reactive one and Flyway's) and to Redis on its TLS port with `rediss://`, each
time checking the server's certificate against the CA **and** the server's name, so that nothing
inside the network can pose as the database or the cache. The password still authenticates the
service afterwards; neither store asks the services for a client certificate.

Redis keeps serving its plaintext port next to the TLS one, and PostgreSQL keeps accepting
plaintext sessions, until the [final step](#the-final-step-refusing-plaintext), for a workload
that has not moved yet (an edge adapter of your own on an older SDK). A core service whose Redis
URL still says `redis://` while internal TLS is on connects with `rediss://` rather than silently
falling back to plaintext.

For a managed PostgreSQL or Redis outside the installation, which the internal CA cannot vouch
for, set `ZQNT_INTERNAL_TLS_POSTGRES=false` or `ZQNT_INTERNAL_TLS_REDIS=false` (Helm:
`internalTls.postgres.enabled`, `internalTls.redis.enabled`): the service then keeps its own
connection settings for that store, which you configure for its certificate as before.

## Switching it on with Helm

The chart needs cert-manager (it already issues the ingress certificates). In your values:

```yaml
internalTls:
  enabled: true
```

The upgrade creates the installation's CA (`Issuer zqnt-internal-ca`, Secret `zqnt-internal-ca`),
a `Certificate` per core workload (Secret `<workload>-internal-tls`, 90 days, renewed 30 days
before the end, key rotated on every renewal), mounts them, sets `ZQNT_INTERNAL_TLS=true`, adds the
TLS port `grpcs` to the Services and NetworkPolicies, and moves the gRPC ingress and the console API
ingress to the services' TLS listeners. The chart's own PostgreSQL (`postgres-v2`) and Redis
(`redis-v2`) get a certificate each and serve TLS: PostgreSQL with `ssl=on` on its usual port,
Redis on `internalTls.redis.port` (6380) next to its plaintext port; the core services connect
that way, and the stores restart once for it. Keycloak's database (`keycloak-postgres`, with
`keycloak.database.deployInCluster`) gets a certificate as well and Keycloak connects to it with
`sslmode=verify-full`; `internalTls.postgres.enabled: false` leaves both databases as they are.
The agent service (`agentService.enabled`) gets its own certificate too, see
[Workloads outside core](#workloads-outside-core). Nothing else changes: the plaintext ports stay for
the probes and for callers outside core.

The console and the media server get the CA certificate alone, the `ca.crt` item of the CA Secret
(`internalTls.ca`), mounted at `/etc/zqnt/internal-tls/ca.crt`; the edge adapters (DJI, AI,
SAPIENT, ONVIF), the simulator and the Integration Hub get a server certificate of their own next
to it for the commands the core sends them. All of them are pointed at the TLS listeners: see
[Workloads outside core](#workloads-outside-core). Their images
must carry the change (the 3.1 line of the adapters, simulator, Integration Hub and console);
switch `internalTls.enabled` on together with them, not before.

A renewed store certificate is read at the next restart of `postgres-v2` / `redis-v2` /
`keycloak-postgres` (`kubectl rollout restart deployment/postgres-v2 -n <namespace>`); the core
services and the agent service reload theirs on their own. Switching `internalTls.require`
restarts both databases once, so that they read their new access rules.

With edge-link enabled, `services.edgeLink.tls.port` must equal `internalTls.port` (both `8443` by
default): edge-link has one TLS listener for nodes and the core, with both certificates on it and
SNI choosing per client.

## Switching it on with Docker Compose

Issue the CA and the certificates once, then add the overlay to every `docker compose` call:

```bash
scripts/internal-tls/make-certs.sh internal-tls
docker compose --env-file .env.customer \
  -f docker-compose.customer.yml -f docker-compose.internal-tls.yml up -d
```

`make-certs.sh` writes `internal-tls/ca.crt` and `internal-tls/<service>/{tls.crt,tls.key,ca.crt}`
for every core service, for `postgres` and for `redis` with openssl (OpenBao's PKI engine works
just as well: issue a certificate per service with `DNS:<service>` and write the same three files).
The overlay mounts each service's directory, sets `ZQNT_INTERNAL_TLS=true`, starts PostgreSQL with
`ssl=on` and Redis with a TLS port 6380 next to its plaintext port, points the core services at
`rediss://redis:6380`, and verifies Keycloak's database connection against the CA as well. The
containers read the files as their own user, so keep the directory where only the installation's
operator can reach it. The certificates are good for 90 days: run the script again before that and
restart the services; the CA is kept.

The admin-console API stays published in plaintext on 8005 for the reverse proxy in front of it;
8443 serves the same API over TLS with the internal CA. The overlay also moves the simulator
(`--profile simulator`) to the core services' TLS ports, Redis's TLS port and admin-console's key
set over HTTPS, and the console's server-side proxy to `https://admin-console-service:8443`, each
with `internal-tls/ca.crt` mounted alone: the plaintext addresses in `.env.customer` stay as they
are and are overridden by the overlay.

## Workloads outside core

Everything that calls the core from inside the installation without being a core service — the
edge adapters, the simulator, the Integration Hub, the console's server side and the media
server's auth hook — reads the same two settings:

| Variable | Meaning |
| --- | --- |
| `ZQNT_INTERNAL_TLS=true` | call the core services, Redis, PostgreSQL and admin-console's key set over TLS, each connection verified against the CA **and** the dialled host name; off (the default) is plaintext |
| `ZQNT_INTERNAL_TLS_CA` | the CA certificate, default `/etc/zqnt/internal-tls/ca.crt`; a missing file stops the workload at start instead of falling back to plaintext |

They present **no client certificate**: their edge credential (`ZQNT_EDGE_TOKEN`), the console
session or the hook secret authenticates them as before, now over TLS. The Helm chart and the
Compose overlay set both variables and the TLS addresses (`…:8443`, `rediss://…:6380`,
`sslmode=verify-full` on the Integration Hub's database URL, the key set on
`https://…:8443/api/admin-console/auth/service-keys`); an adapter you run elsewhere, built on
the Java, Python or Go Edge SDK (3.1 or later), takes the same two variables plus the CA file,
and the client SDKs read them too for a client inside the installation.

The Edge SDKs keep plaintext as the default, so an adapter on an older SDK keeps working until the
[final step](#the-final-step-refusing-plaintext); from then on it is refused.

The **agent service** (the AI assistant) reads the same two variables and additionally serves its
own gRPC API, which admin-console and mission-autonomy call, over TLS:

| Variable | Meaning |
| --- | --- |
| `ZQNT_INTERNAL_TLS_PORT` | its TLS port, default `8443`, next to its plaintext port (`AGENT_SERVICE_PORT`, `8020`) |
| `ZQNT_INTERNAL_TLS_CERT`, `ZQNT_INTERNAL_TLS_KEY` | its certificate and key, default `tls.crt` / `tls.key` in `/etc/zqnt/internal-tls`; a renewed certificate is used from the next connection on, without a restart |
| `ZQNT_INTERNAL_TLS_REQUIRE=true` | closes its plaintext port |

It calls admin-console on its TLS port (`ADMIN_CONSOLE_SERVICE_PORT=8443`) with its agent
credential and asks the callers for no client certificate. The Helm chart sets all of it and adds
`agent-service` to the services the core dials over TLS (`ZQNT_INTERNAL_TLS_CLIENTS`); a missing
or unreadable CA, certificate or key stops it at start and names the variable.

### Commands to the adapters

The core sends commands by dialling the gRPC endpoint an adapter registered (its
`EdgeAdapterService`); remote-control and mission-autonomy do that. An adapter with a certificate
of its own takes these commands over mutual TLS:

| Variable | Meaning |
| --- | --- |
| `ZQNT_INTERNAL_TLS_CERT`, `ZQNT_INTERNAL_TLS_KEY` | its certificate and key (PEM, PKCS#8), issued by the installation's CA for the host name the core dials; setting the certificate is what switches the TLS port on. Without it the adapter takes commands over plaintext, as before |
| `ZQNT_INTERNAL_TLS_PORT` | its TLS port, default `8443`, next to its plaintext gRPC port |
| `ZQNT_INTERNAL_TLS_REQUIRE=true` | closes its plaintext gRPC port |

The adapter registers its endpoint as `grpcs://<host>:<TLS port>` and asks every caller for a
client certificate from the installation's CA (`ZQNT_INTERNAL_TLS_CA`): only a core service gets
through. The core checks the adapter's certificate against the CA and the host name, presents its
own and still sends the signed service token with every command. The certificate needs server
authentication only. The chart's adapters, the simulator and the Integration Hub pick up a renewed
one without a restart; an adapter of your own on a plain grpc-java server built with the Java SDK's
`InternalTlsServer` reads it at start, so restart it after a renewal. A missing or unreadable
certificate, key or CA stops the adapter at start and names the variable. This works the same in
the Java, Python and Go Edge SDKs; the DJI adapter, the AI, SAPIENT, ONVIF, MAVLink, Betaflight and
RNS adapters, the simulator and the Integration Hub's bridges carry it.

The Helm chart issues the certificate (Secret `<service>-internal-tls`, named after the adapter's
Service), mounts it and sets the variables for every adapter it runs (DJI, AI, SAPIENT, ONVIF, the
simulator, the Integration Hub); the Compose overlay does it for the simulator, and
`make-certs.sh` writes its certificate to `internal-tls/simulator/`. An adapter you run elsewhere
needs a certificate from the installation's CA naming the host it registers, issued for
server authentication (with openssl as in `make-certs.sh`, `extendedKeyUsage = serverAuth`), or
OpenBao's PKI engine.

Roll out the core first: an older core cannot dial a `grpcs://` endpoint.

## The final step: refusing plaintext

`ZQNT_INTERNAL_TLS_REQUIRE=true` (Helm: `internalTls.require: true`; Compose: in `.env.customer`)
closes the door: a gRPC call that arrives over plaintext is refused before its credential is read,
a platform service token is accepted only together with the caller's client certificate, and the
core sends commands only to adapters that registered a `grpcs://` endpoint; the chart's adapters
close their plaintext gRPC port. An adapter of your own that does not serve TLS yet is then out
of reach, unless `ZQNT_INTERNAL_TLS_REQUIRE_ADAPTERS=false` (Helm: `internalTls.requireAdapters:
false`) keeps plaintext commands for it. On
Helm the same switch closes Redis's plaintext port and makes PostgreSQL reject a session without
TLS; on Compose set `ZQNT_REDIS_PLAINTEXT_PORT=0` and `ZQNT_POSTGRES_PLAINTEXT=reject` in
`.env.customer` alongside it.

The order that keeps the installation working at every step:

1. **Roll out the images** of every workload with its internal TLS change — the core services
   (3.0.1 or later), then the edge adapters, the simulator, the Integration Hub and the console
   (their 3.1 images) — while internal TLS is still off; nothing changes yet.
2. **Switch internal TLS on** (`internalTls.enabled: true`; Compose: issue the certificates and
   add the overlay). The core services serve TLS next to their plaintext ports and call each other
   over mutual TLS; the workloads outside core move to the TLS listeners; the plaintext ports
   stay open. Check the log lines and `pg_stat_ssl` / `CLIENT LIST` below: nothing of yours should
   still appear on a plaintext port, apart from the health probes and the metrics scrape.
3. **Move what is still on plaintext**: an edge adapter of your own gets the two variables and
   the CA file; a client of your own inside the installation the same, or stays on the public
   gRPC ingress, which is TLS already.
4. **Refuse plaintext**: `internalTls.require: true` (Compose: the three `.env.customer`
   settings). From now on a plaintext gRPC call is answered with `UNAUTHENTICATED`, Redis's
   plaintext port is closed, PostgreSQL (and on Helm Keycloak's database) rejects a plaintext
   session and the agent service closes its plaintext port; the core services' health probes keep
   their plaintext HTTP port, which serves no gRPC API.

Until step 4 an installation with internal TLS on already encrypts every call between the core
services, the ingresses, the console API, the database and the cache, and from the edge
workloads, and only tolerates callers that have not moved yet. To go back one step, switch
`require` off again; the certificates stay.

## Bringing your own CA

Helm: set `internalTls.issuer.create: false` and name your cert-manager issuer in
`internalTls.issuer` (`kind` and `name`), for example a `Vault` issuer backed by OpenBao's PKI
engine or an issuer for a corporate CA. The Certificates then come from it; what the services need
is `tls.crt`, `tls.key` (PKCS#8) and `ca.crt` in each workload's Secret, which cert-manager writes
for CA-type issuers.

Compose: write the three files per service yourself; the paths can be changed with
`ZQNT_INTERNAL_TLS_CERT`, `ZQNT_INTERNAL_TLS_KEY` and `ZQNT_INTERNAL_TLS_CA`.

## Checking that it works

A service logs `Internal TLS on: dialling [...] over mutual TLS on port 8443` at start and
`Listening on: http://0.0.0.0:<port> and https://0.0.0.0:8443`. From a pod or container with
openssl:

```bash
openssl s_client -connect connector-service:8443 -CAfile /etc/zqnt/internal-tls/ca.crt </dev/null
```

shows the service's certificate, `Verify return code: 0 (ok)` and `TLSv1.3`. With `require` on, a
plaintext gRPC call is answered with `UNAUTHENTICATED: This installation accepts gRPC calls over TLS
only`, and a platform token without a client certificate with `UNAUTHENTICATED: A platform service
token needs the caller's client certificate`. On Kubernetes, `kubectl get certificate -n <namespace>`
lists every workload certificate with `READY True`.

For the stores: in PostgreSQL, `select usename, ssl, version from pg_stat_ssl join
pg_stat_activity using (pid) where client_addr is not null` lists every session with `ssl = t` and
`TLSv1.3` for the core services and the Integration Hub (a plaintext one shows `f`);
`redis-cli -p 6380 --tls --cacert ca.crt ping` answers `PONG`, and `CLIENT LIST` on the TLS port
shows the services', adapters' and simulator's connections while the plaintext port only has those
of the workloads that have not moved yet.

The agent service logs `agent service listening on :8020, :8443 (TLS)` (only `:8443 (TLS)` with
`require`), `admin-console at …:8443 reachable` and the key set on `https://…`. Keycloak's
database: the same `pg_stat_ssl` query run in `keycloak-postgres` lists Keycloak's sessions with
`ssl = t`.

For a workload outside core: it starts without a certificate error and its telemetry keeps
arriving; an adapter with its own certificate registers `grpcs://` (`redis-cli GET
zqnt:edge-endpoints:<VENDOR>`), and `openssl s_client -connect <adapter>:8443 -CAfile
/etc/zqnt/internal-tls/ca.crt </dev/null` shows `Verify return code: 0 (ok)` and a request for a
client certificate. With `require` on, a command to an adapter that registered a plaintext
endpoint fails with `registered a plaintext endpoint; this installation sends commands to adapters
over TLS only`; an adapter with `ZQNT_INTERNAL_TLS=true` but no CA file refuses to start and names
`ZQNT_INTERNAL_TLS_CA`. From its pod, `openssl s_client -connect connector-service:8443 -CAfile
/etc/zqnt/internal-tls/ca.crt </dev/null` shows `Verify return code: 0 (ok)`.

## What it costs

Measured on a single-node Kubernetes installation, inside the cluster, plaintext against TLS on
the same servers (short runs at saturation, so an upper bound per call):

| Hop | Plaintext | TLS |
| --- | --- | --- |
| gRPC between services, persistent channel | p50 2.0–2.6 ms, p95 6.5 ms | p50 2.2–2.7 ms, p95 7.3–8.8 ms |
| HTTPS to admin-console, keep-alive | p50 1.2 ms, p95 2.2 ms | p50 2.0 ms, p95 2.7 ms |
| PostgreSQL query (`SELECT 1`) | 0.37 ms | 0.51 ms |
| New PostgreSQL connection (password + handshake) | 124 ms | 137 ms |
| Redis `GET` / `PING` | p50 0.13–0.14 ms | p50 0.17–0.23 ms |

In practice: about 0.15 ms more per database query, under 0.1 ms per cache call and up to about
1 ms at the tail of a call between services. The services keep their connections open, so the
handshake is paid once per connection, not per call.

## What is not covered yet

- **The simulator's fleet controls.** admin-console reaches the simulator's control port (`9191`,
  adding and removing simulated devices) over plaintext with the operator's token.
- **Metrics.** The metrics endpoint stays plaintext for Prometheus, on the management port that
  serves nothing else.
