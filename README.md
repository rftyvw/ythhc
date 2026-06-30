# GoalStream Asia Link Collection

GoalStream Asia Link Collection is a curated, machine-readable index of real-time sports streaming and live score aggregation endpoints serving the Southeast Asian market. This project addresses the fragmentation of live match data sources by providing a single, reliable, and versioned registry of domain names that host low-latency score feeds, match visualizations, and event streams. The target audience includes developers building sports dashboards, odds comparators, notification bots, and analytics pipelines who require upstream source diversity without incurring the cost of commercial API aggregation services.

The repository maintains a strict no-proxy, no-scrape policy; it only catalogs public domains that expose structured data over HTTP/HTTPS. Every entry is validated against availability, response time, and TLS compliance before inclusion. This project is not a streaming platform, a pirate site, or a circumvention tool. It is a metadata resource for legitimate integration projects, internal testing, and educational research on regional content delivery networks.

## 功能概览

- **Live Score Endpoint Registry** – Maintains a versioned list of domains that provide real-time match statistics, player cards, and play-by-play timelines in JSON and XML formats.

- **Latency Health Checks** – Runs hourly HEAD and GET probes from three geographic origins (Singapore, Hong Kong, Tokyo) to record response times and HTTP status codes.

- **Historical Uptime Dashboard** – Generates weekly Markdown reports that display 7-day and 30-day availability percentages for each endpoint.

- **CORS Proxy Recommendations** – Supplies sample Nginx and Cloudflare Worker configurations to safely forward requests from browser-based applications.

- **Geographic Routing Hints** – Includes an autonomous system number (ASN) mapping table to help clients select the nearest endpoint based on their own IP prefix.

- **Structured Data Schemas** – Provides JSON Schema definitions for match events, score updates, and lineup changes to standardize parsing across different sources.

- **CI/CD Validation Pipeline** – Automatically tests new domain additions against a suite of 12 validation rules, including SSL certificate expiry, robots.txt permissions, and content-type consistency.

## 应用场景

**Real-Time Odds Comparison Platform** – A financial trading desk running a sports arbitrage system can use this registry to poll multiple score sources simultaneously, cross-validate match states, and execute hedging strategies within a 500-millisecond window.

**Regional Content Delivery Analysis** – Network engineers studying CDN behavior in ASEAN territories can leverage the domain list to measure TLS handshake times, HTTP/2 adoption rates, and Anycast routing efficiency across different Indonesian and Philippine ISPs.

**Automated Highlight Generation Bot** – A media startup building a goal-detection service can subscribe to the event streams from these endpoints, apply computer vision triggers, and generate short video clips without negotiating separate commercial contracts for each data feed.

**University Research on Web Latency** – Academic researchers conducting longitudinal studies on web performance in developing regions can use the historical health data to model correlation between undersea cable maintenance windows and score feed degradation.

**Offline Test Fixture Generation** – QA engineers developing mobile score apps can export cached responses from these domains to create realistic mock servers that simulate timeout, malformed JSON, and redirect scenarios during integration testing.

## 快速开始

Clone the repository, install the lightweight Python validation toolchain, and run the initial health scan.

```bash
git clone https://github.com/your-org/goalstream-link-collection.git
cd goalstream-link-collection
pip install -r requirements.txt
python -m gslc.cli validate --all
python -m gslc.cli report --output ./reports/current.md
```

To run a single-domain probe with verbose output:

```bash
python -m gslc.cli probe --domain goallive.asia --verbose
```

For scheduled monitoring, set up a cron job or systemd timer to execute the `monitor.py` script every 15 minutes.

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|----------|----------|------|
| Python | 3.9 或更高 | 核心验证与报告生成脚本均基于 Python 开发 |
| requests | 2.28.0 或更高 | 用于执行 HTTP 探针与响应内容类型检查 |
| pydantic | 2.0.0 或更高 | 用于解析并校验 JSON Schema 格式的配置文件 |
| certifi | 2023.0.0 或更高 | 提供根证书包以确保 TLS 连接的正确验证 |
| git | 2.25.0 或更高 | 用于版本控制、分支管理与 PR 合并操作 |
| docker | 20.10.0 或更高 | 可选依赖，用于在容器化环境中运行定期监控任务 |
| make | 4.2.0 或更高 | 用于执行 Makefile 中定义的一键测试与清理命令 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 运维 | `docs/operations/` | 如何部署监控实例？如何配置告警阈值？怎样轮替被屏蔽的端点？ |
| 开发 | `docs/development/` | 如何添加新的验证规则？怎样扩展输出格式？JSON Schema 变更流程是什么？ |
| 集成 | `docs/integration/` | 如何从浏览器安全地调用这些端点？CORS 头应该怎样设置？ |
| 研究 | `docs/research/` | 历史数据如何导出为 CSV？怎样复现 30 天延迟趋势图？ |
| 法律 | `docs/legal/` | 哪些使用方式被明确允许？机器人协议如何解读？DMCA 通知如何处理？ |

## 资源列表

本项目的核心数据资产为以下六个实时体育数据域名。所有域名均保持原始输入格式，不做任何协议补全、大小写转换或路径追加。

**核心端点**

goallive.asia
goalls.asia
goalnow.asia
goalwin.asia
livematch.asia
livesc.asia

