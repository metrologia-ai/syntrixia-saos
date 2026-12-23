# Syntrixia® SAOS™ (Syntrixia Agentic Operating System)

**Document:** README.md

**Copyright (c) 2024-2027 Metrologia, LLC. All Rights Reserved.**

**Created:** 2026-11-28

## 0. Solution Overview

SAOS™ (Syntrixia Agentic Operating System) is the agent layer of the Syntrixia® suite, and this repository gives its baseline solution architecture, to use as a reference architecture for your own site. Fifteen specialized agents run as one cooperating fleet: a coordinator agent takes every request, delegates each distinct agentic operation to the specialist agent that owns it, and returns a single consolidated answer, so there is no agent orchestration for your team to build or maintain. The fourteen specialists sit in four role groups: Detect & Analyze, Interpret & Explain, Record & Reason, and Act & Notify. The agents talk to each other over the open Agent-to-Agent (A2A) protocol and share one set of agent services: layered agent memory, a vector retrieval index, a tool gateway over the Model Context Protocol (MCP), sandboxed code execution, tracing, and local language models (Llama 3.1 8B, Llama 3.2 3B and BGE-M3 embeddings) reached through one LLM gateway. SAOS™ consumes the rest of the suite: pattern events from DataFabrica™ AI, equipment telemetry collected by TelemetryConnect™ AI, governed tables and documents in DataFabrica™ Lakehouse, the equipment knowledge graph of EqpLife Ontology™, prompt optimization and agent evaluation from the ModellusFabrica™ AI ML Development service, and Syntrixia® ObserveSpace™ for agent and LLM traces. It is bundled as eight functional domains, each a group of services addressed by a domain-style name such as `orchestrate.<domain>`, and runs on the IBM Agent Stack® platform on a Kubernetes cluster at your site.

## 1. SAOS™ Architecture

```text
  Equipment engineers   Dashboards and apps   Pattern events     Automated triggers
  (agent UI)            (A2A API)              (event backbone)
              |                 |                    |                 |
 +------------v-----------------v--------------------v-----------------v-----------+
 | Your site: a Kubernetes cluster on hardware your organization owns              |
 |  request.<domain>      agent UI, A2A agent API, event and question intake       |
 |  orchestrate.<domain>  coordinator: routes, delegates, consolidates one answer  |
 |  +----------------+ +----------------+ +----------------+ +----------------+    |
 |  | detect         | | explain        | | record         | | act            |    |
 |  | Detect &       | | Interpret &    | | Record &       | | Act & Notify   |    |
 |  | Analyze        | | Explain        | | Reason         | |                |    |
 |  +----------------+ +----------------+ +----------------+ +----------------+    |
 |  services.<domain>     memory, retrieval, tool gateway, LLM gateway, sandbox    |
 |  runtime.<domain>      IBM Agent Stack platform: hosting, registry, identity    |
 +------------------------------------+--------------------------------------------+
                                      v
 One consolidated answer, alerts and notifications, governed records, traces
```

- Control flow: a request enters at the top from an engineer, a dashboard or app, a pattern event or an automated trigger; the coordinator fans it out to the specialists it needs, and the answer returns up the same path.
- Request plane: the agent UI signs users in once; apps and other agents call the A2A agent API; the pattern-event intake admits each event once, resolves its equipment and tenant, and hands the coordinator one incident task.
- Orchestration: the coordinator routes by keyword rules by default or by a language model when configured, and delegates to one specialist, to several in parallel, or to a chain; named chains and scenarios are versioned configuration, not code.
- Specialists: each agent owns one job. Data Storer is the single governed write path and redacts sensitive fields; Command Executor runs only registered analysis code and approved procedures in a read-only sandbox, denied by default.
- Grounding: agents check each answer against the evidence they retrieved; a claim that cannot be traced to its source is dropped rather than returned.
- Shared services: memory, retrieval, tools, models and tracing are shared by every agent.
- Deployment: everything inside the frame runs at your site.

## 2. SAOS™ Components

| Domain                 | Role                          | Service names                                                         |
|:-----------------------|:------------------------------|:----------------------------------------------------------------------|
| `request.<domain>`     | Take every request in         | ui.request, a2a.request, events.request, stream.request               |
| `orchestrate.<domain>` | Coordinator, 1 agent          | coordinator.orchestrate, route.orchestrate, delegate.orchestrate      |
| `detect.<domain>`      | Detect & Analyze, 3 agents    | stream.detect, anomaly.detect, history.detect                         |
| `explain.<domain>`     | Interpret & Explain, 5 agents | translate.explain, retrieve.explain, summary.explain, inquiry.explain |
| `record.<domain>`      | Record & Reason, 2 agents     | store.record, synth.record, redact.record                             |
| `act.<domain>`         | Act & Notify, 4 agents        | alert.act, exec.act, text.act, call.act                               |
| `services.<domain>`    | Shared agent services         | memory.services, index.services, tools.services, llm.services         |
| `runtime.<domain>`     | IBM Agent Stack® platform     | host.runtime, registry.runtime, idp.runtime, db.runtime               |
| `access.<domain>`      | Shared with the suite         | idp.access, secrets.access, policy.access, audit.access               |

The fleet, 15 agents:

