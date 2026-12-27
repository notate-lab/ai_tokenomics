# AI Tokenomics Analyzer

**AI Usage Economics, FinOps & Inference Infrastructure Simulator**

[日本語](#日本語) | [English](#english)

AI Tokenomics Analyzer is a browser-based analytical dashboard for examining the economics of enterprise AI usage. It connects AI expenditure, token consumption, optimization scenarios, productivity indicators, and inference infrastructure costs in one interactive environment.

The analyzer is intended for what-if analysis and economic understanding. It does not assume that API usage, GPU rental, or GPU ownership is always the best option. Instead, users can change workload and cost assumptions and examine how the preferred option changes as demand, token efficiency, throughput, utilization, and infrastructure prices change.

**Version:** v0  
**Application:** `v0/AI Tokenomics Analyzer.html`  
**Execution:** Open the HTML file directly in a modern browser. No application server or build step is required.

---

# 日本語

## 1. 概要

AI Tokenomics Analyzerは、企業におけるAI利用の経済性を分析するための、ブラウザベースのFinOps・推論インフラ分析ツールである。

生成AIやAIエージェントの利用が拡大すると、ユーザー数、エージェント数、タスク数の増加に伴って推論需要とトークン消費量が増加する。一方、タスク当たりのトークン消費量の削減、キャッシュ利用、モデルの振り分け、GPUスループットや稼働率の改善によって、需要の増加がそのまま費用の増加につながるとは限らない。

本ツールは、AI利用の拡大と推論需要の増加を前提に、トークン効率・推論効率・インフラ調達方式・生産性を関連付けて分析する。AI利用料を集計するだけでなく、**どのような条件で費用が増減し、どの調達方式が経済的に有利になるのか**を検討することを目的とする。

分析対象は、主に次の要素である。

- **AI利用量：** 月間トークン数、モデル別利用量、エージェント数、タスク数
- **トークン効率：** 入力・出力・キャッシュ利用、プロンプトやコンテキストの削減施策
- **推論効率：** GPU当たりの処理量、平均稼働率、電力、GPU実行時間の構成
- **インフラ経済性：** 外部API、GPU賃借、自社GPU保有の月額費用と投資回収
- **業務上の価値：** 成功タスク数、削減時間、成功タスク当たりの費用

## 2. 画面構成と主な機能

### 2.1 経営・経理（Finance）

AI関連費用の月次予算、実績、年度着地を確認する画面である。

- 年度予算と月次成長率を設定し、月次支出の推移を試算
- 月次予算と実績・見込み・予測の比較
- 年度着地予測と年度予算との差異の表示
- 削減施策を適用した場合の着地額の試算
- 月次支出のファンチャートと累計支出のステップチャート
- 実績と予測の誤差に関する指標の表示
- 費用科目別の支出構成の表示
- 月次請求実績の貼り付けとCSV出力

月次実績を入力すると、入力済みの月は実績として扱われ、残りの月は直近実績と設定成長率を使って予測される。予測区間は、入力された実績から計算した誤差のばらつきを使う簡易的な推定である。高度な時系列予測モデルや季節性モデルを実装したものではない。

初期状態の月次実績・費用構成はデモ用の仮データである。実際の請求額を入力して置き換えて使用する。

### 2.2 配賦（Allocation）

AI関連費用を部門や利用目的などの配賦先に対応付けて確認する画面である。

- 費用科目から配賦先への費用フローをサンキー図で表示
- 配賦先ごとの費用、予算、差異の表示
- 利用ログを取り込んだ場合のプロジェクト・作業ディレクトリ等による費用集計

ログを取り込んでいない場合は、配賦先・責任者・費用・予算にデモ用の仮データを表示する。ログから集計した値も、ログ内のプロジェクト情報等を配賦先の代用として扱うものであり、正式な組織マスターや会計システムと連携した配賦処理ではない。

### 2.3 施策と実績（Actions & Results）

AI利用コストを削減するための施策を並べ、想定削減額や導入条件を比較する画面である。

現行のサンプル施策は次のとおり。

- プロンプトプレフィックスの固定化
- 会話履歴の圧縮
- RAG検索で取得する不要チャンクの削減
- 重複検索のキャッシュ
- データベースレプリカの縮小
- GPU台数の調整
- 小型モデルへのリクエスト振り分け

施策ごとに、対象費用、削減率、確度、導入工数、遅延への影響、品質リスクを表示する。確度の下限を設定し、対象施策を選択して削減額を試算できる。複数施策を選んだ場合は、同じ費用に対する削減を順番に適用することで、単純加算による重複計上を抑える。

**重要：** 現在の削減率・確度・工数等はコード内に設定されたデモ用の固定値であり、実測値や自動最適化の結果ではない。施策の実行、プロンプト圧縮、キャッシュ生成、モデルルーティング等をこの画面が実際に行うわけではない。

モデル置き換え試算では、取り込んだログ等からモデル別のトークン量を集計し、置き換え先の入力・キャッシュ読取・キャッシュ書込・出力単価とトークン量の増減倍率を入力して費用差を試算する。モデル間の回答品質、精度、レイテンシ、機能の同等性は検証しない。

### 2.4 調達判断（Make or Buy）

外部AI API、GPU賃借、自社GPU保有という3つの推論インフラ調達方式を、同じ月間処理需要の前提で比較する。

**API利用**
- 月間トークン数と、入出力の平均単価から月額費用を試算する。

**GPU賃借**
- GPU当たりの処理量と平均稼働率から必要GPU数を推計する。
- GPU時間単価と運用人件費から月額費用を試算する。
- 電力費は賃借料に含まれる前提として扱う。

**GPU所有**
- 必要GPU数、購入費、償却年数、設置・保守費、消費電力、PUE、電力単価、運用人件費から月額費用を試算する。
- GPU購入費は償却年数に応じて月額換算する。
- API利用との費用差をもとに、初期投資、NPV、IRR、単純回収期間を試算する。

また、エージェント数、エージェント当たりの月間タスク数、タスク当たりのトークン数から月間トークン需要を推計し、その値を調達比較に使用できる。ピーク時の同時稼働数を入力すると、同時稼働時の処理量の目安も表示する。

調達比較の主な入力値は次のとおり。

| 入力項目 | 意味 |
|---|---|
| 月間トークン数 | 月間の推論処理量。単位は百万トークン |
| API単価 | 入出力を平均化した100万トークン当たりの単価 |
| GPU当たり処理量 | GPU 1基当たりのトークン処理速度 |
| 平均稼働率 | GPUの平均稼働率 |
| GPU賃借料 | GPU 1基・1時間当たりの賃借単価 |
| GPU購入額 | サーバー込みのGPU 1基当たりの購入額 |
| 償却年数 | GPU購入費を月額換算する期間 |
| 消費電力 | GPU 1基当たりのサーバー込み電力 |
| PUE | IT機器電力に対する施設全体の電力比 |
| 電力単価 | 1 kWh当たりの電力費 |
| 設置・保守費 | GPU 1基当たりの月額費用 |
| 運用人件費 | インフラ運用に必要な月額人件費 |

GPU必要数は、月間処理量を「GPU当たり処理速度 × 1か月の時間 × 平均稼働率」で割り、整数に切り上げる簡易モデルである。現行モデルでは、ピーク時の需要変動、冗長構成、障害時の余力、ネットワークやストレージのボトルネック、モデルのメモリ要件、バッチング、並列化方式等を詳細には扱わない。

損益分岐点グラフは、月間トークン需要を変化させたときに最安となる方式がどこで入れ替わるかを示す。結果は入力された単価・処理量・稼働率等の仮定に依存する。

### 2.5 分析（Analysis）

調達方式の投資評価と、費用・生産性の関係を確認する画面である。

- API利用とGPU所有の比較に基づく初期投資額
- 割引率を反映した正味現在価値（NPV）
- 内部収益率（IRR）
- 単純投資回収期間
- 割引後累積キャッシュフロー
- 成功タスク数と費用の前月差を、数量要因・単価要因に分解
- 月次費用と成功タスク数の回帰分析
- 固定費の推定、1タスク当たりの限界費用、決定係数、費用弾力性
- 回帰直線と平均推定値の信頼区間の可視化

投資評価は、API利用費用とGPU所有時の運用費用との差を年間キャッシュフローとして単純化して扱う。現行実装は税引前の簡易試算であり、税金、運転資本、残存価値、資金調達費用、設備更新、段階的な需要成長などを網羅する企業価値評価モデルではない。

回帰分析は、月次の成功タスク数と費用を用いた単回帰を基本とする。データ数が少ない場合や、成功タスク数に変化がない場合は分析を表示しない。時系列のトレンドや交絡要因を除去した因果推論ではないため、回帰係数を施策の因果効果と解釈してはならない。

### 2.6 技術詳細（Technical）

AI利用ログとGPUメトリクスを取り込み、トークン消費・モデル別費用・GPU状態を確認する画面である。

**AI利用ログ**
- Claude Code
- Claude Cowork
- OpenAI Codex
- GitHub Copilot

JSONまたはJSONLファイルを複数選択して読み込む。読み取れる使用量情報がある場合は、入力、キャッシュ読取、キャッシュ書込、出力のトークン数を集計し、モデル別単価を適用して費用を試算する。使用量情報が存在しないログでは、テキスト長等からトークン数を推定する場合がある。ログ形式やバージョンによって読み取り可能な項目は異なるため、実際のログで確認する必要がある。

未登録モデルについては、入力・キャッシュ読取・キャッシュ書込・出力の単価を設定できる。金額は設定した為替レートを使って円換算する。

ログから確認できる主な項目は次のとおり。

- 取り込んだログの件数と期間
- モデル別のトークン消費と推定費用
- キャッシュ読取率
- キャッシュ利用改善の仮定に基づく費用差
- 同一ツール呼出の集計

キャッシュ改善額は、現在のキャッシュ率と仮定した目標キャッシュ率を比較する試算であり、キャッシュの実装や実際のヒット率改善を保証するものではない。

**GPUメトリクス**
- NVIDIA DCGM ExporterのPrometheus形式
- vLLMのPrometheusメトリクス
- NVIDIA nvidia-smiのCSV出力

GPUメトリクスはファイル選択またはテキスト貼り付けで読み込める。対応するメトリクスが含まれている場合、GPU使用率、メモリ使用量、電力等を表示する。vLLMのプレフィックスキャッシュ関連メトリクスが含まれている場合は、キャッシュ命中率も算出する。

定期取得URLを利用する場合は、ローカルに保存したHTMLを開き、取得先がブラウザからのアクセスを許可するCORS設定になっている必要がある。取得は一定間隔で行うが、メトリクスの保存・長期時系列管理・監視アラート機能を提供するものではない。

**GPU実行内訳**
- TP（Tensor Parallelism）
- PP（Pipeline Parallelism）
- DP（Data Parallelism）
- Hybrid

各方式について、計算、通信、同期待ち、仕事なしの時間構成を比較する。ここで表示する比率はコード内に定義された説明用の固定値であり、インポートしたGPUメトリクスから実測した内訳ではない。非計算時間の費用も、仮定したGPU費用を時間比率で配分した参考値である。実際のカーネル実行時間や通信時間をプロファイリングする機能ではない。

## 3. 基本的な計算の考え方

### 3.1 AI利用量とトークン需要

エージェント数から月間トークン需要を求める場合、基本的な関係は次のとおりである。

**月間トークン数 = エージェント数 × 1体当たり月間タスク数 × 1タスク当たりトークン数**

実際の需要は、入力・出力の比率、キャッシュ利用率、タスクの複雑さ、再試行、並列実行などによって変わる。本ツールの需要入力は、それらを個別にモデル化する前の総量ベースの近似である。

### 3.2 API費用

API費用は、月間トークン数と入力・出力等の単価に基づいて算出する。調達比較画面のAPI単価は入出力を平均化した単価であり、モデルごとの入力・出力・キャッシュ単価を個別に反映するログ分析の費用計算とは前提が異なる。

### 3.3 GPU処理能力と必要台数

GPUの月間処理可能量は、GPU当たりの処理速度、月間稼働時間、平均稼働率から概算する。平均稼働率を高く置くほど必要GPU数は少なくなるが、実運用ではピーク需要や応答時間のSLOを満たすための余力が必要となる。

### 3.4 GPU所有の月額費用

GPU所有の月額費用は、概ね次の要素から構成する。

**月額費用 = 減価償却費 + 設置・保守費 + 電力費 + 運用人件費**

電力費は、GPU・サーバーの消費電力、PUE、月間稼働時間、電力単価から推計する。

### 3.5 経済価値と費用削減の区別

AIによって作業時間が短縮された場合、その時間に時間単価を掛けて経済価値を試算できる。ただし、削減時間の価値は必ずしも現金支出の削減ではない。人員配置の変更、残業削減、外注費削減、処理件数の増加など、実際の経済効果が確認できるまでは、費用削減額と生産性価値を区別して扱う必要がある。

## 4. 利用方法

1. リポジトリ内の `v0/AI Tokenomics Analyzer.html` をダウンロードする。
2. ダウンロードしたHTMLファイルを、最新のChrome、Edge、Firefox等のブラウザで開く。
3. 画面右上のボタンで日本語・英語を切り替える。
4. 為替レート、年度予算、成長率、API単価、GPU処理能力、稼働率等の前提値を実際の環境に合わせて変更する。
5. 経理実績、AI利用ログ、GPUメトリクス、生産性データを必要に応じて読み込む。
6. 施策の適用条件や調達前提を変更し、費用・処理能力・投資評価の変化を確認する。

アプリケーションは単一HTMLファイルを中心に構成され、基本的な分析はブラウザ内で行う。ログファイルはブラウザ上で読み込んで処理する設計であり、アプリケーション独自のサーバーへアップロードする仕組みは設けていない。ただし、利用するブラウザ環境や拡張機能等を含む端末全体のセキュリティは別途管理する必要がある。

## 5. 入力データ

### 5.1 月次請求実績

「経営・経理」画面の入力欄に、4月から順番に1行につき1か月分の金額を円で入力する。

例：

    10400000
    11100000
    10900000
    11800000

入力した月の実績が予測値に置き換わる。入力のない月は設定した成長率に基づく予測となる。

### 5.2 生産性実績

「調達判断」画面の生産性入力欄に、4月から1行につき次の3項目をカンマ区切りで入力する。

    エージェント数,成功タスク数,削減時間
    8,9000,700
    10,12500,950
    12,15000,1200

費用は「経営・経理」画面の月次実績と対応付けて分析する。入力行数と月次実績の対応関係に注意すること。

### 5.3 AI利用ログ

JSONまたはJSONL形式のログファイルを選択する。複数ファイルを同時に読み込める。対応するフィールドやログ構造はツール・バージョンによって異なるため、実データを使った検証が必要である。

### 5.4 GPUメトリクス

Prometheus形式のテキスト、または nvidia-smi のCSV出力を読み込む。CSVは、少なくともGPU番号、GPU使用率、メモリ使用量、メモリ総量、電力の各列を含む形式を想定する。

## 6. 制約・注意事項

本ツールはv0の分析・シミュレーション環境であり、実運用のFinOps基盤、GPU監視基盤、会計システム、性能プロファイラを置き換えるものではない。

- 初期表示の費用、予算、単価、施策削減率、確度、GPU構成比、生産性データ等にはデモ用の仮値が含まれる。
- 予測は設定成長率と過去実績の誤差に基づく簡易計算であり、季節性や事業イベントを考慮した予測ではない。
- 費用科目の構成比やログ未取込時の配賦先は仮データである。
- 施策の削減率・確度・工数は固定値であり、実際の改善結果を示すものではない。
- モデル置き換え試算は単価とトークン量に基づく費用比較であり、品質・精度・安全性・応答時間の同等性を検証しない。
- GPU必要数の推計は平均処理能力を前提とする簡易モデルであり、ピーク需要、冗長性、障害対応、SLO、メモリ容量、通信性能等を十分に考慮しない。
- GPU賃借とGPU所有の費用項目は簡略化されている。契約条件、最低利用期間、ネットワーク、ストレージ、税金、資金調達費用等は別途評価が必要である。
- NPV・IRR・回収期間は簡易的な税引前試算であり、正式な投資審査や会計上の評価を代替しない。
- 生産性の時間価値は現金削減額ではない。実際の費用削減と区別する必要がある。
- GPU実行内訳のTP・PP・DP・Hybridの比率は固定のサンプル値であり、実測プロファイルではない。
- ログの形式やバージョンによって、トークン数・モデル名・キャッシュ情報等を正しく取得できない場合がある。取得できない使用量を文字数等から推定する場合、その値は実測トークン数ではない。
- GPUメトリクスの定期取得には、ローカルでのHTML実行と取得先のCORS許可が必要である。
- 分析結果は入力値と仮定に依存する。経営判断や設備投資判断に利用する場合は、実測データ、実際の契約単価、負荷試験、品質評価で再検証すること。

## 7. v0の位置付け

v0は、AI利用量の増加と推論コストの関係を一つの画面で検討するための初期版である。特に、トークン消費の最適化だけでなく、GPU処理効率と調達方式の選択を同じ経済性の枠組みで考えることに重点を置く。

今後の拡張では、実測ログ・メトリクスの対応範囲拡大、需要変動とピーク負荷のモデル化、GPU性能プロファイルとの連携、モデル品質を含めたルーティング評価、施策の実測効果の追跡などが重要となる。

---

# English

## 1. Overview

AI Tokenomics Analyzer is a browser-based FinOps and inference-infrastructure analysis tool for examining the economics of enterprise AI usage.

As generative AI and AI agents are adopted more widely, the number of users, agents, and tasks can increase inference demand and token consumption. However, total expenditure does not have to grow at the same rate as usage. Prompt and context optimization, caching, model routing, higher inference throughput, and improved GPU utilization can reduce the resources required per task.

The analyzer brings these factors into one interactive environment. It is designed to explore **how AI usage growth, token efficiency, inference efficiency, infrastructure choices, and productivity interact economically**. It does not assume that external APIs, rented GPUs, or owned GPUs are universally preferable.

The main dimensions are:

- **AI workload:** monthly tokens, model usage, agent count, and task volume
- **Token efficiency:** input/output tokens, cache usage, and potential optimization actions
- **Inference efficiency:** throughput per GPU, average utilization, power, and execution-time composition
- **Infrastructure economics:** external APIs, GPU rental, GPU ownership, and investment payback
- **Business value:** successful tasks, time saved, and cost per successful task

## 2. Dashboard sections

### 2.1 Finance

Examines monthly AI expenditure, budget, actuals, and full-year estimates.

- Set an annual budget and monthly growth assumption.
- Compare monthly budget with actual, estimated, and forecast expenditure.
- View full-year expenditure and variance to budget.
- Estimate expenditure after selected optimization actions.
- View monthly fan charts and cumulative step charts.
- Review error indicators derived from available actuals.
- Inspect expenditure by account category.
- Paste monthly billed amounts and copy the resulting table as CSV.

Months with supplied actuals are treated as actuals. Remaining months are projected from the latest actual and the configured growth rate. Forecast ranges are simplified estimates based on the dispersion of observed errors; they are not generated by a full time-series or seasonal forecasting model.

Initial monthly actuals and account composition are illustrative placeholders and should be replaced with real billed amounts.

### 2.2 Allocation

Visualizes how AI expenditure is distributed across units or usage destinations.

- Sankey view from expenditure categories to allocation destinations
- Cost, budget, and variance by destination
- Cost aggregation from imported log project or working-directory information

Without imported logs, the view uses illustrative destinations, owners, costs, and budgets. When logs are imported, project-related fields are used as a proxy for allocation destinations. This is not an integration with an authoritative organization directory or accounting allocation system.

### 2.3 Actions & Results

Compares potential AI cost-optimization actions and their assumed implementation characteristics.

The current sample actions include:

- Stabilizing prompt prefixes
- Compressing conversation history
- Removing unnecessary RAG chunks
- Caching duplicate searches
- Reducing database replicas
- Right-sizing GPU count
- Routing requests to smaller models

Each action displays an affected cost category, assumed savings rate, confidence, implementation effort, latency impact, and quality risk. Users can set a minimum confidence threshold and select actions to estimate savings. When multiple actions affect the same cost category, savings are applied sequentially to reduce simple double counting.

**Important:** Savings rates, confidence values, effort estimates, and other action attributes are fixed demonstration values in the current implementation. The dashboard does not execute prompt compression, cache creation, model routing, or infrastructure changes.

The model-swap estimator calculates a cost difference using token volumes and target input, cache-read, cache-write, and output prices, with an optional token-volume multiplier. It does not validate answer quality, accuracy, latency, or functional equivalence between models.

### 2.4 Make or Buy

Compares three inference procurement strategies under a common monthly workload assumption.

**External API**
- Estimates monthly expenditure from token volume and an average input/output price.

**GPU rental**
- Estimates required GPU count from throughput and average utilization.
- Calculates monthly rental charges and operations staffing cost.
- Assumes electricity is included in the rental price.

**GPU ownership**
- Estimates monthly depreciation, hosting and maintenance, electricity, and operations staffing.
- Converts GPU acquisition cost into a monthly depreciation amount over the configured useful life.
- Estimates initial investment, NPV, IRR, and simple payback relative to API usage.

The workload can also be estimated from active agents, monthly tasks per agent, and tokens per task. Peak concurrency can be entered to display an indicative throughput allocation per concurrent agent.

Key assumptions include monthly tokens, API price, throughput per GPU, average utilization, rental price per GPU-hour, purchase cost, depreciation period, power draw, PUE, electricity price, hosting and maintenance, and operations staffing.

GPU count is a simplified estimate based on monthly workload divided by throughput per GPU over the available monthly hours and the assumed average utilization, rounded up to a whole GPU. The current model does not fully account for peak-load variation, redundancy, failure headroom, latency SLOs, network or storage bottlenecks, model memory requirements, batching, or parallelism strategy.

The break-even chart shows where the least expensive procurement option changes as monthly token demand varies. Its results depend on the supplied assumptions.

### 2.5 Analysis

Examines investment economics and the relationship between expenditure and productivity.

- Initial investment for GPU ownership relative to API usage
- Net present value (NPV) using a configured discount rate
- Internal rate of return (IRR)
- Simple payback period
- Discounted cumulative cash flow
- Decomposition of month-over-month cost changes into volume and unit-cost effects
- Regression of monthly expenditure against successful task volume
- Estimated fixed cost, marginal cost per task, R-squared, and cost elasticity
- Regression line and confidence interval for the estimated mean

The investment calculation simplifies the difference between API expenditure and GPU-owned operating cost into an annual cash flow. It is a pre-tax estimate, not a comprehensive corporate valuation model. Taxes, working capital, residual value, financing costs, equipment refresh, and staged workload growth are not fully modeled.

The regression is a simple analysis of monthly cost and successful task volume. It is suppressed when there are too few observations or insufficient variation in task volume. It does not remove time trends or confounding variables and must not be interpreted as causal evidence of an optimization action's effect.

### 2.6 Technical

Imports AI usage logs and GPU metrics to inspect token consumption, model-level cost estimates, and GPU status.

**AI usage logs**
- Claude Code
- Claude Cowork
- OpenAI Codex
- GitHub Copilot

Multiple JSON or JSONL files can be selected. When usage fields are recognized, the analyzer aggregates input, cache-read, cache-write, and output tokens and applies configurable model prices. If usage fields are absent, token counts may be estimated from text length. Supported fields vary by tool and log version, so real-world files should be tested before relying on the results.

Default prices can be configured for unlisted models. Amounts are converted to yen using the configured exchange rate.

The log view includes imported record counts, estimated cost by model, cache-read rate, an illustrative cache-improvement estimate, and counts of repeated tool calls. The cache-improvement figure is a what-if calculation using an assumed target cache rate; it does not implement caching or guarantee a higher hit rate.

**GPU metrics**
- NVIDIA DCGM Exporter Prometheus text
- vLLM Prometheus metrics
- NVIDIA nvidia-smi CSV output

Metrics can be loaded from a file or pasted as text. When supported fields are present, the dashboard displays GPU utilization, memory usage, and power. It also calculates prefix-cache hit rate when the relevant vLLM metrics are available.

URL polling requires the HTML file to be opened locally and the metrics endpoint to allow browser access through CORS. Polling is periodic, but the application does not provide persistent metric storage, long-term time-series management, or monitoring alerts.

**GPU execution breakdown**

The dashboard provides illustrative comparisons for:

- TP (Tensor Parallelism)
- PP (Pipeline Parallelism)
- DP (Data Parallelism)
- Hybrid

Each profile divides execution time into compute, communication, synchronization wait, and no-work categories. These ratios are fixed sample values in the source code; they are not measured from imported GPU metrics. The estimated non-compute cost is a reference allocation of an assumed GPU expense by those time shares. This is not a GPU kernel profiler or a measurement of actual communication and synchronization time.

## 3. Calculation concepts

### 3.1 Workload and token demand

When demand is derived from agent activity, the basic relationship is:

**Monthly tokens = Active agents × Monthly tasks per agent × Tokens per task**

Actual demand also depends on input/output mix, cache usage, task complexity, retries, and parallel execution. The current workload input is a total-volume approximation rather than a detailed model of these factors.

### 3.2 API expenditure

API expenditure is estimated from monthly token volume and an average price. This average-price assumption in the procurement comparison differs from the log-analysis calculation, which can apply separate input, cache-read, cache-write, and output prices by model.

### 3.3 GPU capacity and sizing

Monthly GPU capacity is approximated from throughput per GPU, available monthly hours, and average utilization. A higher assumed utilization reduces the estimated GPU count, but real deployments need additional capacity for peaks, failures, and response-time objectives.

### 3.4 Monthly cost of owned GPUs

The simplified monthly cost of owned infrastructure consists of:

**Monthly cost = Depreciation + Hosting and maintenance + Electricity + Operations staffing**

Electricity is estimated from server power, PUE, monthly operating hours, and the electricity price.

### 3.5 Economic value versus cash savings

Time saved through AI can be assigned an indicative economic value by multiplying saved hours by an hourly labor rate. This value is not automatically a reduction in cash expenditure. Until it results in lower staffing or overtime costs, reduced outsourcing, or measurable additional output, productivity value should be distinguished from realized cost savings.

## 4. Getting started

1. Download `v0/AI Tokenomics Analyzer.html` from the repository.
2. Open the downloaded file in a modern browser such as Chrome, Edge, or Firefox.
3. Switch between Japanese and English using the button at the top right.
4. Replace exchange rate, budget, growth, API price, GPU throughput, utilization, and other assumptions with values relevant to the target environment.
5. Import billed actuals, AI usage logs, GPU metrics, or productivity data as needed.
6. Change action selections and procurement assumptions to examine their effects on cost, capacity, and investment metrics.

The application is centered on a single HTML file, and its core analysis runs in the browser. Log files are read and processed in the browser; the application does not provide its own server-side log upload service. Users remain responsible for the security of the browser environment and endpoint from which metrics are retrieved.

## 5. Input data

### 5.1 Monthly billed actuals

In the Finance section, enter one monthly amount in yen per line, starting with April.

Example:

    10400000
    11100000
    10900000
    11800000

Entered months replace the corresponding forecast values. Months without actuals are projected using the configured growth rate.

### 5.2 Productivity actuals

In the productivity input in Make or Buy, enter three comma-separated values per line, starting with April:

    agents,successful_tasks,hours_saved
    8,9000,700
    10,12500,950
    12,15000,1200

Costs are matched with monthly actuals from the Finance section. Ensure that the number and order of rows correspond to the intended months.

### 5.3 AI usage logs

Select one or more JSON or JSONL files. Recognized fields depend on the source tool and log version; validate the parser against representative real logs before using the resulting figures for decisions.

### 5.4 GPU metrics

Load Prometheus text or nvidia-smi CSV output. The CSV parser expects at least GPU index, GPU utilization, memory used, total memory, and power columns.

## 6. Limitations and important notes

This is a v0 analysis and simulation environment. It is not a production FinOps platform, GPU monitoring system, accounting system, or performance profiler.

- Initial expenditure, budgets, prices, action savings, confidence values, GPU profiles, and productivity data include illustrative placeholders.
- Forecasts use a configured growth rate and simplified historical error estimates; they do not model seasonality or business events.
- Account composition and allocation destinations shown without imported data are placeholders.
- Action savings rates, confidence, and effort are fixed sample values, not measured outcomes.
- Model-swap estimates compare price and token volume; they do not validate quality, accuracy, safety, or latency equivalence.
- GPU sizing is a simplified average-capacity model and does not fully account for peaks, redundancy, failure handling, SLOs, memory capacity, or network performance.
- Rental and ownership cost models are simplified. Contract terms, minimum commitments, networking, storage, taxes, and financing costs require separate evaluation.
- NPV, IRR, and payback are simplified pre-tax estimates and do not replace formal investment appraisal or accounting treatment.
- The economic value of saved time is not the same as cash savings.
- TP, PP, DP, and Hybrid execution shares are fixed sample profiles, not measured traces.
- Log fields and formats vary by tool and version. If usage data cannot be read, values estimated from text length are not measured token counts.
- URL polling of GPU metrics requires local HTML execution and CORS permission from the endpoint.
- Results depend on input data and assumptions. Before using them for business or procurement decisions, validate them with measured workload data, actual contract prices, load tests, and model-quality evaluations.

## 7. Positioning of v0

Version 0 is an initial environment for exploring the relationship between AI adoption and inference economics. Its central idea is to evaluate token optimization, GPU execution efficiency, and infrastructure procurement within the same economic framework.

Potential areas for further development include broader validation of real usage-log and metrics formats, peak-load and demand-variation modeling, integration with GPU performance profiles, routing analysis that includes model quality, and tracking of realized optimization outcomes.

---

## License

See the repository's license information.
