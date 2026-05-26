# HorizonLink

HorizonLink 是一个面向技术决策者与运维工程师的开源基础设施导航索引项目。项目定位为互联网技术资源的静态汇总站，目标用户包括系统架构师、运维工程师、开发团队负责人以及个人 homelab 爱好者。HorizonLink 解决的核心问题是：在分散、多变、缺乏维护标记的互联网技术资源中，提供一份人工筛选、可复现分类、长期维护的高质量外链清单。项目本身不托管实际应用或服务，仅提供结构化的 markdown 索引与元数据，便于用户快速定位到特定功能域下的稳定网络资源。

## 功能概览

- **多级主题索引**：按功能域、协议类型、服务性质对每个 URL 进行三层标签分类，支持快速横向对比。
- **站点可访问性记录**：每个条目附带最后一次可用性验证的时间戳与 HTTP 状态码快照，降低链接失效风险。
- **自定义元数据扩展**：支持用户通过 YAML frontmatter 为每个 URL 添加描述、语言、区域偏好与维护状态。
- **批量导入模板**：提供 CSV 与 JSON schema 模板，允许用户从现有书签或监控系统批量导入外部链接。
- **静态站点生成器集成**：内置轻量级 Python 脚本，可将索引导出为 HTML 静态站，适合内网文档服务器部署。
- **变更日志自动生成**：基于 git commit 消息自动生成资源列表的变更记录，便于审计与回溯。
- **健康检查挂钩**：预留 CI 接口，可对接第三方监控工具，定期对索引内的全部 URL 执行可用性与响应时间检测。

## 应用场景

- **企业内网资源门户**：技术团队可在内部 Git 仓库中 fork 本项目，添加团队常用的私密工具地址、镜像站与内部文档链接，构建统一可维护的入口。
- **个人开发环境初始化**：开发者在新工作站的配置仓库中引用 HorizonLink 的索引文件，结合 Ansible 或 dotfiles 脚本，批量打开或预拉取常用技术社区、镜像与查询工具。
- **离线文档站的数据源**：运维人员可将 HorizonLink 作为站点地图的一部分，配合 wget 或 httrack 批量归档外部资源，在隔离网络中搭建可浏览的副本。
- **CI/CD 流水线的外部依赖检查**：在构建流水线中加入 HorizonLink 的健康检查模块，确保流水线依赖的第三方资源（如 API 文档站、镜像仓库索引页）在构建时刻可用。

## 快速开始

