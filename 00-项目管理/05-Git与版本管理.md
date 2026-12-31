# 05　Git 与版本管理

**本仓唯一日常推送目标**　`Nydixia233/GTNH-MachineArena-Video`，私有库 ID `1518798623`。本机根目录 `E:/Minecraft Mod/GTNH-MachineArena-Video`，工作分支 `main`，上游 `origin/main`。2026-12-31 用户指定每轮有效改动验证通过后提交并推送。这个授权限于该私有库。仓库公开、对外发版和视频投稿分别等待用户明确安排。

## 开始一轮或恢复上下文

1. 在项目根运行 `git rev-parse --show-toplevel`、`git status -sb`、`git log -3 --oneline`、`git diff --stat`、`git diff --cached --stat`。查明本轮开始前已有哪些改动、哪些已经暂存。先读 `AGENTS.md` 和 `00-项目管理/01-当前进度.md`。
2. 读取 `git remote get-url origin` 和 `git remote get-url --push origin`。核对两者均为 `https://github.com/Nydixia233/GTNH-MachineArena-Video.git`，并核对仓库 ID，防止同名重建后误推。用 GitHub 插件或 `gh api repos/Nydixia233/GTNH-MachineArena-Video --jq '[.id,.full_name,.visibility,.default_branch]'` 核实 `private` 和 `main`。只读接手可用 `git ls-remote origin refs/heads/main` 比对，不更新本地引用。
3. 开发轮先 `git fetch origin main`，用 `git rev-list --left-right --count HEAD...origin/main` 核对本地独有和远端独有的提交。只有远端领先且工作树、暂存区都干净时，执行 `git merge --ff-only origin/main`。本地领先先复核待推提交。两边分叉时先看 `git log --left-right --oneline HEAD...origin/main`，保留双方提交与工作，合并后重跑验证。遇到用户未决取舍时按具体冲突说明。
4. 在开始制作前明确目标、允许改动范围、验收编号或素材编号及停点。接手时查清上轮中断位置、未推送提交与本地独有原件。

## 提交与同步

- 每次取得实质进展就更新进度。记录关键决策、反例、可复查证据、待办和回退位置。纯问答、只读接手或无变更时跳过写入、提交和推送。
- 核对文档链接、素材索引、来源提交与 SHA-256。涉及视频时，按制作要求分别记录元数据、抽帧、完整解码、正常速度审片与原声复听。未完成、验证失败或被打断的部分保留现场，记录缺口和下一条可执行动作。已独立验证的部分可以单独交付。
- 用 `git diff --check` 和实际差异复核自己的文件。对新增文件先检查内容、体积、来源与忽略范围。按具体路径 `git add -- <文件…>`，依次检查 `git diff --cached --stat`、`git diff --cached --check` 和 `git diff --cached`。碰到用户已暂存文件时隔离自己的提交范围，保留原暂存状态。共用文件先逐块核对。
- 使用中文说明提交，写清改变的行为或资料及原因。复核 `git log -1 --stat`。再次确认目标仓库和私有状态，推送前复核全部待推提交及其文件。用 `git push origin main`，按本仓完成的轮次同步。
- 比较 `git rev-parse HEAD`、`git ls-remote origin refs/heads/main` 与 GitHub 上 `main` 的完整 SHA，再看 `git status -sb`。回复列出结果、测试范围、提交短哈希、远端同步状态、剩余改动与下一步。进度页中用可复查的路径或前置提交定位当次工作，避免为补写自身哈希循环提交。

## 出现偏差时

GitHub 插件权限不足时可用同账号 GitHub CLI 和 Git 核验。仅复用已登录身份。推送超时先查远端 SHA，网络恢复后补推缺失提交。推送被拒绝先重新获取远端历史，查清并发改动再合并、验证。目标变成公开、账号或 ID 改变、凭据失效时保留本地已验证提交并报告待同步原因。禁用强推、覆盖已有标签、擅自改写历史、批量清理和 `git clean`。

保留既有版本、定稿、链接和用户未提交工作。检查硬链接和联接，必要的文件替换用同目录新文件原子替换。大媒体、游戏实例、凭据和本机配置留在本机。Git 只恢复实际跟踪的内容，离机复原须按索引另备原件。

## 本仓边界

- 根目录的 `.gitignore` 按可审文本类型放行。视频文案、字幕、剪辑决策表、授权范围、相对路径和 SHA-256 可纳入 Git。首次引入新的文本工程格式先检查内容，排除内嵌媒体、账号信息和无关机器配置。
- 交付视频、截图、音轨、封面源图与其他二进制媒体单独保管。每次确认版本记录原件实存位置、摘要和对应提交，版本独立保存。验收完成的里程碑用唯一附注标签标记，按明确标签推送并核对解引用的提交。
- 本仓持续私有。正式成片和材料的对外发布由用户另行安排。模组有自己的版本历史与可见性规则。跨项目使用 [版本交接](./02-Mod版本与素材交接.md) 和 [反馈记录](./04-问题与反馈.md)，按来源提交核对，保留双方旧记录。
- 原 AI-Video 片库和项目约定另行维护。上游交付、隔离实例与日志按 [版本交接](./02-Mod版本与素材交接.md) 中的独立路径定位。
