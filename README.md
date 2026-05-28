# EdgeList - 结构化技术导航与资源聚合站

EdgeList 是一个面向技术调研、行业信息采集与开源项目发现的结构化导航工具。本项目不提供搜索或爬虫功能，而是通过人工筛选与维护，将高质量外部资源按主题分类、标注并组织为可复用的 YAML 数据格式，便于开发者、分析师与技术决策者快速构建自己的信息看板。目标用户包括需要跟踪特定行业动态的技术负责人、进行竞品分析的产品经理，以及希望批量发现优质技术站点的开源贡献者。

EdgeList 解决的核心问题是信息过载与低效书签管理。传统浏览器书签缺乏结构化与可脚本化能力，而 EdgeList 将资源以机器可读形式存储，并提供 CLI 工具进行校验、过滤与导出（JSON/CSV/HTML）。项目本身不托管任何外部内容，仅提供指向原始资源的稳定链接集合与描述元数据。

## 功能概览

- **资源目录生成器**：根据用户维护的 YAML 数据文件自动生成静态 HTML 导航页，支持按标签、语言、许可证过滤。
- **链接健康检查**：内置基于 HTTP 状态码的批量链接可用性检测，输出失效链接报告，支持自定义超时与重试次数。
- **字段校验与标准化**：强制要求每个资源条目包含 name, url, category, tags, last_checked 字段，防止数据缺失。
- **多格式导出**：将结构化资源列表导出为 CSV（用于 Excel 分析）、JSON（用于 API 集成）或 HTML（用于内部文档站点）。
- **增量更新钩子**：通过 Git 提交钩子触发自动校验，确保每次新增或修改 URL 时执行格式与可达性检查。
- **标签聚类统计**：分析所有资源条目标签频率，生成热门标签云数据（JSON 格式），供前端可视化库消费。
- **离线快照记录**：为每个 URL 记录最后检查时间、响应码、响应体前 512 字节的哈希值，用于变更检测。
- **国际化字段预留**：支持多语言标题与描述的字段结构，便于未来扩展为多语言导航系统。

## 应用场景

1. **行业技术雷达构建**：技术团队可使用 EdgeList 维护一个私有技术雷达（如“容器编排工具”“前端框架”），定期运行健康检查自动发现失效或迁移的文档地址，减少人工核对成本。
2. **开源项目发现与筛选**：开源贡献者通过 EdgeList 汇集大量按领域分类的项目官网（例如“低代码引擎”“嵌入式数据库”），配合标签聚类快速定位特定技术栈的新兴项目。
3. **竞品信息中心建立**：产品经理将竞品官网、招聘页面、投资者关系页等集中管理，利用导出功能定期生成 CSV 报告分发至分析团队，避免信息散落在个人书签中。

## 快速开始

```bash
# 克隆项目仓库
git clone https://github.com/edgelist/edgelist-core.git
cd edgelist-core

# 安装依赖（需要 Node.js 18+ 与 npm 9+）
npm install

# 运行初始校验（示例数据集包含 20 个预置资源）
npm run validate:all

# 生成静态导航站点（输出至 dist/ 目录）
npm run build

# 启动本地预览服务器（默认监听 8080 端口）
npm run serve
```

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Node.js | 18.17.0 或更高 | 运行时环境，用于执行 CLI 工具与校验脚本 |
| npm | 9.0.0 或更高 | 包管理器，用于安装项目依赖 |
| Git | 2.30.0 或更高 | 版本控制，用于克隆仓库与提交钩子 |
| 网络访问 | 可访问公网 HTTP/HTTPS | 链接健康检查需要向外发送请求 |
| 磁盘空间 | 至少 50 MB | 用于存储代码、依赖与生成输出文件 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | docs/user/data-format.md | 如何编写自定义资源 YAML 文件？字段含义与示例是什么？ |
| 用户指南 | docs/user/export-formats.md | 支持哪些导出格式？如何批量导出并过滤特定标签？ |
| 开发者指南 | docs/dev/cli-reference.md | 所有 CLI 命令的完整参数列表与使用场景？ |
| 开发者指南 | docs/dev/hooks-setup.md | 如何安装 Git 提交钩子实现自动校验？支持哪些钩子事件？ |

## 资源列表

按类别分组的外部资源（原始链接严格按提供形式输出）：

