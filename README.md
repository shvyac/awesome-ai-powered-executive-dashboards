# Awesome AI-Powered Executive Dashboards

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **AI-powered executive dashboards**, BI copilots, decision-intelligence platforms, open-source analytics stacks, KPI frameworks, and related tools — for leaders, FP&A, people analytics, and data teams who need governed metrics and actionable insights (not vaporware demos).

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [AI BI platforms & copilots](#ai-bi-platforms--copilots)
- [Open-source dashboards & analytics](#open-source-dashboards--analytics)
- [Metrics layers & semantic models](#metrics-layers--semantic-models)
- [People analytics & HCM](#people-analytics--hcm)
- [Fraud & anomaly detection](#fraud--anomaly-detection)
- [Process intelligence & digital twins](#process-intelligence--digital-twins)
- [FP&A & enterprise planning](#fpa--enterprise-planning)
- [KPI frameworks & decision intelligence](#kpi-frameworks--decision-intelligence)
- [Reading & reports](#reading--reports)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

---

## AI BI platforms & copilots

Enterprise BI and analytics products with natural-language Q&A, generative report help, proactive metric digests, or agentic insights grounded in governed models.

- [Microsoft Power BI Copilot](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) - Generative AI in Power BI / Fabric for chat-with-data, report summaries, narrative visuals, and DAX assistance (capacity + admin enablement required).
- [Tableau Pulse](https://www.tableau.com/products/tableau-pulse) - Personalized, AI-driven metric insights and digests (Slack, email, Teams, mobile) on a governed metrics layer; included with Tableau Cloud.
- [Tableau Next](https://www.tableau.com/products/tableau-next) - Salesforce's API-first agentic analytics on Data 360, with Tableau Semantics, Tableau Agent, Tableau Next MCP (headless analytics for any AI agent), and Slack / workflow actions; standalone or in the Tableau+ bundle.
- [ThoughtSpot Spotter](https://www.thoughtspot.com/product/agents/spotter) - Search- and agent-first analytics ("AI Analyst"): natural-language questions mapped to a governed semantic layer with verifiable queries; part of the Spotter agent family (SpotterModel, SpotterViz, SpotterCode).
- [Looker Conversational Analytics (Gemini)](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) - Natural-language exploration grounded in LookML semantic models for consistent metric answers.
- [Qlik Answers](https://www.qlik.com/us/products/qlik-answers) - Agentic assistant over Qlik analytics (and unstructured knowledge bases) with explainability and citations.
- [Databricks AI/BI (Genie Agents / Genie One)](https://docs.databricks.com/aws/en/ai-bi/) - AI/BI dashboards, domain-specific Genie Agents (formerly AI/BI Genie spaces; agent mode, benchmarks, API for Slack / Teams), and Genie One as the business-user hub, all over Unity Catalog semantics and governed lakehouse data.
- [Snowflake CoWork](https://www.snowflake.com/en/product/snowflake-cowork/) - Enterprise work agent (formerly Snowflake Intelligence) for asking questions of governed data, running deep research, and acting in business tools via MCP.
- [Amazon Quick](https://aws.amazon.com/quick/) - AWS's AI assistant for work (formerly Amazon QuickSight / Quick Suite): BI dashboards and visualizations plus research, business-insight, and automation agents over enterprise data.
- [Sigma](https://www.sigmacomputing.com/product/agents) - Cloud-warehouse-native BI with Sigma Agents (built in plain language, act and write back on live data within each user's permissions; run on a schedule, via REST API, or from Claude / ChatGPT through the Sigma MCP server) plus Sigma Assistant and AI Toolkit.
- [Omni Analytics](https://omni.co/) - Modern BI with a governed semantic layer and AI-assisted querying for shared metric definitions.
- [Domo](https://www.domo.com/) - Cloud BI / dashboard platform with AI features for exploration and operational reporting; now part of Progress Software (acquisition of Domo's AI and data platform business completed Sep 2026).
- [Zoho Analytics (Ask Zia)](https://www.zoho.com/analytics/) - SME-friendly BI with natural-language asking and automated insights.

---

## Open-source dashboards & analytics

Self-hostable or open-core tools for executive and operational dashboards; prefer official docs / project sites.

- [Apache Superset](https://superset.apache.org/) ![](https://shvyac.github.io/b/apache/superset.svg) - Apache-2.0 data exploration and dashboard platform (SQL Lab, 40+ viz types, semantic datasets) with a built-in [MCP server](https://superset.apache.org/admin-docs/configuration/mcp-server) for AI agents. ([GitHub](https://github.com/apache/superset))
- [Metabase](https://www.metabase.com/) ![](https://shvyac.github.io/b/metabase/metabase.svg) - Approachable open-source BI with dashboards, alerts, embedding, and AI querying (Metabot); self-host or Cloud. ([GitHub](https://github.com/metabase/metabase))
- [Lightdash](https://www.lightdash.com/) ![](https://shvyac.github.io/b/lightdash/lightdash.svg) - Agentic / dbt-native BI: governed metrics and dashboards shipped through Git, CLI, and MCP. ([GitHub](https://github.com/lightdash/lightdash))
- [Evidence](https://evidence.dev/) ![](https://shvyac.github.io/b/evidence-dev/evidence.svg) - Code-first, SQL + Markdown reporting that builds static, shareable data apps; open-source framework plus hosted Evidence Studio. ([GitHub](https://github.com/evidence-dev/evidence))
- [Grafana](https://grafana.com/oss/grafana/) ![](https://shvyac.github.io/b/grafana/grafana.svg) - Open observability and dashboarding stack; useful for real-time operational / IoT executive views. Grafana Labs also maintains the official [mcp-grafana](https://github.com/grafana/mcp-grafana) ![](https://shvyac.github.io/b/grafana/mcp-grafana.svg) MCP server, letting AI agents search and update dashboards, query Prometheus / Loki and other datasources, and work with alerting, incidents, and OnCall. ([GitHub](https://github.com/grafana/grafana))
- [Redash](https://redash.io/) ![](https://shvyac.github.io/b/getredash/redash.svg) - SQL-to-visualization and dashboard sharing (community-maintained lineage). ([GitHub](https://github.com/getredash/redash))
- [ClickHouse Agentic Data Stack](https://clickhouse.com/ai) ![](https://shvyac.github.io/b/ClickHouse/agentic-data-stack.svg) - Self-hostable open-source stack for chat-with-data analytics: ClickHouse + ClickHouse MCP server + LibreChat front end + Langfuse tracing / evaluation, deployable with Docker Compose. ([GitHub](https://github.com/ClickHouse/agentic-data-stack))
- [Wren AI](https://getwren.ai/) ![](https://shvyac.github.io/b/Canner/WrenAI.svg) - Open-source GenBI / text-to-SQL agent: natural-language questions become governed SQL, charts, and dashboards through a semantic context layer (MDL) over 20+ sources, with MCP support for AI agents; Wren Engine was merged into the main repo (May 2026) and the earlier chat-first app is now "Wren GenBI Classic" (legacy branch, no new features). ([GitHub](https://github.com/Canner/WrenAI))
- [Rill](https://www.rilldata.com/) ![](https://shvyac.github.io/b/rilldata/rill.svg) - Fast, code-first BI on DuckDB / ClickHouse with metrics views, canvas dashboards, scheduled reports and alerts, plus an AI chat and MCP server for agentic analytics. ([GitHub](https://github.com/rilldata/rill))
- [Vizro](https://vizro.readthedocs.io/en/stable/) ![](https://shvyac.github.io/b/mckinsey/vizro.svg) - McKinsey's open-source (Apache-2.0) low-code toolkit for production-quality dashboards with KPI cards, configured in Python, YAML, or JSON; Vizro-AI and Vizro-MCP ([docs](https://vizro.readthedocs.io/projects/vizro-mcp/en/latest/)) let LLMs generate dashboards and charts. Reached 1.0 in Oct 2026. ([GitHub](https://github.com/mckinsey/vizro))

---

## Metrics layers & semantic models

Governed metric definitions are what make AI copilots trustworthy for executives — define once, query everywhere.

- [dbt Semantic Layer / MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow) ![](https://shvyac.github.io/b/dbt-labs/metricflow.svg) - Define metrics in YAML; MetricFlow generates consistent SQL across tools and consumers. Open-sourced under Apache 2.0 (Dec 2025). ([GitHub](https://github.com/dbt-labs/metricflow))
- [Apache Ossie (incubating)](https://ossie.apache.org/) ![](https://shvyac.github.io/b/apache/ossie.svg) - Vendor-neutral spec for exchanging semantic models (metrics, dimensions, relationships) across BI, AI, and data platforms; formerly Open Semantic Interchange (OSI), backed by Snowflake, Databricks, dbt Labs, Salesforce, and others. ([GitHub](https://github.com/apache/ossie))
- [LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml) - Looker's modeling language: dimensions, measures, and explores as the source of truth for Conversational Analytics.
- [Microsoft Power BI semantic models](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand) - Shared models (and AI preparation guidance) that Copilot and reports query consistently.
- [Cube](https://cube.dev/) ![](https://shvyac.github.io/b/cube-js/cube.svg) - Headless semantic layer / metrics API for embedding analytics in apps and AI agents. ([GitHub](https://github.com/cube-js/cube))
- [Malloy](https://www.malloydata.dev/) ![](https://shvyac.github.io/b/malloydata/malloy.svg) - Open-source semantic modeling and query language for data relationships and metrics (created by Looker co-founder Lloyd Tabb); [Publisher](https://github.com/malloydata/publisher) ![](https://shvyac.github.io/b/malloydata/publisher.svg) serves Malloy models over an API and MCP server so AI agents query governed definitions. ([GitHub](https://github.com/malloydata/malloy))
- [Boring Semantic Layer](https://github.com/boringdata/boring-semantic-layer) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/boringdata/boring-semantic-layer.svg) - Lightweight open-source (MIT) Python semantic layer built on Ibis: define dimensions and measures once, query any backend, and expose them to AI agents through an MCP server.
- [ktx](https://github.com/Kaelio/ktx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Kaelio/ktx.svg) - Open-source executable context layer for data and analytics agents: lets Claude Code, Codex, or other AI agents query analytical databases accurately with company-specific definitions, joins, and memory (MCP-compatible).

---

## People analytics & HCM

Workforce metrics, org design, and people risk as executive dashboard inputs.

- [Visier](https://www.visier.com/) - People analytics platform (Visier Workforce AI) with AI-assisted workforce insights and planning.
- [Workday](https://www.workday.com/) - Cloud HCM with embedded analytics and predictive people insights.
- [ChartHop](https://www.charthop.com/) - Org charts, headcount planning, and workforce analytics for people leaders.
- [Lattice](https://lattice.com/) - Performance, engagement, and people data often rolled into leadership scorecards.

---

## Fraud & anomaly detection

ML / AI systems that feed risk and integrity signals into executive and control dashboards.

- [Fraud.net](https://www.fraud.net/) - AI platform for real-time fraud and risk detection across transactions and accounts.
- [Sumsub Anomaly Detection](https://docs.sumsub.com/docs/ai-powered-anomaly-detection) - Identity / KYC-oriented AI anomaly detection in verification flows.
- [Feedzai](https://www.feedzai.com/) - Enterprise AI for financial crime and fraud risk scoring (banking / payments).
- [Glassbox](https://www.glassbox.com/) - Digital experience analytics with anomaly detection (acquired Anodot's business monitoring tech).

---

## Process intelligence & digital twins

Process mining, simulation, and twin-style views that explain *why* operational KPIs moved.

- [Celonis](https://www.celonis.com/) - Process mining / process intelligence platform for discovering bottlenecks and automation opportunities.
- [iGrafx Process360 Live](https://www.igrafx.com/) - Process digital twin and BPM platform for modeling, simulation, and continuous improvement.
- [Simio](https://www.simio.com/) - Discrete-event simulation and digital-shadow style operational models.
- [AVEVA Digital Twin](https://www.aveva.com/en/solutions/digital-transformation/digital-twin/) - Industrial digital twin integrating engineering, operations, and performance data (AVEVA is part of Schneider Electric).
- [Skan AI](https://www.skan.ai/) - Process discovery / intelligence from desktop and system activity (task mining lineage).

---

## FP&A & enterprise planning

Planning, forecasting, and scenario tools that back board and executive financial dashboards.

- [Anaplan](https://www.anaplan.com/) - Connected planning platform with ML-assisted forecasting and scenario modeling.
- [Adaptive from Workday](https://www.workday.com/en-us/products/adaptive-planning/overview.html) - Cloud FP&A / enterprise performance management with AI-assisted forecasting and what-if planning (formerly Workday Adaptive Planning).
- [Vena](https://www.venasolutions.com/) - Excel-native FP&A with AI-assisted planning workflows.
- [IBM Planning Analytics](https://www.ibm.com/products/planning-analytics) - TM1-based planning and AI forecasting for enterprise FP&A.
- [Pigment](https://www.pigment.com/) - Modern business planning platform used for finance and operational scenarios.

---

## KPI frameworks & decision intelligence

How to choose and structure the 5–12 metrics executives actually use — independent of any vendor UI.

- [Balanced Scorecard Institute](https://balancedscorecard.org/) - Classic strategy-map / BSC methodology for balanced financial and non-financial KPIs.
- [OKR resources (WhatMatters / Google re:Work)](https://rework.withgoogle.com/intl/en/guides/set-goals-with-okrs/) - Practical OKR guidance for pairing outcome goals with ongoing KPI monitoring (re:Work guide is archived but still available).
- [ClearPoint — Executive dashboard examples](https://www.clearpointstrategy.com/blog/executive-dashboard-examples) - Practical patterns: few metrics, each with owner, target, trend, and decision context.
- [Decision Intelligence Platforms (Gartner Peer Insights)](https://www.gartner.com/reviews/market/decision-intelligence-platforms) - Gartner's market definition (decision modeling, execution, governance) and peer reviews of decision-intelligence platforms.

---

## Reading & reports

Durable primers and vendor/docs explainers (prefer evergreen guides over one-off press).

- [What Are AI Dashboards? — ThoughtSpot](https://www.thoughtspot.com/data-trends/dashboard/ai-dashboard) - Enterprise-oriented overview of AI dashboards vs. static reporting.
- [Copilot for Power BI overview — Microsoft Learn](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) - Official capability and requirement notes for Power BI Copilot.
- [Tableau Pulse product page](https://www.tableau.com/products/tableau-pulse) - Official Pulse capabilities (metrics, digests, Enhanced Q&A).
- [PwC AI predictions](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html) - Annual enterprise AI outlook useful for leadership context.
- [How to Use AI for Financial Forecasting — NetSuite](https://www.netsuite.com/portal/resource/articles/financial-management/financial-forecast-ai.shtml) - FP&A-oriented AI forecasting primer.
- [How Digital Twins Are Changing Operational Efficiency — Skan AI](https://www.skan.ai/blogs/how-digital-twins-are-changing-operational-efficiency) - Process / twin angle for operational dashboards.

---

## Contributing

Contributions welcome — open a pull request to add a resource, fix a broken link, or suggest a category.

Prefer **durable official / docs URLs**, short blurbs, and products that are shipping. Avoid vaporware and affiliate-only landing pages. Keep product names; mark open-source or language/region when helpful. Update both `README.md` and `README.ja.md` when you can.

## License

[Apache License 2.0](LICENSE)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
