# GitHub 热门项目雷达

每天自动追踪 GitHub 热门项目，过滤噪音、评分，用 DeepSeek 生成中文简介并分门别类整理。

🌐 [在线浏览](https://erick217.github.io/gh-radar/) · [运行记录](https://github.com/erick217/gh-radar/actions/workflows/daily.yml)

👉 [按分类浏览全部项目](docs/index.md) · [最近 7 天新收录](docs/new.md) · [本周增速榜](docs/rising.md) · [Token 用量与计费](docs/usage.md)

<!-- radar:start -->

**DeepSeek 每日 Usage**（[查看完整记录](docs/usage.md)）

| 日期 | 总 Tokens | 花费 (¥) |
|---|---|---|
| 2026-12-22 | 39,158 | ¥0.0945 |
| 2026-12-21 | 33,497 | ¥0.0713 |
| 2026-12-20 | 44,358 | ¥0.1058 |
| 2026-12-19 | 38,580 | ¥0.0871 |
| 2026-12-17 | 29,849 | ¥0.0678 |
| 2026-12-16 | 65,794 | ¥0.1380 |
| 2026-12-15 | 22,942 | ¥0.0536 |

> 累计已记录 255 次 DeepSeek 分类，共消耗 1,095,220 tokens，合计费用 ¥2.4740（另有 221 个早期分类未记录接口 usage）。

**本周增速 Top 10**（2026-12-22 更新，共收录 405 个，[查看全部分类](docs/index.md)）

| 项目 | 简介 | 分类 | 形态 | 语言 | ⭐ | 7日 | 分数 | 状态 |
|---|---|---|---|---|---|---|---|---|
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | macOS 语音与屏幕代理，支持任意模型，可听懂指令并操作屏幕。 | AI/Agent | 桌面应用 | Python | 39.1k | +30.0k | 86 |  |
| [stablyai/orca](https://github.com/stablyai/orca) | 开源 AI Agent IDE，可编排多机器人并行工作并远程控制。 | AI/Agent | 桌面应用 | TypeScript | 203.2k | +20.2k | 100 |  |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 把 DeepSeek Harness 装进 Android 手机，本机运行或遥控电脑。 | AI/Agent | 移动应用 | Dart | 69.4k | +15.1k | 81 |  |
| [Ray-lea/Argus](https://github.com/Ray-lea/Argus) | 用 Rust 构建的 Windows 任务管理器，提供进程、性能与历史监控。 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 31.7k | +12.3k | 90 |  |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | 面向编码代理的动效设计技能，用代码生成可编辑的发布短片。 | AI/Agent | 其他 | TypeScript | 9.5k | +12.1k | 90 |  |
| [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | 用 Rust 和 GPUI 构建的 Windows 文件资源管理器，界面流畅不卡顿。 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 23.3k | +9.4k | 80 |  |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 面向AI代理的纯Rust无头3D建模引擎，提供CLI、WASM与MCP服务 | AI/MCP与工具集成 | CLI工具 | Rust | 35.5k | +9.2k | 83 |  |
| [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端，支持搜索、阅读播放、订阅追更与离线下载。 | 其他/其他 | 移动应用 | TypeScript | 24.0k | +8.9k | 93 |  |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 浏览器端3D角色编辑器，支持面部雕刻、毛发梳理、服装设计与动画。 | 其他/其他 | Web应用 | JavaScript | 6.4k | +8.9k | 76 |  |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | 自主红队攻击代理，用 LLM 驱动渗透测试与攻击链执行。 | 安全/安全工具 | 自托管服务 | Python | 22.1k | +8.1k | 97 |  |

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
