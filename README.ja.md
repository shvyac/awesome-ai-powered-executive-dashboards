# Awesome AI-Powered Executive Dashboards（日本語）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English README](README.md)

**AIを活用したエグゼクティブ向けダッシュボード**、BIコパイロット、意思決定インテリジェンス、オープンソース分析基盤、KPIフレームワーク、関連ツールの厳選リストです。経営・FP&A・ピープルアナリティクス・データチーム向けに、ガバナンスされた指標と実務で使えるインサイトを重視しています（デモだけの製品は避けます）。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [AI BIプラットフォーム・コパイロット](#ai-biプラットフォームコパイロット)
- [オープンソースのダッシュボード・分析](#オープンソースのダッシュボード分析)
- [メトリクス層・セマンティックモデル](#メトリクス層セマンティックモデル)
- [人的資本の可視化（ピープルアナリティクス）](#人的資本の可視化ピープルアナリティクス)
- [不正・異常検知](#不正異常検知)
- [プロセスインテリジェンス・デジタルツイン](#プロセスインテリジェンスデジタルツイン)
- [業績予測・経営計画（FP&A）](#業績予測経営計画fpa)
- [KPIフレームワーク・意思決定インテリジェンス](#kpiフレームワーク意思決定インテリジェンス)
- [参考記事・調査レポート](#参考記事調査レポート)
- [コントリビューション](#コントリビューション)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

---

## AI BIプラットフォーム・コパイロット

自然言語Q&A、生成AIによるレポート支援、メトリクスのプッシュ型ダイジェスト、ガバナンスされたモデルに根ざしたエージェント型インサイトを備えたエンタープライズBI。

- [Microsoft Power BI Copilot（英語）](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) - Power BI / Fabric向け生成AI。データとの対話、レポート要約、ナラティブビジュアル、DAX支援など（容量と管理者設定が必要）。
- [Tableau Pulse（英語）](https://www.tableau.com/products/tableau-pulse) - ガバナンスされたメトリクス層上のパーソナライズされたAIインサイトとダイジェスト（Slack・メール・Teams・モバイル）。Tableau Cloudに含まれる。
- [Tableau Next（英語）](https://www.tableau.com/products/tableau-next) - Salesforce の API ファーストなエージェント型分析。Data 360 を統合データ層とし、Tableau Semantics、Tableau Agent、Tableau Next MCP（任意のAIエージェント向けヘッドレス分析）、Slack・ワークフロー連携を備える。単体または Tableau+ バンドルで提供。
- [ThoughtSpot Spotter（英語）](https://www.thoughtspot.com/product/agents/spotter) - 検索／エージェント先行型分析（「AI Analyst」）。自然言語の質問を検証可能なセマンティック層クエリにマッピング。SpotterModel・SpotterViz・SpotterCode などの Spotter エージェント群の一つ。
- [Looker Conversational Analytics（Gemini）（英語）](https://docs.cloud.google.com/looker/docs/conversational-analytics-overview) - LookMLセマンティックモデルに根ざした自然言語探索で、一貫した指標回答を返す。
- [Qlik Answers（英語）](https://www.qlik.com/us/products/qlik-answers) - Qlik分析（および非構造化ナレッジベース）向けエージェント型アシスタント。説明可能性と引用付き。
- [Databricks AI/BI（Genie Agents / Genie One）（英語）](https://docs.databricks.com/aws/en/ai-bi/) - AI/BIダッシュボード、ドメイン特化の Genie Agents（旧 AI/BI Genie スペース。エージェントモード、ベンチマーク、Slack／Teams 向けAPI）、ビジネスユーザー向けの入口となる Genie One。いずれも Unity Catalog セマンティクスとガバナンスされたレイクハウスデータ上で動作。
- [Snowflake CoWork（英語）](https://www.snowflake.com/en/product/snowflake-cowork/) - 旧 Snowflake Intelligence。ガバナンスされたデータへの質問、ディープリサーチ、MCP 経由での業務ツール上のアクションを行うエンタープライズ向けワークエージェント。
- [Amazon Quick（英語）](https://aws.amazon.com/quick/) - AWS の業務向けAIアシスタント（旧 Amazon QuickSight / Quick Suite）。BIダッシュボード・可視化に加え、企業データ上のリサーチ、ビジネスインサイト、自動化エージェントを提供。
- [Sigma（英語）](https://www.sigmacomputing.com/product/agents) - クラウドDWH直結のBI。自然言語で作る Sigma Agents が各ユーザーの権限内でライブデータに基づいて処理・書き戻しを行い、スケジュール実行・REST API・Sigma MCP サーバー経由（Claude／ChatGPT）でも動作。Sigma Assistant と AI Toolkit も備える。
- [Omni Analytics（英語）](https://omni.co/) - ガバナンスされたセマンティックレイヤーとAI支援クエリを組み合わせたモダンBI。
- [Domo（英語）](https://www.domo.com/) - リアルタイム統合とAI機能を備えたクラウドBI／ダッシュボード。2026年9月に Progress Software による Domo の AI・データプラットフォーム事業の買収が完了し、同社製品群の一部に。
- [Zoho Analytics（Ask Zia）（英語）](https://www.zoho.com/analytics/) - 中小規模向けBI。自然言語質問と自動インサイト。

---

## オープンソースのダッシュボード・分析

セルフホスト可能なダッシュボード／分析ツール。公式ドキュメントやプロジェクトサイトを優先。

- [Apache Superset（英語）](https://superset.apache.org/) ![](https://shvyac.github.io/b/apache/superset.svg) - Apache-2.0の探索・ダッシュボード基盤（SQL Lab、40種以上の可視化、セマンティックデータセット）。AIエージェント向けの[MCPサーバー](https://superset.apache.org/admin-docs/configuration/mcp-server)を内蔵。（[GitHub](https://github.com/apache/superset)）
- [Metabase（英語）](https://www.metabase.com/) ![](https://shvyac.github.io/b/metabase/metabase.svg) - 使いやすいオープンソースBI。ダッシュボード、アラート、埋め込み、AIクエリ（Metabot）。セルフホスト／Cloud。（[GitHub](https://github.com/metabase/metabase)）
- [Lightdash（英語）](https://www.lightdash.com/) ![](https://shvyac.github.io/b/lightdash/lightdash.svg) - dbtネイティブのエージェント型BI。Git・CLI・MCP経由でガバナンスされた指標とダッシュボードを出荷。（[GitHub](https://github.com/lightdash/lightdash)）
- [Evidence（英語）](https://evidence.dev/) ![](https://shvyac.github.io/b/evidence-dev/evidence.svg) - SQL＋Markdownのコードファースト報告。静的で共有しやすいデータアプリを生成。オープンソースのフレームワークに加え、ホスト型の Evidence Studio もあり。（[GitHub](https://github.com/evidence-dev/evidence)）
- [Grafana（英語）](https://grafana.com/oss/grafana/) ![](https://shvyac.github.io/b/grafana/grafana.svg) - オープンなオブザーバビリティ／ダッシュボード。リアルタイム運用・IoTの経営ビューにも。Grafana Labs 公式の MCP サーバー [mcp-grafana](https://github.com/grafana/mcp-grafana) ![](https://shvyac.github.io/b/grafana/mcp-grafana.svg) により、AIエージェントからダッシュボードの検索・更新、Prometheus／Loki などのデータソースへの問い合わせ、アラート・インシデント・OnCall の操作が可能。（[GitHub](https://github.com/grafana/grafana)）
- [Redash（英語）](https://redash.io/) ![](https://shvyac.github.io/b/getredash/redash.svg) - SQLから可視化・ダッシュボード共有（コミュニティ維持系譜）。（[GitHub](https://github.com/getredash/redash)）
- [ClickHouse Agentic Data Stack（英語）](https://clickhouse.com/ai) ![](https://shvyac.github.io/b/ClickHouse/agentic-data-stack.svg) - データと対話する分析をセルフホストできるオープンソース構成。ClickHouse＋ClickHouse MCP サーバー＋LibreChat（フロントエンド）＋Langfuse（トレース・評価）を Docker Compose で一括導入。（[GitHub](https://github.com/ClickHouse/agentic-data-stack)）
- [Wren AI（英語）](https://getwren.ai/) ![](https://shvyac.github.io/b/Canner/WrenAI.svg) - オープンソースの GenBI／Text-to-SQL エージェント。セマンティックなコンテキスト層（MDL）を介して自然言語の質問をガバナンスされた SQL・チャート・ダッシュボードに変換。20以上のデータソースに対応し、AIエージェント向けに MCP もサポート。Wren Engine は本体リポジトリに統合（2026年5月）され、従来のチャット型アプリは「Wren GenBI Classic」（legacy ブランチ、新機能なし）となった。（[GitHub](https://github.com/Canner/WrenAI)）
- [Rill（英語）](https://www.rilldata.com/) ![](https://shvyac.github.io/b/rilldata/rill.svg) - DuckDB／ClickHouse 上で動く高速なコードファーストBI。メトリクスビュー、キャンバス型ダッシュボード、定期レポート・アラートに加え、AIチャットと MCP サーバーでエージェント型分析にも対応。（[GitHub](https://github.com/rilldata/rill)）
- [Vizro（英語）](https://vizro.readthedocs.io/en/stable/) ![](https://shvyac.github.io/b/mckinsey/vizro.svg) - McKinsey 発のオープンソース（Apache-2.0）ローコード・ダッシュボードツールキット。Python・YAML・JSON の設定から KPI カード付きの本番品質ダッシュボードを構築でき、Vizro-AI と Vizro-MCP（[ドキュメント](https://vizro.readthedocs.io/projects/vizro-mcp/en/latest/)）で LLM からダッシュボードやチャートを生成。2026年10月に 1.0 をリリース。（[GitHub](https://github.com/mckinsey/vizro)）

---

## メトリクス層・セマンティックモデル

エグゼクティブ向けAIコパイロットの信頼性は、ガバナンスされた指標定義にかかっている。一度定義し、どこからでも同じ数字を問い合わせる。

- [dbt Semantic Layer / MetricFlow（英語）](https://docs.getdbt.com/docs/build/about-metricflow) ![](https://shvyac.github.io/b/dbt-labs/metricflow.svg) - YAMLでメトリクスを定義。MetricFlowが一貫したSQLを生成。2025年12月に Apache 2.0 でオープンソース化。（[GitHub](https://github.com/dbt-labs/metricflow)）
- [Apache Ossie（incubating）（英語）](https://ossie.apache.org/) ![](https://shvyac.github.io/b/apache/ossie.svg) - BI・AI・データ基盤間でセマンティックモデル（メトリクス・ディメンション・リレーション）を交換するベンダー中立の仕様。旧 Open Semantic Interchange（OSI）で、Snowflake・Databricks・dbt Labs・Salesforce などが参加。（[GitHub](https://github.com/apache/ossie)）
- [LookML（英語）](https://docs.cloud.google.com/looker/docs/what-is-lookml) - Lookerのモデリング言語。Conversational Analyticsの正本となるディメンション／メジャー／Explore。
- [Microsoft Power BI セマンティックモデル（英語）](https://learn.microsoft.com/en-us/power-bi/connect-data/service-datasets-understand) - Copilotとレポートが共有するセマンティックモデル（AI向けデータ準備の公式ガイドあり）。
- [Cube（英語）](https://cube.dev/) ![](https://shvyac.github.io/b/cube-js/cube.svg) - アプリやAIエージェント埋め込み向けのヘッドレス・セマンティック層／メトリクスAPI。（[GitHub](https://github.com/cube-js/cube)）
- [Malloy（英語）](https://www.malloydata.dev/) ![](https://shvyac.github.io/b/malloydata/malloy.svg) - データの関係とメトリクスを記述するオープンソースのセマンティックモデリング／クエリ言語（Looker 共同創業者の Lloyd Tabb が開発）。[Publisher](https://github.com/malloydata/publisher) ![](https://shvyac.github.io/b/malloydata/publisher.svg) は Malloy モデルを API と MCP サーバーとして公開し、AIエージェントがガバナンスされた定義でクエリできる。（[GitHub](https://github.com/malloydata/malloy)）
- [Boring Semantic Layer（英語）](https://github.com/boringdata/boring-semantic-layer) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/boringdata/boring-semantic-layer.svg) - Ibis ベースの軽量なオープンソース（MIT）Python セマンティック層。ディメンションとメジャーを一度定義すれば任意のバックエンドに問い合わせでき、MCP サーバー経由で AI エージェントにも公開できる。
- [ktx（英語）](https://github.com/Kaelio/ktx) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Kaelio/ktx.svg) - データ分析エージェント向けのオープンソースの実行可能なコンテキスト層。Claude Code や Codex などの AI エージェントが、自社固有の定義・結合・メモリを踏まえて分析用データベースを正確に問い合わせられる（MCP 対応）。

---

## 人的資本の可視化（ピープルアナリティクス）

人材・組織・離職リスクなどを経営ダッシュボードに載せるための基盤。

- [Visier（英語）](https://www.visier.com/) - AI支援のワークフォースインサイトと人材計画を備えたピープルアナリティクス（Visier Workforce AI）。
- [Workday（英語）](https://www.workday.com/) - クラウドHCM。予測分析を統合した人事・組織データ基盤。
- [ChartHop（英語）](https://www.charthop.com/) - 組織図、人員計画、ワークフォースアナリティクス。
- [Lattice（英語）](https://lattice.com/) - パフォーマンス・エンゲージメントなど、リーダー向けスコアカードに載りやすい人事データ。

---

## 不正・異常検知

取引・行動・本人確認などからリスクシグナルを抽出し、経営・統制ダッシュボードに供給する仕組み。

- [Fraud.net（英語）](https://www.fraud.net/) - 取引・アカウント横断のリアルタイム不正／リスク検知AI。
- [Sumsub Anomaly Detection（英語）](https://docs.sumsub.com/docs/ai-powered-anomaly-detection) - 本人確認フロー向けのAI異常検知。
- [Feedzai（英語）](https://www.feedzai.com/) - 金融犯罪・不正リスク向けエンタープライズAI（銀行・決済）。
- [Glassbox（英語）](https://www.glassbox.com/) - デジタル体験分析と異常検知（Anodotのビジネス監視技術を統合）。

---

## プロセスインテリジェンス・デジタルツイン

業務プロセスの可視化・シミュレーションにより、運用KPIが動いた「なぜ」を説明する。

- [Celonis（英語）](https://www.celonis.com/) - プロセスマイニング／プロセスインテリジェンス。ボトルネック発見と自動化の機会抽出。
- [iGrafx Process360 Live（英語）](https://www.igrafx.com/) - 業務プロセスのデジタルツイン構築・BPM・シミュレーション。
- [Simio（英語）](https://www.simio.com/) - 離散事象シミュレーションとデジタルシャドウ型の運用モデル。
- [AVEVA Digital Twin（英語）](https://www.aveva.com/en/solutions/digital-transformation/digital-twin/) - エンジニアリング・オペレーション・業績データを統合する産業向けデジタルツイン（AVEVA は Schneider Electric グループ傘下）。
- [Skan AI（英語）](https://www.skan.ai/) - デスクトップ／システム活動からのプロセス発見・インテリジェンス（タスクマイニング系）。

---

## 業績予測・経営計画（FP&A）

ボード／経営ダッシュボードを裏打ちする計画・予測・シナリオツール。

- [Anaplan（英語）](https://www.anaplan.com/) - ML支援の予測とシナリオ最適化を備えたコネクテッドプランニング。
- [Adaptive from Workday（英語）](https://www.workday.com/en-us/products/adaptive-planning/overview.html) - AI支援の予測とWhat-ifを統合したクラウドFP&A／経営管理（EPM）。旧称 Workday Adaptive Planning。
- [Vena（英語）](https://www.venasolutions.com/) - ExcelネイティブのAI活用FP&A。
- [IBM Planning Analytics（英語）](https://www.ibm.com/products/planning-analytics) - TM1ベースの計画分析とAI予測。
- [Pigment（英語）](https://www.pigment.com/) - 財務・オペレーションのシナリオに使われるモダンな事業計画プラットフォーム。

---

## KPIフレームワーク・意思決定インテリジェンス

ベンダーUIに依存せず、経営が実際に使う5〜12指標の選び方・構造化。

- [Balanced Scorecard Institute（英語）](https://balancedscorecard.org/) - 戦略マップ／BSCによる財務・非財務KPIのバランス設計。
- [OKRリソース（Google re:Work）（英語）](https://rework.withgoogle.com/intl/en/guides/set-goals-with-okrs/) - 成果目標（OKR）と継続監視KPIの併用ガイド（re:Workのガイドはアーカイブ扱いだが閲覧可）。
- [ClearPoint — Executive dashboard examples（英語）](https://www.clearpointstrategy.com/blog/executive-dashboard-examples) - 少数指標・オーナー・目標・トレンド・意思決定コンテキストの実践パターン。
- [Decision Intelligence Platforms（Gartner Peer Insights）（英語）](https://www.gartner.com/reviews/market/decision-intelligence-platforms) - 意思決定インテリジェンス基盤の市場定義（意思決定のモデリング・実行・ガバナンス）とユーザーレビュー。

---

## 参考記事・調査レポート

耐久性のある入門・公式説明を優先（単発プレスよりエバーグリーンなガイド）。

- [What Are AI Dashboards? — ThoughtSpot（英語）](https://www.thoughtspot.com/data-trends/dashboard/ai-dashboard) - 静的レポートとAIダッシュボードのエンタープライズ向け概観。
- [Copilot for Power BI overview — Microsoft Learn（英語）](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-introduction) - Power BI Copilotの機能と要件の公式解説。
- [Tableau Pulse 製品ページ（英語）](https://www.tableau.com/products/tableau-pulse) - Pulseの公式機能（メトリクス、ダイジェスト、Enhanced Q&A）。
- [PwC AI predictions（英語）](https://www.pwc.com/us/en/tech-effect/ai-analytics/ai-predictions.html) - 経営文脈に使える年次の企業AI展望。
- [How to Use AI for Financial Forecasting — NetSuite（英語）](https://www.netsuite.com/portal/resource/articles/financial-management/financial-forecast-ai.shtml) - FP&A向けAI予測の入門。
- [How Digital Twins Are Changing Operational Efficiency — Skan AI（英語）](https://www.skan.ai/blogs/how-digital-twins-are-changing-operational-efficiency) - 運用ダッシュボード向けのプロセス／ツイン視点。

---

## コントリビューション

コントリビューション歓迎です。リソース追加、リンク切れ修正、カテゴリ提案はプルリクエストでどうぞ。

**公式／ドキュメントの耐久性のある URL**、短い説明、実際に出荷されている製品を優先してください。デモだけの製品やアフィリエイト専用ページは避けます。製品名はそのまま。オープンソースや言語・地域は分かるように書くと親切です。可能なら `README.md` と `README.ja.md` の両方を更新してください。

## ライセンス

[Apache License 2.0](LICENSE)

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
