# GitHub 热门项目雷达

每天自动追踪 GitHub 热门项目，过滤噪音、评分，用 DeepSeek 生成中文简介并分门别类整理。

🌐 [在线浏览](https://erick217.github.io/gh-radar/) · [运行记录](https://github.com/erick217/gh-radar/actions/workflows/daily.yml)

👉 [按分类浏览全部项目](docs/index.md) · [最近 7 天新收录](docs/new.md) · [本周增速榜](docs/rising.md) · [Token 用量与计费](docs/usage.md)

<!-- radar:start -->

**DeepSeek 每日 Usage**（[查看完整记录](docs/usage.md)）

| 日期 | 总 Tokens | 花费 (¥) |
|---|---|---|
| 2026-12-17 | 23,351 | ¥0.0494 |
| 2026-12-16 | 65,794 | ¥0.1380 |
| 2026-12-15 | 22,942 | ¥0.0536 |
| 2026-12-14 | 4,779 | ¥0.0106 |
| 2026-12-13 | 26,469 | ¥0.0544 |
| 2026-12-12 | 75,050 | ¥0.1687 |
| 2026-12-10 | 19,390 | ¥0.0489 |

> 累计已记录 218 次 DeepSeek 分类，共消耗 933,129 tokens，合计费用 ¥2.0968（另有 221 个早期分类未记录接口 usage）。

**本周增速 Top 10**（2026-12-17 更新，共收录 359 个，[查看全部分类](docs/index.md)）

| 项目 | 简介 | 分类 | 形态 | 语言 | ⭐ | 7日 | 分数 | 状态 |
|---|---|---|---|---|---|---|---|---|
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | macOS 语音与屏幕代理，支持任意模型，可听懂指令并操作屏幕。 | AI/Agent | 桌面应用 | Python | 21.2k | +21.2k | 83 |  |
| [stablyai/orca](https://github.com/stablyai/orca) | 开源 AI Agent IDE，可编排多机器人并行工作并远程控制。 | AI/Agent | 桌面应用 | TypeScript | 190.0k | +19.9k | 100 |  |
| [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 把 DeepSeek Harness 装进 Android 手机，本机运行或遥控电脑。 | AI/Agent | 移动应用 | Dart | 60.1k | +17.9k | 82 |  |
| [rokartur/rscode](https://github.com/rokartur/rscode) | 用 Rust 重写的 VS Code 原生桌面编辑器，兼容原有扩展 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 12.1k | +15.6k | 85 |  |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 面向AI代理的纯Rust无头3D建模引擎，提供CLI、WASM与MCP服务 | AI/MCP与工具集成 | CLI工具 | Rust | 30.4k | +14.3k | 85 |  |
| [twobirdsfly/Hentai-Park](https://github.com/twobirdsfly/Hentai-Park) | 跨平台成人内容聚合客户端，支持搜索、阅读播放、订阅追更与离线下载。 | 其他/其他 | 移动应用 | TypeScript | 18.8k | +13.2k | 89 |  |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 用 HTML/CSS 和可定位动画确定性渲染 MP4 视频的框架。 | 多媒体/音视频 | 框架 | TypeScript | 109.1k | +11.0k | 88 |  |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | Windows 上的 Xbox Series 游戏兼容层与启动器，用于提升帧率并简化 PC 配置。 | 其他/其他 | 桌面应用 | HLSL | 12.7k | +10.9k | 80 |  |
| [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | 用 Rust 和 GPUI 构建的 Windows 文件资源管理器，界面流畅不卡顿。 | 移动与桌面/桌面应用 | 桌面应用 | Rust | 16.5k | +9.4k | 80 |  |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | 远程控制本机 Claude Code、Codex 等编程代理的桌面与移动端工具 | AI/Agent | 桌面应用 | TypeScript | 103.2k | +8.4k | 83 |  |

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
