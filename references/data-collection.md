# 数据采集手册

目标：用最少的请求拿到可验证的项目事实，并把每条事实对应到来源，避免后续写作时"凭印象补数字"。

## 1. 能力映射（不同智能体工具名不同）

技能里只描述"要做什么"，执行时按当前运行时选择对应工具：

| 需要做的事 | Claude Code | SCNet / 其他运行时 |
|:---|:---|:---|
| 联网搜索 | `WebSearch` | `web_search` |
| 打开网页 | `WebFetch` | `web_search` + 页面读取，或浏览器工具 |
| 执行命令 | `Bash` | `bash` / `powershell` |
| 读文件 | `Read` | `read` |
| 写文件 | `Write` | `write` |
| 向用户提问 | `AskUserQuestion` | `request_user_input` |

没有某个工具时用等价能力替代，不要因为工具名不匹配就跳过步骤。

## 2. 请求预算

匿名 GitHub API 限额 **60 次/小时（按 IP）**。一次完整的项目分析建议控制在 10 次以内：

| 用途 | 次数 |
|:---|:---:|
| 元数据 `/repos/{o}/{r}` | 1 |
| README `/repos/{o}/{r}/readme` | 1 |
| 全量文件树 `/git/trees/{branch}?recursive=1` | 1 |
| 关键源码文件（raw） | 3–5 |
| releases / contributors | 0–1 |
| 竞品元数据（每个竞品 1 次，可只查 2–3 个） | 2–3 |

开工前先确认剩余额度，避免写到一半断粮：

```bash
curl -sS https://api.github.com/rate_limit | grep -A4 '"core"'
```

## 3. 标准采集命令

### 3.1 项目元数据

```bash
curl -sS --fail \
  -H 'Accept: application/vnd.github+json' \
  -H 'X-GitHub-Api-Version: 2022-11-28' \
  https://api.github.com/repos/{owner}/{repo}
```

需要取出：`full_name`、`description`、`stargazers_count`、`forks_count`、`open_issues_count`、
`language`、`license.spdx_id`、`default_branch`、`created_at`、`pushed_at`、`archived`、`homepage`、`topics`。

`archived: true` 要在文章里明确写出——归档项目不适合推荐给新用户。

### 3.2 README（不依赖分支与文件名）

```bash
curl -sS --fail -H 'Accept: application/vnd.github.raw' \
  https://api.github.com/repos/{owner}/{repo}/readme
```

这个接口自动处理 `README.md` / `README.rst` / `readme.md` 和默认分支，比拼
`raw.githubusercontent.com/.../main/README.md` 稳。后者在默认分支为 `master` 的仓库上会 404
（实测 `gin-gonic/gin` 返回 404）。

README 很长时只读前 200 行，再按需读安装/用法小节。

### 3.3 全量文件树（一次拿全）

```bash
branch=$(curl -sS -H 'Accept: application/vnd.github+json' \
  https://api.github.com/repos/{owner}/{repo} | python3 -c 'import json,sys;print(json.load(sys.stdin)["default_branch"])')

curl -sS --fail \
  "https://api.github.com/repos/{owner}/{repo}/git/trees/${branch}?recursive=1"
```

在结果上做统计，而不是逐个目录调 `contents`：

```bash
# 顶层目录各自包含多少文件
curl -sS "https://api.github.com/repos/{owner}/{repo}/git/trees/${branch}?recursive=1" \
| python3 -c '
import json,sys,collections
t=json.load(sys.stdin)["tree"]
c=collections.Counter(p["path"].split("/")[0] for p in t if p["type"]=="blob")
print("总文件数:", sum(c.values()))
for k,v in c.most_common(15): print(f"{k}\t{v}")
'
```

注意：

- 返回 `"truncated": true` 表示树被截断（通常超过 10 万条目或 7 MB）。改用
  `git clone --depth 1 --filter=blob:none --no-checkout` 后 `git ls-tree -r HEAD --name-only`。
- 只统计 `type == "blob"`，不要把 `tree` 当文件计数。
- 统计数字要写进文章（如"`src/` 下 132 个文件"），这是"深度解析"与"贴棵树"的区别。

### 3.4 关键源码

```bash
curl -sSL --fail "https://raw.githubusercontent.com/{owner}/{repo}/${branch}/{path}"
```

优先读：入口文件、核心模块、`package.json` / `go.mod` / `Cargo.toml` / `pyproject.toml`。
单个文件只读前 100–200 行，用于确认职责与调用关系，不要整仓通读。

### 3.5 版本与社区活跃度

```bash
# 最新发布；仓库没有 release 时返回空数组，不是错误
curl -sS "https://api.github.com/repos/{owner}/{repo}/releases?per_page=3"

# 最近提交时间
curl -sS "https://api.github.com/repos/{owner}/{repo}/commits?per_page=1"
```

贡献者数量取 `Link` 头的最后一页页码，比拉全量列表省额度：

```bash
curl -sSI "https://api.github.com/repos/{owner}/{repo}/contributors?per_page=1&anon=1" \
| tr -d '\r' | grep -i '^link:' | sed -E 's/.*[?&]page=([0-9]+)>; rel="last".*/\1/'
```

没有 `Link` 头说明只有 1 页，即贡献者不超过 1 人（或接口被限流，需回查状态码）。

## 4. 事实记录表（写作前先填）

采集完先把事实落到一张表，写作时只引用这张表，避免临场编数：

| 事实 | 值 | 来源 | 采集日期 |
|:---|:---|:---|:---|
| Star | 8.2k | `/repos` `stargazers_count` | 2026-12-07 |
| 最新版本 | v1.10.0 | `/releases` `tag_name` | 2026-12-07 |
| 默认分支 | master | `/repos` `default_branch` | 2026-12-07 |
| 核心目录文件数 | `src/` 132 | `git/trees` 统计 | 2026-12-07 |
| 贡献者 | 1,842 | `contributors` Link 头 | 2026-12-07 |

取不到的字段写"未获取"，不要用"约""大概""据估计"填空。

## 5. 常见返回码

| 状态 | 含义 | 处理 |
|:---:|:---|:---|
| 200 | 正常 | — |
| 301 | 仓库改名 | 跟随 `Location`，用新 `full_name` |
| 403 | 限流或需要认证 | 查 `rate_limit`；改用 `gh` CLI / `git clone` |
| 404 | 路径或分支不对 | 用 `default_branch` 重新拼；确认文件是否真存在 |
| 451 | 因法律原因不可用 | 直接放弃该项目并说明 |

登录了 `gh` 的环境优先用 `gh api repos/{owner}/{repo}`，额度更高：

```bash
gh api repos/{owner}/{repo} --jq '{stars:.stargazers_count,branch:.default_branch}'
```
