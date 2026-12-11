# CLAUDE.md — opnseo.so（OpenSEO 接入 + openseo-manager 技能）

让官方 OpenSEO 插件（`openseo@openseo`，MCP + 12 个 `openseo:*` SEO 技能）在 Claude Code 里**装好、登录、本会话可用**，并保持自动更新。
本目录是开源仓库 **`weitzu-com/openseo-manager`**（公开、MIT、GitHub Actions CI 跑 ShellCheck）的本地工作副本：git，分支 `main`，跟踪 `origin/main`，2 个提交（`824fe4b` 初版、`b92b71c` 修 ShellCheck 警告）。
社区项目，与 OpenSEO 官方无关；**只管理官方插件，不复制、不再分发 OpenSEO 的技能**。

## 目录结构

| 路径 | 作用 | 可写？ |
|---|---|---|
| `skills/openseo-manager/SKILL.md` | 技能本体：三判据（已安装最新 / 已登录 / 本会话可用）分开报告，规则与工作流 | ✅ 改这里 |
| `skills/openseo-manager/scripts/common.sh` | 公共变量与函数（插件 ID、`~/.claude/openseo-manager` 状态目录、日志路径、PATH 补全） | ✅ |
| `skills/openseo-manager/scripts/openseo-status.sh` | 只读报告：版本、作用域、MCP 端点、技能、重复副本、自动更新状态 | ✅ |
| `skills/openseo-manager/scripts/openseo-update.sh` | 刷新 marketplace → 原作用域更新插件 → 打印技能文件差异（幂等） | ✅ |
| `skills/openseo-manager/scripts/install-autoupdate.sh` / `uninstall-autoupdate.sh` | 开 / 关每日自动更新（macOS launchd，Linux cron；`OPENSEO_UPDATE_HOUR` 默认 9） | ✅（改后须重装才生效） |
| `.claude-plugin/plugin.json`、`marketplace.json` | 插件清单（v0.1.0）与 marketplace 定义 | ✅ 改版本时同步 |
| `.github/workflows/ci.yml` | CI：`bash -n`、ShellCheck、JSON 校验 | ✅ |
| `README.md`、`LICENSE`、`.gitignore` | 中英 README、MIT | ✅ |
| `* 2.md`、`* 2.sh`、`LICENSE 2`、`.gitignore 2` 等 9 个 | **iCloud 冲突副本**（未跟踪；2026-11-13 核对与原文件逐字节相同） | ⛔ 不提交；删除前先 `cmp` 再经用户同意 |

本仓库之外的运行副本（与仓库同源，改仓库不会自动更新它们）：

| 路径 | 作用 |
|---|---|
| `~/.claude/skills/openseo-manager/` | 个人技能安装副本（2026-11-13 与仓库一致） |
| `~/.claude/openseo-manager/bin/` | launchd 实际执行的 `openseo-update.sh` + `common.sh`（由 install-autoupdate.sh 复制） |
| `~/.claude/openseo-manager/update.log` | 自动更新日志 |
| `~/Library/LaunchAgents/com.openseo-manager.update.plist` | launchd 任务：每天 9:00 + 登录时运行 |

## 工作约定

1. **开工先看现状**（只读，不花积分）：
   ```bash
   bash skills/openseo-manager/scripts/openseo-status.sh
   tail -20 ~/.claude/openseo-manager/update.log
   ```
2. **三判据分开报告**：已安装最新（`installed_plugins.json` 版本 = marketplace）、已登录（浏览器 OAuth）、本会话可用（`whoami` + `list_projects` 都返回，且 `openseo:*` 技能可见）。一项成立不证明其他项。插件更新只在**新会话**生效，不要声称当前会话已是新版。
3. **只用免费读**：管理/核对时只调 `whoami`、`list_projects`；关键词、SERP、审计、外链、AI 可见性等耗积分的研究一律不跑（除非用户另行要求）。
4. **改脚本后**：本地 `bash -n skills/openseo-manager/scripts/*.sh` + `jq empty .claude-plugin/*.json`；本机没装 shellcheck，ShellCheck 以 CI 结果为准（首个提交就曾因 ShellCheck 警告失败）。改了 `openseo-update.sh`/`common.sh` 后需重跑 `install-autoupdate.sh`（幂等）才会更新 `~/.claude/openseo-manager/bin/`；改了 SKILL.md 需同步个人技能副本。
5. **git 操作在 iCloud 外进行**（见注意事项）：在非同步目录克隆 → 提交/推送 → 回来同步工作副本。提交作者用 GitHub noreply 地址；推送、改历史、force-push 都要用户在本次对话里明确同意。
6. 在本目录启动的会话只做 OpenSEO / 本技能的事；别的站点（如 zhengdao.ai）的 SEO 工作到对应项目目录做，否则归档会错位（11-11 就发生过）。
7. 用户习惯"从第一性原理出发"开题、常用拼音输入。