行业信息与参考站点

https://www.zaidaward.com
https://www.tangaloomahouse.com

技术服务与企业门户

https://www.gzzhly.com
https://www.rsxzs.com
https://www.jiayingqiye.com
https://www.3h800.com

## 项目结构

```
edgelist-core/
├── bin/                         # CLI 入口脚本
│   ├── cli.js                   # 命令解析器（校验/导出/构建）
│   └── health-check.js          # 链接检查核心逻辑
├── src/                         # 主要源码目录
│   ├── parsers/                 # YAML 与 CSV 解析模块
│   │   ├── yaml-loader.js       # 自定义 YAML 标签处理
│   │   └── schema-validator.js  # 字段校验器（基于 JSON Schema）
│   ├── exporters/               # 多格式输出模块
│   │   ├── json-exporter.js     # 输出为 JSON 数组
│   │   ├── csv-exporter.js      # 扁平化为 CSV 行
│   │   └── html-generator.js    # 生成静态导航页
│   ├── reporters/               # 报告与日志
│   │   ├── dead-link-reporter.js# 输出失效链接 Markdown 表格
│   │   └── tag-stats.js         # 计算标签频率并输出 JSON
│   └── utils/                   # 工具函数
│       ├── request.js           # 带超时与重试的 HTTP 客户端
│       └── hash-cache.js        # 响应体哈希缓存管理
├── data/                        # 用户资源数据目录（示例与模板）
│   ├── sample-resources.yml     # 20 条示例资源（含必填字段）
│   └── categories.yml           # 预定义分类层级
├── docs/                        # 文档
│   ├── user/                    # 用户指南
│   └── dev/                     # 开发者文档
├── scripts/                     # 辅助脚本
│   ├── pre-commit               # Git 钩子：提交前校验 YAML 语法
│   └── ci-validate.sh           # CI 流水线用全量校验
├── test/                        # 单元测试（Jest）
├── .edgelistrc                  # 项目配置文件（JSON，设置超时 5 秒）
├── package.json
└── README.md
```

## 贡献指南

1. 阅读文档导航中的开发者指南，理解 CLI 命令与数据格式规范。从 `docs/dev/cli-reference.md` 开始。
2. 从 GitHub Issues 中认领标签为 “good first issue” 或 “help wanted” 的任务。如果是新增资源分类或导出格式，请先在 `data/categories.yml` 中讨论变更。
3. 克隆仓库并创建分支 `feature/描述性名称`。提交前必须运行 `npm run validate:all` 确保所有检查通过，新功能需要附带单元测试（存放在 `test/` 目录下）。
4. 提交信息遵循 Conventional Commits 规范（例如 `feat: 添加 RSS 导出器` 或 `fix: 修复 HTTPS 重定向检测`）。PR 描述中必须包含 “Fixes #issue编号” 字样。
5. 所有新增的外部资源数据提交到 `data/sample-resources.yml` 应保证 URL 在提交时有效，且 `last_checked` 字段不早于提交前 7 天。

## 常见问题

**Q: 健康检查报告显示链接超时，但浏览器可以打开，为什么？**  
A: 默认超时时间为 5 秒且不跟随某些 JavaScript 重定向。您可以通过修改项目根目录的 `.edgelistrc` 文件增加 `timeout` 值（单位毫秒），或设置 `followRedirects: true` 允许更多重定向层级。另外某些站点会针对非浏览器 User-Agent 返回 403，您可以在配置中自定义 `userAgent` 字段。

**Q: 我能否只校验新增或修改的资源，而不是全部 500 条？**  
A: 可以。使用 `npm run validate:changed` 命令，该命令会基于 Git diff 检测 `data/` 目录下变化的 YAML 文件，仅对这些条目执行健康检查与字段校验，适用于增量 CI 场景。

**Q: 导出为 HTML 后，导航页上的链接是相对路径还是绝对路径？**  
A: 所有资源 URL 将以原始字符串形式直接写入 HTML 的 `href` 属性中，不添加项目前缀。如果您希望生成可供内部网络使用的绝对路径，可以在运行 `npm run build` 时设置环境变量 `BASE_URL`，例如 `BASE_URL=https://docs.internal/ edgelist-core npm run build`，生成器会在所有内部页面链接前添加该前缀，但外部资源 URL 保持原样。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
