# LactoGrid Enterprise — System Architecture

> **STATUS: aspirational / in-progress**
> Last updated: 2026-05-29 (ish, I kept editing this on the train)
> Author: me (Tobias). If something is wrong ask me not Renata, she hasn't touched this doc since February

---

## Overview

LactoGrid Enterprise is a real-time brine monitoring platform for industrial fermentation. The *intended* architecture is a microservices topology. The *actual* architecture is a 4000-line Python monolith and a cron job that Héctor wrote in bash and refuses to explain.

This document describes where we want to go. The gap between this doc and `src/` is... significant. JIRA-1182 is supposed to track that. It doesn't, really.

---

## High-Level Topology (Target State)

```
                        ┌──────────────────────────────────────────────┐
                        │             EXTERNAL SENSORS                  │
                        │  (Mettler-Toledo pH probes, custom SPI rigs)  │
                        └────────────────────┬─────────────────────────┘
                                             │ MQTT over TLS
                                             ▼
┌──────────────┐     gRPC      ┌─────────────────────────┐
│  Ingest GW   │◄──────────────│    Edge Aggregator       │
│  (Go)        │               │    (Rust, maybe C++)     │
│              │               │    runs on-prem           │
└──────┬───────┘               └─────────────────────────┘
       │
       │  Kafka topic: raw.brine.telemetry
       ▼
┌──────────────────────────────────────────────┐
│                 Kafka Cluster                 │
│  topics:                                      │
│    raw.brine.telemetry                        │
│    processed.alerts                           │
│    processed.aggregates                       │
│    audit.events            (DO NOT DELETE)    │
└──────────┬───────────────────────────────────┘
           │
     ┌─────┴──────────────────────────────┐
     │             Stream Processors       │
     │                                     │
     │  ┌─────────────────────────────┐   │
     │  │ NaCl Concentration Service  │   │
     │  │ (Python / Faust)            │   │
     │  │ owner: me                   │   │
     │  └─────────────────────────────┘   │
     │                                     │
     │  ┌─────────────────────────────┐   │
     │  │ pH Drift Anomaly Detector   │   │
     │  │ (Python, sklearn window)    │   │
     │  │ TODO: ask Priya if the      │   │
     │  │ rolling window is 15s or    │   │
     │  │ 30s — CR-2291               │   │
     │  └─────────────────────────────┘   │
     │                                     │
     │  ┌─────────────────────────────┐   │
     │  │ Lactobacillus Activity Est. │   │
     │  │ (R service, yes really)     │   │
     │  │ Renata owns this, godspeed  │   │
     │  └─────────────────────────────┘   │
     └─────────────────────────────────────┘
           │
           ▼
┌──────────────────────────┐       ┌──────────────────────────┐
│   TimescaleDB            │       │   Redis (hot cache)       │
│   (persistent metrics)   │       │   TTL: 90s probably       │
│                          │       │   TODO: confirm w/ DevOps │
└──────────┬───────────────┘       └──────────┬───────────────┘
           │                                   │
           └──────────────┬────────────────────┘
                          │
                          ▼
             ┌────────────────────────┐
             │   Query API            │
             │   (FastAPI, Python)    │
             │   /v2/ — don't use v1  │
             └────────────┬───────────┘
                          │  REST / WebSocket
                          ▼
             ┌────────────────────────┐
             │   Operator Dashboard   │
             │   (React + Recharts)   │
             │   port 3000 in dev     │
             └────────────────────────┘
```

---

## Data Flow — Brine Telemetry (Happy Path)

1. **Sensor → Edge Aggregator**: pH, NaCl%, temperature, and ORP readings stream over MQTT at ~200ms intervals per tank. The edge box batches these into 1s windows before forwarding. Batching logic is in `edge/aggregator.rs` which does not exist yet.

2. **Edge → Ingest Gateway**: gRPC call with a `BrineReading` protobuf. The proto definition lives in `proto/brine.proto`. Also does not exist yet. The current implementation just POSTs JSON to an endpoint Héctor's cron job polls. Incrível.