| Role group          | Agent               | Job                                                          |
|:--------------------|:--------------------|:-------------------------------------------------------------|
| Orchestration       | Coordinator         | Plans each request, delegates it, consolidates one answer    |
| Detect & Analyze    | Stream Processor    | Live signal windowing and real-time pattern detection        |
| Detect & Analyze    | Anomaly Detector    | Control limits, drift and statistical outlier scoring        |
| Detect & Analyze    | Data Processor      | Historical trends, batch analysis and forecasting            |
| Interpret & Explain | Data Translator     | Vendor payloads into one canonical equipment model           |
| Interpret & Explain | Knowledge Retrieval | Adaptive retrieval that explains why a condition occurred    |
| Interpret & Explain | Summary             | Evidence-cited summaries; every claim traced to its source   |
| Interpret & Explain | Inquiry             | Conversational question answering across the data estate     |
| Interpret & Explain | Research            | External source discovery and outbound reference lookups     |
| Record & Reason     | Data Storer         | The single governed write path; redacts sensitive fields     |
| Record & Reason     | Synthesizer         | Grounded evidence into knowledge-graph facts, ontology terms |
| Act & Notify        | Alert Processor     | Severity, service-level tiering and escalation routing       |
| Act & Notify        | Command Executor    | Runs analysis code and approved procedures, sandboxed        |
| Act & Notify        | Texting             | Sends a critical alert as a text message to on-call staff    |
| Act & Notify        | Phone Call          | Places a voice call that speaks the alert aloud              |

- Rows: each row is one domain; read a service as `service.domain.<domain>`, for example `coordinator.orchestrate.<domain>`.
- Notifications: Texting and Phone Call start once a notification provider is configured.
- Memory: working and session memory hold the current conversation; episodic, semantic and procedural memory hold what the fleet has learned; long-term recall lives in the vector index, short-lived tiers in a cache capped at 24 hours, and sensitive fields are redacted before any memory write.
- Models: Llama 3.1 8B (FP8) is the primary model, Llama 3.2 3B the specialist model and BGE-M3 the embedding model, all served locally and reached through one LLM gateway.
- Portability: names describe function, so the same map holds whichever implementation sits behind a service.

## 3. Integration Architecture

```text
  Configuration sources            Controlled rollout               Running SAOS™
 +--------------------------+     +---------------------------+    +------------------------------+
 | Site deployment values   |--+  | Versioned configuration   |    | One agent namespace:         |
 | namespace, replicas,     |  +->| repository, reviewed      |    |  coordinator, 14 specialists |
 | memory limits, models    |  |  | changes                   |    |  and the runtime             |
 +--------------------------+  |  +-------------+-------------+    | Agent images pinned by digest|
 | Agent roster, workflows  |--+                v                  | Agents always on, registered |
 | provider list, routing   |  |  +---------------------------+    |  with the provider registry  |
 | rules, scenarios         |  |  | Validation                |    | Tenant id on every delegation|
 +--------------------------+  |  | dependency check, rendered|    |  and memory record           |
 | Prompts, instructions    |--+  | values, digests verified  |    | Memory: long-term recall in  |
 | versioned; optimized and |     +-------------+-------------+    |  the vector index, cache     |
 | scored in MF ML Dev      |                   v                  |  capped at 24 h              |
 +--------------------------+     +---------------------------+    | Models: local inference      |
 | Secrets                  |     | Packaged rollout          |--->|  behind the LLM gateway      |
 | held in the secrets      |     | one platform package;     |    | Notifications start once a   |
 | manager, referenced only |     | agents as providers       |    |  provider is configured      |
 +--------------------------+     +---------------------------+    | Applied by rolling update    |
              |------------------- secret references only -------->|                              |
                                                                   +------------------------------+
```

Deployment profiles (same configuration model at every size):

| Deployment profile | Shape                                                                       |
|:-------------------|:----------------------------------------------------------------------------|
| Pilot              | one cluster, all agents, one replica each, always on                        |

- Source: site values, the agent roster, routing rules, workflows and scenarios, and the agent instructions are kept as versioned definitions in a repository, so every change is reviewed.
- Workflows: named delegation chains and the scenarios that trigger them are configuration files read at start, so a new chain needs no code change.
- Validation: a dependency check runs before deployment; the platform package renders its values, and every agent image is checked against its pinned digest before it is started.
- Rollout: the platform package installs the runtime and registers each agent as a provider; an agent can be held back from start (as Texting and Phone Call are until a notification provider is configured) without changing the roster.
- Secrets: credentials are held in the secrets manager and passed as references.
- Tenant identifier: it travels with every request, delegation and memory record, and notification recipients are resolved per tenant.
- Cloud use needs the general license.
- Sizing: workload dependent; Metrologia can advise.

## 4. License Information

<!-- BEGIN COMMON LICENSE SECTION -->

This Syntrixia® product is available under the free Metrologia License to Use. In short (the license text controls):

- Eligibility: 100 to 3000 employees, counted together with all affiliates.
- On-premises only: run it on hardware you own and control at your own sites; no public cloud or third-party hosting.
- Internal use only: no resale, sublicensing, hosting for others or providing it as a service.
- No disclosure: no code or other artifact may be shown to anyone without Metrologia's prior written consent.
- Modifications: you may modify it for your own use and must share your modifications with Metrologia.
- Everything else: the general license governs all other use, including consulting and support.

Full terms and how to apply:

- [METROLOGIA-FREE-LICENSE.md](licenses/METROLOGIA-FREE-LICENSE.md)
- [METROLOGIA-LICENSE.md](licenses/METROLOGIA-LICENSE.md)
- [LICENSE-REQUEST.md](licenses/LICENSE-REQUEST.md)
- [Apply for the FREE License to Use](https://www.metrologia.io/apply_license.html)
- [Contact sales](https://www.metrologia.io/contact_sale.html)

<!-- END COMMON LICENSE SECTION -->
