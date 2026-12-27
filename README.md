# GitHub 热门项目雷达

每天自动追踪 GitHub 热门项目，过滤噪音、评分，用 DeepSeek 生成中文简介并分门别类整理。

🌐 [在线浏览](https://erick217.github.io/gh-radar/) · [运行记录](https://github.com/erick217/gh-radar/actions/workflows/daily.yml)

👉 [按分类浏览全部项目](docs/index.md) · [最近 7 天新收录](docs/new.md) · [本周增速榜](docs/rising.md) · [Token 用量与计费](docs/usage.md)

<!-- radar:start -->

**DeepSeek 每日 Usage**（[查看完整记录](docs/usage.md)）

| 日期 | 总 Tokens | 花费 (¥) |
|---|---|---|
| 2026-12-27 | 36,636 | ¥0.0829 |
| 2026-12-26 | 27,450 | ¥0.0652 |
| 2026-12-25 | 43,104 | ¥0.0949 |
| 2026-12-24 | 42,844 | ¥0.0894 |
| 2026-12-23 | 34,964 | ¥0.0751 |
| 2026-12-22 | 39,158 | ¥0.0945 |
| 2026-12-21 | 33,497 | ¥0.0713 |

> 累计已记录 306 次 DeepSeek 分类，共消耗 1,280,218 tokens，合计费用 ¥2.8814（另有 221 个早期分类未记录接口 usage）。

**本周增速 Top 10**（2026-12-27 更新，共收录 452 个，[查看全部分类](docs/index.md)）

| 项目 | 简介 | 分类 | 形态 | 语言 | ⭐ | 7日 | 分数 | 状态 |
|---|---|---|---|---|---|---|---|---|
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | MIT 变体许可：授予除 Anthropic 外所有人 MIT 式权限，明禁其抓取与训练。 | 其他/其他 | 其他 |  | 25.3k | +21.4k | 78 |  |
| [stablyai/orca](https://github.com/stablyai/orca) | 开源 AI Agent IDE，可编排多机器人并行工作并远程控制。 | AI/Agent | 桌面应用 | TypeScript | 215.7k | +18.5k | 100 |  |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 把 DeepSeek Harness 装进 Android 手机，本机运行或遥控电脑。 | AI/Agent | 移动应用 | Dart | 80.6k | +14.6k | 86 |  |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 一个零 unsafe、带类型化效应与值语义的安全系统编程语言，配套自举编译器。 | 开发工具/CLI工具 | CLI工具 | C | 14.3k | +11.7k | 76 |  |
| [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 用 Rust 构建的 Windows 任务管理器，提供进程、性能与历史监控。 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 39.0k | +11.1k | 96 |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | macOS 语音与屏幕代理，支持任意模型，可听懂指令并操作屏幕。 | AI/Agent | 桌面应用 | Python | 44.8k | +10.4k | 84 |  |
| [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | 抓取网站流量后用 AI 生成类型化 API 客户端 | 开发工具/CLI工具 | CLI工具 | Python | 13.3k | +10.0k | 89 |  |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 为 AI 编程助手提供 UI/UX 设计知识与设计系统生成能力的技能。 | AI/Agent | CLI工具 | Python | 173.3k | +9.9k | 90 |  |
| [HuhDept/WinRust](https://github.com/HuhDept/WinRust) | 用 Rust 重写 Windows 任务栏、文件管理器与搜索的轻量桌面壳。 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 16.7k | +9.8k | 80 |  |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 面向编码代理的动效设计技能，用代码生成可编辑的发布短片。 | AI/Agent | 其他 | TypeScript | 13.9k | +8.3k | 96 |  |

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