## 活跃项目 / 模块（2026-11-13）

- **自动更新运行正常**：日志显示 11-12 09:00 把插件从 1.0.26 升到 **1.0.27**（`seo-audit/SKILL.md` 有变化），13:26 复跑已是最新；launchd 上次退出码 0。
- **插件 OAuth 未确认**：`plugin:openseo:openseo` 的登录在记录里从未见完成；目前可用的是 claude.ai 的 OpenSEO 连接器。官方建议只留一条连接——登录插件后再移除旧连接器（需用户同意）。
- **OpenSEO 里 remotemac.ai 有两个重复项目**，未清理（删除前需用户确认保留哪个）。
- **项目仍在 iCloud 桌面**：计划移到非同步目录，尚未执行；工作区还有 9 个 iCloud 冲突副本。
- **scratchpad 里的坏 `.git`**（11-08 force-push 时移出的那份）：该 scratchpad 目录 2026-11-13 已不存在，可视为已清理。
- 全量归档：原点知识库 `工作日志/2026/2026-11-13_opnseo.so_4会话全量归档总览.md`；zhengdao.ai 的未完成项见 `2026-11-11_opnseo.so_OpenSEO核对与zhengdao.ai二十轮SEO优化.md`（属 zhengdao.ai，不在本项目处理）。

## 注意事项

- **iCloud 会弄坏 git**：桌面在 iCloud 同步下，`.git` 内文件会被移出本机或生成 "… 2" 副本 → git 读错、rebase 卡住、`Resource deadlock avoided`。11-08 改写历史时就是靠"在 iCloud 外临时目录克隆 → 操作 → force-push → 用干净副本恢复本地"解决的。凡写 git 的操作都照此做。
- **headless 不能完成 OAuth**：`claude mcp login plugin:openseo:openseo` 在无头会话里报 "stdin isn't a terminal"。登录只能由用户在交互终端 `/mcp` 或 App 连接器设置里、在浏览器批准；不要循环重试不可用的工具。
- **5 小时用量限额**会中断长会话和定时任务（11-11 本目录会话即撞限额中断）；launchd 自动更新不调用模型，不受影响。
- **多会话 / 单写者**（完整规程：`~/Desktop/00_原点知识库/工作手册/AI开发/部署/多会话单写者与部署闸门作战手册.md`）：同一时间只让一个会话改本仓库或推送；从本目录出发碰任何站点时，先核对"线上 == main"并查明其他写入方。
- 自动更新只更新插件文件；`RunAtLoad` 使登录时也会跑一次。日志时间为本地时区。
- 提交历史已改写过一次（去掉首提交里的个人邮箱），本地 `main` 与 `origin/main` 一致；不要从旧克隆推送。

## 禁止事项

- ⛔ 把任何令牌、API key、OAuth 码粘贴进对话或命令行参数——**Refero MCP 令牌就是这样明文进了会话记录，需到 Refero 后台轮换**；凭据只走浏览器授权、客户端密钥设置或钥匙串。
- ⛔ 在仓库、README、日志或提交信息里写密钥、邮箱、账号 ID、积分余额等身份信息；提交作者用 noreply。
- ⛔ 未经本次对话明确同意：推送、force-push/改写历史、删 iCloud 副本、移除连接器、删除 OpenSEO 项目、`launchctl` 增删任务。
- ⛔ 在 iCloud 同步目录里直接跑会写 `.git` 的 rebase/filter/大规模 git 操作。
- ⛔ 复制 OpenSEO 官方技能进本仓库或 `~/.claude/skills/`（会造成重复且违反"只管理不再分发"原则）。
- ⛔ 以"核对/管理"为由跑耗积分的 OpenSEO 研究。