```bash
# 克隆仓库
git clone https://git.horizonlink.dev/horizon-team/horizonlink.git
cd horizonlink

# 安装依赖（使用 Python 3.9+ 与 pip）
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 运行本地索引校验与静态导出
python scripts/build_index.py --input data/sources.yaml --output dist/
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python | 3.9 - 3.11 | 用于运行索引构建与校验脚本，低于 3.9 部分类型标注不兼容 |
| Git | 2.25+ | 管理版本及提交钩子，自动生成变更日志依赖 git log 解析 |
| PyYAML | 5.4+ | 解析自定义 YAML 元数据，若使用 JSON 格式可不安装但功能受限 |
| pytest | 7.0+ (可选) | 运行单元测试与 schema 校验，CI 流程中强制要求 |
| curl | 7.68+ | 健康检查脚本默认调用 curl 进行可用性探测，非 Python 实现 |
| make | 3.82+ (可选) | 提供 Makefile 简化常用命令如 `make check`、`make export` |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户手册 | `docs/user-guide/` | 如何添加新站点、如何运行可用性检查、如何自定义分类标签 |
| 维护者指南 | `docs/maintainer/` | 资源更新周期、链接失效处理流程、合并拉取请求的标准 |
| API 参考 | `docs/api/` | `build_index.py` 的所有命令行参数、输出 JSON 的字段定义 |
| 设计文档 | `docs/design/` | 元数据 schema 的设计动机、第三方集成协议、静态导出策略 |

## 资源列表

### 综合技术门户与工具索引

- [huangliang.org](http://huangliang.org)
- [zohao.net](http://zohao.net)

### 基础设施与网络服务

- [gbdls.net](http://gbdls.net)

### 开发社区与个人技术站

- [wei-ke.net](http://wei-ke.net)

### 区域技术观察与未来主题站点

- [tokyo-mirai.net](http://tokyo-mirai.net)

## 项目结构

```
horizonlink/
├── data/                         # 核心资源索引数据目录
│   ├── sources.yaml             # 主索引文件，含所有 URL 及元数据
│   ├── tags.yaml                # 标签体系定义与层级关系
│   └── health/                  # 缓存可用性检查结果
│       └── last_check.json      # 最近一次批量检查的快照
├── scripts/                     # 构建与工具脚本
│   ├── build_index.py           # 主入口：解析 YAML、校验、导出
│   ├── health_check.py          # 调用 curl / aiohttp 验证链接状态
│   └── changelog_gen.py         # 从 git 历史生成 CHANGELOG.md
├── tests/                       # 单元测试与 schema 验证
│   ├── test_schema.py           # 校验 sources.yaml 字段完整性
│   └── test_health.py           # 模拟健康检查逻辑
├── templates/                   # 静态站点生成模板
│   └── html/                    # Jinja2 模板，导出为静态页面
├── dist/                        # 构建输出目录（不纳入 git）
├── docs/                        # 文档导航中的全部手册
├── Makefile                     # 封装常用命令：check, export, serve
└── README.md                    # 本文件
```

## 贡献指南

1. **拉取问题与讨论**：在提交拉取请求前，先在 Issues 中查找或新建与待添加资源相关的议题，说明添加理由、目标受众及维护状态。对于失效链接的移除或替换，必须附带最近两次验证失败的日志。
2. **分支与提交规范**：从 `main` 切出功能分支，命名格式为 `feat/add-<domain>` 或 `fix/remove-<domain>`。提交信息使用约定式提交格式，例如 `docs: add tokyo-mirai.net to regional section`。
3. **修改元数据文件**：所有资源变更需修改 `data/sources.yaml`，遵循现有缩进与字段类型。对于新增 URL，必须提供 `description`、`last_verified` 与至少一个 `tags`。运行 `make test` 确保 schema 通过。
4. **本地验证**：执行 `make check` 运行健康检查脚本，确认新加链接返回 2xx 或 3xx 状态码。若目标站禁止探测，需在元数据中标注 `health_check_skip: true` 并说明原因。
5. **发起拉取请求**：PR 描述需包含变更摘要、测试结果摘要以及任何可能影响现有用户的修改。至少一名维护者批准后，由自动化 CI 完成最后的构建与导出测试，方可合并。

## 常见问题

**问：HorizonLink 是否提供代理或镜像功能？**  
答：不提供。HorizonLink 仅为资源索引项目，不缓存、代理或修改任何外部站点的内容。用户访问资源列表中的 URL 时，流量直接与目标服务器交互。若部分站点在某些网络环境下不可达，建议用户自行配置合法代理或使用本地备用记录。

**问：资源列表中的站点失效后，项目会如何处理？**  
答：项目维护者每月执行一次全量健康检查。对于连续两次检查返回 4xx/5xx 或超时的 URL，对应条目将从 `sources.yaml` 移至 `data/deprecated.yaml` 归档，并在下一版本的导出中标记为“已失效”。用户可提交恢复请求，附上新验证的有效地址。

**问：我可以将我私有的内部服务器地址添加到索引中吗？**  
答：可以，但强烈建议在私有分支或 fork 中操作。若提交到公共上游仓库，请确保地址为公开可访问且不包含任何敏感路径或凭证。HorizonLink 项目不对因公开暴露内部地址造成的任何安全事件承担责任。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:11
