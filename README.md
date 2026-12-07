# GitHub 热门项目雷达

每天自动追踪 GitHub 热门项目，过滤噪音、评分，用 DeepSeek 生成中文简介并分门别类整理。

🌐 [在线浏览](https://erick217.github.io/gh-radar/) · [运行记录](https://github.com/erick217/gh-radar/actions/workflows/daily.yml)

👉 [按分类浏览全部项目](docs/index.md) · [最近 7 天新收录](docs/new.md) · [本周增速榜](docs/rising.md) · [Token 用量与计费](docs/usage.md)

<!-- radar:start -->

**DeepSeek 每日 Usage**（[查看完整记录](docs/usage.md)）

| 日期 | 总 Tokens | 花费 (¥) |
|---|---|---|
| 2026-12-07 | 26,690 | ¥0.0582 |
| 2026-12-06 | 37,265 | ¥0.0829 |
| 2026-12-05 | 60,784 | ¥0.1456 |
| 2026-12-04 | 81,178 | ¥0.1866 |
| 2026-11-30 | 24,954 | ¥0.0620 |
| 2026-11-29 | 14,983 | ¥0.0321 |
| 2026-11-28 | 51,155 | ¥0.1103 |

> 累计已记录 136 次 DeepSeek 分类，共消耗 602,042 tokens，合计费用 ¥1.3712（另有 221 个早期分类未记录接口 usage）。

**本周增速 Top 10**（2026-12-07 更新，共收录 302 个，[查看全部分类](docs/index.md)）

| 项目 | 简介 | 分类 | 形态 | 语言 | ⭐ | 7日 | 分数 | 状态 |
|---|---|---|---|---|---|---|---|---|
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 面向AI代理的纯Rust无头3D建模引擎，提供CLI、WASM与MCP服务 | AI/MCP与工具集成 | CLI工具 | Rust | 11.9k | +15.5k | 85 |  |
| [stablyai/orca](https://github.com/stablyai/orca) | 开源 AI Agent IDE，可编排多机器人并行工作并远程控制。 | AI/Agent | 桌面应用 | TypeScript | 161.8k | +15.2k | 86 |  |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | 将流程、想法或现有目录设计成文件夹式 Agent 工作区 | AI/Agent | 其他 | Python | 7.8k | +8.2k | 57 |  |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 远程控制本机 Claude Code、Codex 等编程代理的桌面与移动端工具 | AI/Agent | 桌面应用 | TypeScript | 91.7k | +7.2k | 88 |  |
| [larpcity/larp](https://github.com/larpcity/larp) | 用 D3D12 兼容层让某款 Xbox Series 游戏在 Windows 上原生运行 | 其他/其他 | 其他 | HLSL | 7.2k | +7.2k | 75 |  |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | 面向漏洞赏金与外部红队测试的 Claude Code 技能包，含 83 个技能与命令。 | 安全/安全工具 | 其他 | Python | 36.1k | +6.9k | 96 |  |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | 收集各品牌设计系统的 DESIGN.md，供 AI 编码代理生成一致 UI。 | 学习资源/资源合集 | 资源列表 |  | 136.3k | +5.9k | 75 |  |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 为编码智能体提供可组合的工程技能，涵盖需求对齐、TDD与架构改进。 | AI/Agent | 其他 | Shell | 341.6k | +5.7k | 94 |  |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Jane Street 的 AI Agent 技能合集，目前含苏格拉底式导师技能。 | AI/Agent | 资源列表 |  | 17.4k | +5.0k | 66 |  |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 把 DeepSeek Harness 装进 Android 手机，本机运行或遥控电脑。 | AI/Agent | 移动应用 | Dart | 39.9k | +5.0k | 77 |  |

<!-- radar:end -->

## 工作方式

GitHub Actions 每天运行一次 `python -m radar`：

1. **采集**：GitHub Trending（日榜、周榜）+ Search API（近 30 天新建的高星项目），并刷新已追踪项目的 star 快照
2. **过滤**：丢弃 fork、已归档、README 过短的项目；awesome、教程类归入「学习资源」
3. **评分**：增速 35% + 持续性 20% + 健康度 25% + 实用性 20%，单日暴涨、新建且只有 1 名贡献者的项目会降分
4. **AI 分类**：新项目的 README 发给 DeepSeek，生成中文简介、分类、形态、标签，并判断是否实用；校验分类清单和字段后缓存，每个项目只处理一次
5. **生成页面**：分数达到门槛的项目写入 `docs/`，提交回仓库，再构建并发布到 GitHub Pages

## 手动整理

编辑 [`overrides.yaml`](overrides.yaml)，可以修改分类、标记状态、写笔记、强制收录或隐藏项目，优先级高于 AI 结果。

## 配置

- [`config/settings.yaml`](config/settings.yaml)：采集范围、模型、评分权重、收录门槛
- [`config/taxonomy.yaml`](config/taxonomy.yaml)：分类清单

## 部署

1. 仓库 Settings → Pages → Source，选择 **GitHub Actions**
2. 仓库 Settings → Secrets and variables → Actions，添加 `DEEPSEEK_API_KEY`。未配置时跳过 AI 分类，仍会采集、评分并发布页面，项目暂列为「未分类/待 AI 处理」
3. Actions 页面手动运行一次 `daily-radar`，首次可将 `ai_limit` 填为 `5` 验证少量真实分类，确认 `run` 和 `deploy` 均成功；留空时使用配置中的每轮上限（默认 60 项）
4. 每天北京时间 09:17 开始、至 23:17 每小时检查一次。当天成功发布后，后续定时检查会跳过采集和模型调用；发布失败则后续检查继续补偿。GitHub 定时任务仍可能延迟，不能保证准点
5. 数据提交及页面发布均由该工作流完成，只有页面部署成功后才记录 `data/last-publish.json`；手动运行始终允许立即更新

网页主题自动跟随系统的浅色或深色模式，页面顶部显示北京时间的实际更新时间。

## 本地运行

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
export GITHUB_TOKEN=...        # 不设置时 GitHub API 每小时只有 60 次
export DEEPSEEK_API_KEY=...    # 不设置时跳过 AI 分类
.venv/bin/python -m radar
```

AI 默认使用 `deepseek-flash`、`effort: low`，只调用 DeepSeek 官方接口。可用 `--ai-limit 5` 限制本次分类量；`--no-collect --no-ai` 可仅用本地数据重新评分和渲染。