3. **Ingest → Kafka**: Gateway validates the reading (range checks, tank ID lookup, timestamp sanity) and publishes to `raw.brine.telemetry`. Partitioned by `tank_id` so ordering is preserved per tank. We discussed partitioning by facility instead — don't, the consumer lag gets ugly. Dmitri tried this in staging, cost us a whole afternoon in March.

4. **Stream Processing**: Three consumers run in parallel (see topology diagram above). Each enriches or transforms the reading and publishes results downstream. The NaCl service and pH detector publish to `processed.alerts` when thresholds are breached. Thresholds are config-driven — see `config/thresholds.yaml` (this one actually exists, good).

5. **Persistence**: Processed aggregates land in TimescaleDB via a simple JDBC sink connector. Raw readings are retained for 72h in Kafka (configurable), then gone. If you need longer raw retention talk to me, there's a cost.

6. **Hot Path**: The Redis cache gets written by the NaCl service on every reading — latest value per tank. Dashboard polls this for the live gauges. TTL is hardcoded at 90 seconds right now which is embarrassing but it works.

7. **Query API**: Serves both historical (TimescaleDB) and live (Redis) data. v2 endpoints only. The v1 mess is still there for one legacy customer (hi Mikkelsen GmbH) and will not be removed until #441 is resolved.

8. **Dashboard**: WebSocket connection for live alerts, REST polling for everything else. Hanna keeps asking for SSE instead of WebSocket, maybe she's right, I keep saying "after the Kafka migration" and then not doing the Kafka migration.

---

## Services Not Yet Built (but named with confidence in other docs)

| Service | Description | Status |
|---|---|---|
| `lacto-edge-agg` | Rust edge aggregator | design doc only |
| `lacto-ingest` | Go ingest gateway | 60% done, branch: `feature/ingest-gw` |
| `lacto-nacl-svc` | NaCl concentration stream processor | 40% done |
| `lacto-ph-anomaly` | pH drift detector | exists but uses wrong window size (CR-2291) |
| `lacto-lacto-est` | Lactobacillus activity estimator | Renata is handling it |
| `lacto-query-api` | FastAPI query layer | this one is actually done, mostly |
| `lacto-dashboard` | React frontend | done enough |
| `lacto-audit` | Compliance audit log service | not started, needed for EU customers, JIRA-1401 |

---

## Infrastructure Notes

- **Deployment target**: Kubernetes, but currently we run `docker-compose up` and pretend. The `k8s/` directory has 3 files and none of them work.
- **Service mesh**: Istio, eventually. Right now: nothing. Services talk directly and we trust the VPC.
- **Auth**: JWTs issued by Keycloak. The edge aggregator doesn't validate tokens (TODO — before GA, seriously).
- **Secrets management**: Vault. In theory. In practice there's a `config/secrets.yaml` with things in it that shouldn't be in git. я знаю, я знаю. JIRA-1388.

---

## Capacity Estimates (totally made up but plausible-looking)

| Component | Target throughput |
|---|---|
| Per tank telemetry | 5 readings/sec |
| Max tanks per cluster | 2,048 |
| Kafka peak ingress | ~10,000 msg/sec |
| TimescaleDB writes | ~3,000 rows/sec |
| Query API p99 latency | < 80ms (ha) |
| Dashboard WebSocket connections | up to 500 concurrent |

The 2,048 tank limit is not a hard technical limit, it's what fits on the TimescaleDB instance we can afford. If Mikkelsen ever actually buys the enterprise tier we'll need to revisit.

---

## Open Questions / Blockers

- [ ] Does Renata's R service need its own Kafka consumer group or can it share with the pH detector? Blocked since April 3.
- [ ] Héctor's cron job — do we replace it before or after the Kafka migration? He says before, I say it doesn't matter, nobody has decided.
- [ ] The audit log schema — legal sent a PDF about EU fermentation data retention requirements. I have not read it. JIRA-1401 is supposed to track this but the ticket has no assignee. 탁월한 계획.
- [ ] Redis cluster vs. standalone — DevOps wants cluster mode, I said standalone is fine for now, we're at a standoff. Everything is fine.
- [ ] gRPC vs REST for ingest — the diagram says gRPC. The implementation says REST. One of these is lying.

---

*this doc reflects a hopeful vision of a future codebase. please do not file bugs against the architecture.*