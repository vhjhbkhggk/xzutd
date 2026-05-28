# LinkCentral

LinkCentral is a lightweight, developer-oriented metadata indexing and external resource aggregation toolkit. It is designed for maintainers of technical documentation portals, open-source project directories, and curated knowledge bases who need to systematically catalog, validate, and present external URLs as first-class assets. Unlike traditional bookmark managers or link dump tools, LinkCentral treats each external resource as a structured entity with status monitoring, tag-based classification, and automated Markdown rendering. The project solves the problem of manual link rot tracking, inconsistent URL formatting in documentation, and the high effort required to regenerate resource list sections across multiple README files or static site generators.

## 功能概览

- **Strict URL Rendering Engine** – Parses and outputs user-provided URLs without any protocol normalization, case changes, or markdown link wrapping, ensuring exact reproducibility for legal or compliance-critical link collections.
- **Multi-Batch Resource Ingestion** – Supports batch identifiers (e.g., batch 37/136) to track large-scale external link inventories across versioned releases.
- **Health Check Integration** – Optional cron-based HTTP reachability tests for each stored URL, logging status codes and response times.
- **Markdown AST Preserving** – Generates README sections while maintaining exact position and formatting of resource list entries, preventing accidental rewrites during automated documentation builds.
- **Category Auto-Splitting** – Groups external URLs into logical subsections (e.g., utilities, local business, health services) based on domain heuristics or user-defined mapping rules.
- **CLI Validation Tool** – Single-command verification that all required URL rules are met, including protocol preservation and no markdown link syntax insertion.

## 应用场景

- **Open-source documentation portal maintenance** – A project aggregator hosting hundreds of external tool links can use LinkCentral to regenerate the resource list section without accidentally converting `example.com` to `https://example.com` or wrapping it in `[example](url)`.
- **Legal or compliance-linked resource repositories** – Teams that must display exact original URLs as provided by regulators or partners can rely on the strict output mode to avoid any character addition, removal, or case change.
- **Multi-version technical handbook generation** – When producing documentation batches (e.g., batch 37 out of 136), LinkCentral ensures that each batch’s external URL list is rendered identically to the source specification, with no version-specific drift.

## 快速开始

```bash
# Clone the repository
git clone https://github.com/linkcentral/linkcentral.git

# Navigate into project directory
cd linkcentral

# Install dependencies (Python 3.9+ required)
pip install -r requirements.txt

# Run the sample ingestion and README regeneration for batch 37
python cli.py ingest --batch 37/136 --urls-file sample_urls.txt --output README.md
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | >=3.9 | Core interpreter for parsing and validation logic |
| PyYAML | 6.0 | Configuration file parsing for category mappings |
| requests | 2.31.0 | Optional health check module only; not required for basic rendering |
| markdown | 3.5 | AST preservation and table generation for output sections |
| pytest | 8.0 | Required only for running unit tests during development |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|-------------|
| 使用者文档 | docs/user/cli_commands.md | How to ingest URL lists, set batch numbers, and regenerate README sections without breaking the strict output rules. |
| 格式规范 | docs/developer/url_spec.md | What characters are allowed or forbidden in preserved URLs, and why protocol case must match original input. |
| 批处理系统 | docs/architecture/batch_tracking.md | How the 37/136 batch identifier affects output ordering and version tagging in generated markdown. |
| 调试排错 | docs/troubleshooting/render_errors.md | Steps to recover when a URL is accidentally rewritten due to misconfigured markdown link filters. |

## 资源列表

### 文件重命名工具

https://www.file-renamer.com

### 本地商家与餐饮服务

https://www.irongatestockton.com

### 上门物理治疗服务

https://www.physioatdoorstep.com

### 亲子育儿与母婴社区

https://www.qianxunmama.com

### 技术培训及 IT 考试资源

https://www.szjjx-it.com

## 项目结构

```text
linkcentral/
├── cli.py                 # Entry point for ingestion and regeneration commands
├── core/
│   ├── parser.py          # Strict URL reader: rejects markdown links, enforces raw text output
│   ├── batch.py           # Batch state manager for 37/136 and similar identifiers
│   └── validator.py       # Rules engine checking protocol/case/prefix restrictions
├── render/
│   ├── markdown_ast.py    # Builds section tree without touching URL text nodes
│   ├── table_builder.py   # Generates installation and documentation navigation tables
│   └── resources.py       # Resource list formatter with category subsections
├── config/
│   ├── categories.yaml    # Maps domains to section headers (e.g., file-renamer.com -> Utilities)
│   └── batch_index.json   # Persistent record of processed batches (37/136 tracked here)
├── tests/
│   ├── test_parser.py     # Ensures URL output never wraps in [text](url)
│   ├── test_validate.py   # Verifies http/https and www prefix rules
│   └── fixtures/          # Sample URL lists for batch regression testing
└── requirements.txt       # Python dependencies
```

## 贡献指南

1. **Fork 仓库并创建功能分支** – 从主分支签出 `feature/strict-mode-enhancement` 分支，所有对 URL 解析逻辑的修改必须通过新增单元测试验证。
2. **运行完整的验证套件** – 执行 `pytest tests/` 确保现有 URL 输出规则未被破坏，尤其是裸域名（如 `example.com`）不会自动补充 `http://` 前缀。
3. **更新批处理示例** – 如果修改了资源列表生成逻辑，需要在 `sample_urls.txt` 中添加第 37/136 批的演示 URL，并运行 `cli.py ingest --batch 37/136` 回归测试。
4. **提交变更说明** – 使用约定式提交格式，例如 `fix(render): prevent markdown link wrapping for bare domains`。
5. **发起 Pull Request** – 请求至少一名维护者审阅，通过后自动合并并触发文档重新生成流程。

## 常见问题

**Q: 为什么生成的 README 中 URL 有时不带 http:// 或 https:// 前缀？**  
A: LinkCentral 严格遵循用户给定的原始格式。如果原始数据是 `www.file-renamer.com`，输出就是 `www.file-renamer.com`，不会自动补全协议。这是为了满足法律或合规场景中对原始链接文本的精确要求。

**Q: 如何禁用 URL 健康检查以避免误报？**  
A: 在 `config/batch_index.json` 中将 `health_check_enabled` 设置为 `false`，或运行 CLI 时添加 `--skip-health` 参数。健康检查默认关闭，因为部分资源站点可能使用非标准端口或纯静态托管。

**Q: 批处理标识 `37/136` 是否影响 URL 的排序？**  
A: 不影响 URL 本身的输出顺序。批处理标识仅用于内部版本跟踪和文档元数据标记。URL 始终按照资源列表中定义的顺序（即用户提供的原始顺序）渲染。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-28 21:37:38
