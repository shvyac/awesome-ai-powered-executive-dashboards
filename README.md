# Awesome AI-Powered Executive Dashboards

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[日本語版はこちら / Japanese](README.ja.md)

A curated list of useful **AI-powered executive dashboards**, BI copilots, decision-intelligence platforms, open-source analytics stacks, KPI frameworks, and related tools — for leaders, FP&A, people analytics, and data teams who need governed metrics and actionable insights (not vaporware demos).

⭐ badges show live GitHub star counts (via shields.io); release badges show the date of the latest GitHub release (YYYY/MM/DD, as of the last refresh); last-commit badges show live commit activity (via shields.io).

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

- [Apache Superset](https://superset.apache.org/) ![GitHub stars](https://img.shields.io/github/stars/apache/superset?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F05%2F13-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/apache/superset?style=flat) - Apache-2.0 data exploration and dashboard platform (SQL Lab, 40+ viz types, semantic datasets) with a built-in [MCP server](https://superset.apache.org/admin-docs/configuration/mcp-server) for AI agents. ([GitHub](https://github.com/apache/superset))
- [Metabase](https://www.metabase.com/) ![GitHub stars](https://img.shields.io/github/stars/metabase/metabase?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/metabase/metabase?style=flat) - Approachable open-source BI with dashboards, alerts, embedding, and AI querying (Metabot); self-host or Cloud. ([GitHub](https://github.com/metabase/metabase))
- [Lightdash](https://www.lightdash.com/) ![GitHub stars](https://img.shields.io/github/stars/lightdash/lightdash?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F09-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/lightdash/lightdash?style=flat) - Agentic / dbt-native BI: governed metrics and dashboards shipped through Git, CLI, and MCP. ([GitHub](https://github.com/lightdash/lightdash))
- [Evidence](https://evidence.dev/) ![GitHub stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F02%2F06-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/evidence-dev/evidence?style=flat) - Code-first, SQL + Markdown reporting that builds static, shareable data apps; open-source framework plus hosted Evidence Studio. ([GitHub](https://github.com/evidence-dev/evidence))
- [Grafana](https://grafana.com/oss/grafana/) ![GitHub stars](https://img.shields.io/github/stars/grafana/grafana?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/grafana/grafana?style=flat) - Open observability and dashboarding stack; useful for real-time operational / IoT executive views. Grafana Labs also maintains the official [mcp-grafana](https://github.com/grafana/mcp-grafana) ![GitHub stars](https://img.shields.io/github/stars/grafana/mcp-grafana?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/grafana/mcp-grafana?style=flat) MCP server, letting AI agents search and update dashboards, query Prometheus / Loki and other datasources, and work with alerting, incidents, and OnCall. ([GitHub](https://github.com/grafana/grafana))
- [Redash](https://redash.io/) ![GitHub stars](https://img.shields.io/github/stars/getredash/redash?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F09%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/getredash/redash?style=flat) - SQL-to-visualization and dashboard sharing (community-maintained lineage). ([GitHub](https://github.com/getredash/redash))
- [ClickHouse Agentic Data Stack](https://clickhouse.com/ai) ![GitHub stars](https://img.shields.io/github/stars/ClickHouse/agentic-data-stack?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/ClickHouse/agentic-data-stack?style=flat) - Self-hostable open-source stack for chat-with-data analytics: ClickHouse + ClickHouse MCP server + LibreChat front end + Langfuse tracing / evaluation, deployable with Docker Compose. ([GitHub](https://github.com/ClickHouse/agentic-data-stack))
- [Wren AI](https://getwren.ai/) ![GitHub stars](https://img.shields.io/github/stars/Canner/WrenAI?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Canner/WrenAI?style=flat) - Open-source GenBI / text-to-SQL agent: natural-language questions become governed SQL, charts, and dashboards through a semantic context layer (MDL) over 20+ sources, with MCP support for AI agents; Wren Engine was merged into the main repo (May 2026) and the earlier chat-first app is now "Wren GenBI Classic" (legacy branch, no new features). ([GitHub](https://github.com/Canner/WrenAI))
- [Rill](https://www.rilldata.com/) ![GitHub stars](https://img.shields.io/github/stars/rilldata/rill?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F14-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/rilldata/rill?style=flat) - Fast, code-first BI on DuckDB / ClickHouse with metrics views, canvas dashboards, scheduled reports and alerts, plus an AI chat and MCP server for agentic analytics. ([GitHub](https://github.com/rilldata/rill))
- [Vizro](https://vizro.readthedocs.io/en/stable/) ![GitHub stars](https://img.shields.io/github/stars/mckinsey/vizro?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F24-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/mckinsey/vizro?style=flat) - McKinsey's open-source (Apache-2.0) low-code toolkit for production-quality dashboards with KPI cards, configured in Python, YAML, or JSON; Vizro-AI and Vizro-MCP ([docs](https://vizro.readthedocs.io/projects/vizro-mcp/en/latest/)) let LLMs generate dashboards and charts. Reached 1.0 in Oct 2026. ([GitHub](https://github.com/mckinsey/vizro))

---

## Metrics layers & semantic models

Governed metric definitions are what make AI copilots trustworthy for executives — define once, query everywhere.

- [dbt Semantic Layer / MetricFlow](https://docs.getdbt.com/docs/build/about-metricflow) ![GitHub stars](https://img.shields.io/github/stars/dbt-labs/metricflow?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F16-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/dbt-labs/metricflow?style=flat) - Define metrics in YAML; MetricFlow generates consistent SQL across tools and consumers. Open-sourced under Apache 2.0 (Dec 2025). ([GitHub](https://github.com/dbt-labs/metricflow))
- [Apache Ossie (incubating)](https://ossie.apache.org/) ![GitHub stars](https://img.shields.io/github/stars/apache/ossie?style=flat&label=%E2%AD%90) ![Last commit](https://img.shields.io/github/last-commit/apache/ossie?style=flat) - Vendor-neutral spec for exchanging semantic models (metrics, dimensions, relationships) across BI, AI, and data platforms; formerly Open Semantic Interchange (OSI), backed by Snowflake, Databricks, dbt Labs, Salesforce, and others. ([GitHub](https://github.com/apache/ossie))
- [LookML](https://docs.cloud.google.com/looker/docs/what-is-lookml) - Looker's modeling language: dimensions, measures, and explores as the source of truth for Conversational Analytics.
- [Microsoft Power BI semantic models](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand) - Shared models (and AI preparation guidance) that Copilot and reports query consistently.
- [Cube](https://cube.dev/) ![GitHub stars](https://img.shields.io/github/stars/cube-js/cube?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F18-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/cube-js/cube?style=flat) - Headless semantic layer / metrics API for embedding analytics in apps and AI agents. ([GitHub](https://github.com/cube-js/cube))
- [Malloy](https://www.malloydata.dev/) ![GitHub stars](https://img.shields.io/github/stars/malloydata/malloy?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F12-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/malloydata/malloy?style=flat) - Open-source semantic modeling and query language for data relationships and metrics (created by Looker co-founder Lloyd Tabb); [Publisher](https://github.com/malloydata/publisher) ![GitHub stars](https://img.shields.io/github/stars/malloydata/publisher?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F19-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/malloydata/publisher?style=flat) serves Malloy models over an API and MCP server so AI agents query governed definitions. ([GitHub](https://github.com/malloydata/malloy))
- [Boring Semantic Layer](https://github.com/boringdata/boring-semantic-layer) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/boringdata/boring-semantic-layer?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F11%2F11-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/boringdata/boring-semantic-layer?style=flat) - Lightweight open-source (MIT) Python semantic layer built on Ibis: define dimensions and measures once, query any backend, and expose them to AI agents through an MCP server.
- [ktx](https://github.com/Kaelio/ktx) ![New](https://img.shields.io/badge/-NEW-red?style=flat) ![GitHub stars](https://img.shields.io/github/stars/Kaelio/ktx?style=flat&label=%E2%AD%90) ![Release date](https://img.shields.io/badge/release-2026%2F12%2F08-blue?style=flat) ![Last commit](https://img.shields.io/github/last-commit/Kaelio/ktx?style=flat) - Open-source executable context layer for data and analytics agents: lets Claude Code, Codex, or other AI agents query analytical databases accurately with company-specific definitions, joins, and memory (MCP-compatible).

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

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-dev-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-dev-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-AI-Powered-Executive-Dashboards?style=flat&label=%F0%9F%8D%B4)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ai-tool-for-mechanical-engineering?style=flat&label=%F0%9F%8D%B4)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-audio-softwares?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-audio-softwares?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-automotive-todo-mcp?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-automotive-todo-mcp?style=flat&label=%F0%9F%8D%B4)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-azure-ai-dynamics365-security?style=flat&label=%F0%9F%8D%B4)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ballroom-dance?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ballroom-dance?style=flat&label=%F0%9F%8D%B4)
- [awesome-cad-cae](https://github.com/shvyac/awesome-cad-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cad-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cad-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-cms-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-cms-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-dashboards-visualization?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-dashboards-visualization?style=flat&label=%F0%9F%8D%B4)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-ghost-artists?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-ghost-artists?style=flat&label=%F0%9F%8D%B4)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hamradio?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hamradio?style=flat&label=%F0%9F%8D%B4)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-hpc?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-hpc?style=flat&label=%F0%9F%8D%B4)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-iso27001-isms-tools?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-iso27001-isms-tools?style=flat&label=%F0%9F%8D%B4)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-local-llm?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-local-llm?style=flat&label=%F0%9F%8D%B4)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-m5stack-arduino?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-m5stack-arduino?style=flat&label=%F0%9F%8D%B4)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-map-gis?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-map-gis?style=flat&label=%F0%9F%8D%B4)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-mcp-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-mcp-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-meshless-cae?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-meshless-cae?style=flat&label=%F0%9F%8D%B4)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-online-services?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-online-services?style=flat&label=%F0%9F%8D%B4)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-open-source-solvers?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-open-source-solvers?style=flat&label=%F0%9F%8D%B4)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-osint-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-osint-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-physical-ai-kaizen?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-physical-ai-kaizen?style=flat&label=%F0%9F%8D%B4)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-quantum?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-quantum?style=flat&label=%F0%9F%8D%B4)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-redmine-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-redmine-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-requirements-system-ai?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-requirements-system-ai?style=flat&label=%F0%9F%8D%B4)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-trading-stock?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-trading-stock?style=flat&label=%F0%9F%8D%B4)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![GitHub stars](https://img.shields.io/github/stars/shvyac/awesome-web-app-design?style=flat&label=%E2%AD%90) ![GitHub forks](https://img.shields.io/github/forks/shvyac/awesome-web-app-design?style=flat&label=%F0%9F%8D%B4)