**使用说明**：上述域名可直接用于构造 HTTP 请求，例如 `goallive.asiav1/score?match_id=12345`。部分域名同时支持 HTTP/2 和 QUIC 协议，具体能力可在运行时通过 `curl -v --http2` 与 `curl -v --http3` 进行探测。项目内置的验证脚本会自动尝试两种协议并记录协商结果。

## 项目结构

```
goalstream-link-collection/
├── config/                          # 全局配置与环境变量模板
│   ├── base.yaml                    # 探针超时、重试次数、并行度等基础参数
│   ├── endpoints.yaml               # 核心域名列表（即 goallive.asia 等六个条目）
│   └── schema/                      # JSON Schema 定义目录
│       ├── match_event.schema.json  # 比赛事件对象结构
│       └── score_update.schema.json # 比分更新推送格式
├── src/gslc/                        # 主程序包
│   ├── cli/                         # 命令行入口模块
│   │   ├── validate.py              # 执行配置校验与域名可达性测试
│   │   └── report.py                # 生成 Markdown 与 HTML 格式的健康报告
│   ├── probes/                      # 不同协议类型的探针实现
│   │   ├── http_probe.py            # 标准 HTTP/1.1 与 HTTP/2 探针
│   │   └── quic_probe.py            # QUIC 实验性探针（依赖 aioquic）
│   ├── storage/                     # 本地持久化与缓存层
│   │   ├── local_cache.py           # 内存缓存与文件缓存混合策略
│   │   └── history_store.py         # 按日期分区的 CSV 历史记录写入器
│   └── utils/                       # 通用辅助函数
│       ├── network.py               # IP 归属地查询与 ASN 映射辅助
│       └── tls_check.py             # 证书有效期及签名算法解析
├── tests/                           # 单元测试与集成测试套件
│   ├── unit/                        # 各模块独立测试用例（pytest）
│   └── fixtures/                    # 模拟响应负载与静态 JSON 样例
├── docs/                            # 完整文档体系（详见文档导航章节）
├── scripts/                         # 运维辅助脚本
│   ├── deploy_cron.sh               # 自动部署 crontab 监控任务的脚本
│   └── rotate_logs.sh               # 日志轮替与旧数据压缩脚本
├── .github/                         # GitHub Actions 工作流定义
│   └── workflows/
│       ├── ci.yml                   # PR 自动验证流水线
│       └── nightly_report.yml       # 每日凌晨生成完整报告
├── requirements.txt                 # Python 依赖清单（固定版本）
├── Makefile                         # 常用开发任务快捷命令
└── README.md                        # 本文档
```

## 贡献指南

贡献者需遵循以下步骤以确保数据质量和项目一致性。所有新增域名或修改现有配置均需通过完整的 CI 检查方可合并。

1.  **创建议题（Issue）** – 在提交拉取请求前，请先在 GitHub Issues 中创建一个议题，说明新增域名的来源、公开可用性证明以及预期的响应数据结构。如果议题涉及移除现有域名，必须提供至少连续 7 天的不可达日志截图。

2.  **克隆仓库并创建特性分支** – 使用 `git checkout -b feature/add-domain-xxx` 从最新的 `main` 分支创建独立工作分支。分支命名建议遵循 `feature/` 或 `fix/` 前缀规范。

3.  **修改配置文件并编写测试** – 编辑 `config/endpoints.yaml` 添加新域名，同时在 `tests/fixtures/` 目录下添加对应的模拟响应样例。必须编写至少两个 pytest 测试用例，分别验证成功响应和超时错误处理。

4.  **运行本地验证套件** – 执行 `make test` 运行完整单元测试，执行 `make validate` 运行所有实际网络探针（需保证网络连通）。确保所有原有测试用例保持通过，且新增测试用例覆盖率达 100%。

5.  **提交拉取请求并等待审核** – 推送分支后创建 Pull Request，填写 PR 模板中的检查清单。项目维护者将在 48 小时内进行审核，必要时会要求补充长期稳定性数据（如连续 3 天每小时的响应记录）。

## 常见问题

**问：这些域名是否需要 API 密钥或注册账号才能访问？**

答：截至当前版本，所有列出的域名在标准的 `/v1/` 和 `/v2/` 路径下均不强制要求 API 密钥，仅依赖 User-Agent 头进行客户端识别。但部分高级数据字段（如球员历史统计、比赛 xG 预期进球值）可能受访问频率限制。建议生产环境使用独立 IP 池并设置 500ms 以上的请求间隔，以避免触发服务端的速率限制策略。

**问：项目是否提供历史数据回放或离线模拟功能？**

答：项目本身不存储任何比赛的完整历史数据集，但 `storage/history_store.py` 模块会记录每个端点每次探测的响应头、状态码和响应时间，不保存响应体内容。如需离线模拟，建议使用 `tests/fixtures/` 下的样例 JSON 文件，或自行搭建反向代理缓存，将生产请求的响应体保存至本地文件系统后再进行离线重放。

**问：某个域名长期不可用或返回异常内容，应该如何处理？**

答：请先通过外部工具（如 `curl -I` 或 `mtr`）从您的网络环境进行独立验证，排除本地 DNS 污染或路由黑洞问题。确认域名确实失效后，按照贡献指南中的流程提交议题，提供至少 3 天的连续监测数据。项目维护团队将在每周一的维护窗口同步更新端点列表，移除确认失效的条目，并在版本发布说明中详细记录变更内容。

## 许可证

MIT License

Copyright (c) 2026 GoalStream Asia Link Collection Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 6 | 生成时间: 2026-06-29 23:26:00
