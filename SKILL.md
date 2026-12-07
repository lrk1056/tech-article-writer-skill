---
name: tech-article-writer
version: "1.0.0"
display_name: 技术长文写作
display_name_en: Technical Article Writer
description: 撰写面向不同经验层次开发者的图文技术文章，覆盖博客、开源项目评测、架构分析与上手教程。当用户给出 GitHub 仓库、owner/repo、项目名或“技术 X 在 Y 中”主题，要求写文章、评测、分析或教程时使用；配图只用于解释，不为配图而配图。
description_zh: 面向开发者、技术写作者与开源维护者的图文长文写作技能，覆盖项目评测、架构解析、上手教程与技术栈实战，强调真实数据、可运行示例、真实配图与竞品对比；图片只用于降低理解成本，不做装饰。
description_en: A technical writing skill for developers, technical writers, and open-source maintainers. It produces illustrated long-form articles—project reviews, architecture deep dives, hands-on tutorials, and stack-specific guides—with verified data, runnable examples, and purposeful visuals; images are used to explain, never as decoration.
examples_zh:
  - "分析 https://github.com/vitejs/vite，写一篇面向不同经验层次开发者的评测。"
  - "写一篇 Milvus 3.x + Spring Boot 的图文教程，带架构图和可运行示例。"
  - "评测 redis/redis，重点讲架构，并和 KeyDB、Memcached 对比。"
examples_en:
  - "Review https://github.com/vitejs/vite for developers at different experience levels."
  - "Write an illustrated Milvus 3.x + Spring Boot tutorial with an architecture diagram and runnable examples."
  - "Review redis/redis, focusing on architecture and comparing it with KeyDB and Memcached."
author: "刘仁奎"
license: MIT
---

# 技术长文写作

面向不同经验层次开发者的图文技术长文写作技能：把一个公开的开源项目，写成一篇有数据、有代码、有对比、
必要时有真实配图、能直接发布的 Markdown 文章。

## 何时使用

- 用户给出 GitHub 地址、`owner/repo` 或项目名，要求写技术文章、项目评测、架构分析或使用教程。
- 需要安装步骤、可运行示例、目录/架构解析、竞品对比与选型建议的长文。

**不适用**：纯营销软文、"只写优点不要竞品"、无公开资料且用户无法提供 README 的项目、
非技术类题材。遇到这些情况直接说明不适用，而不是硬写。

## 输入与默认值

| 参数 | 必填 | 默认 | 说明 |
|:---|:---:|:---|:---|
| 项目标识 | 是 | — | GitHub URL、`owner/repo`、项目名，或「技术 X + 宿主技术栈」主题 |
| 写作视角 | 否 | 见下方判定表 | `评测` / `教程` / `混合` |
| 重点章节 | 否 | — | 如"重点讲架构""对比 X 和 Y" |
| 目标读者 | 否 | 开发者（经验不限，默认保证可读性） | 术语首次出现要解释 |
| 输出路径 | 否 | `output/tech-article-writer/{标题}/` | 用户可指定 |

## 主题类型

| 类型 | 判定 | 处理 |
|:---|:---|:---|
| 仓库型 | 给的是 GitHub 地址、`owner/repo` 或项目名 | 走评测 / 教程模板 |
| 技术栈型 | "技术 X 在 Y 中怎么用"，如 Milvus + Spring Boot、Redis + NestJS | 读 @references/topic-tutorial.md，教程模板为骨架，第五章换成宿主调用链 |

两种类型都要遵守后面的采集、竞品与自检要求，区别只在"核心对象"和"目录结构章节写什么"。

## 视角判定

按用户用词判定，**判定结果唯一**，不要同时套用两张模板：

| 用户用词 | 视角 | 使用模板 |
|:---|:---|:---|
| "怎么用""教程""入门""上手""使用指南" | 教程 | @references/template-tutorial.md |
| "评测""分析""介绍""盘点""这个项目怎么样" | 评测 | @references/template-review.md |
| 只给了项目名/地址，没有任何倾向 | 混合 | 评测模板为骨架，第七章并入教程的实战 walkthrough |

判定后一句话告知用户将采用哪种视角。用户已明确视角、或明确说"直接写"时，不要为此单独停顿一轮。

## 执行流程

### 第一步：解析项目

1. 含 `github.com` → 提取 `owner/repo`。
2. 已是 `owner/repo` → 直接使用。
3. 只有项目名 → 搜索 `site:github.com {名称}`，取匹配度与 Star 综合最高者。
4. 出现多个同名候选、或名称过于宽泛时，列出 2–3 个候选让用户选，不要自行猜测。
5. 技术栈型主题要**同时**确认两边的版本：被集成技术 X 的服务端与客户端版本、宿主框架 Y 的版本要求，别只查 X。

### 第二步：采集真实数据

**核心原则：先用 3 个请求拿到全貌，再按需深挖。** 具体命令、参数与降级路径见
@references/data-collection.md。

最小请求集（约 3 次 API 调用）：

```bash
# 1) 元数据：Star/Fork/License/语言/default_branch/最近推送
curl -sS --fail -H 'Accept: application/vnd.github+json' \
  https://api.github.com/repos/{owner}/{repo}

# 2) README：不依赖文件名与分支，直接取渲染源文
curl -sS --fail -H 'Accept: application/vnd.github.raw' \
  https://api.github.com/repos/{owner}/{repo}/readme

# 3) 全量文件树：一次拿到所有路径，避免逐目录调用
curl -sS --fail -H 'Accept: application/vnd.github+json' \
  "https://api.github.com/repos/{owner}/{repo}/git/trees/{default_branch}?recursive=1"
```

要点：

- **不要硬编码 `main`**：`raw.githubusercontent.com/{owner}/{repo}/main/...` 对默认分支是
  `master` 的仓库会直接 404（如 `gin-gonic/gin`）。一律先读 `default_branch`。
- 匿名 API 限额为 **60 次/小时**，逐目录 `contents` 调用很容易耗尽额度，文件树接口一次即可。
- 文件树返回 `truncated: true` 时，改用 `git clone --depth 1 --filter=blob:none` 或按需读取子目录。
- 需要正文片段时再读 `raw` 文件，单文件只读前 100–200 行。

### 第三步：分析与结构化

- 目录解析要给出**分层职责、每层文件数量、关键文件用途、调用链路**，不能只贴一棵树。
- 架构解析要说明"为什么这样设计"，而不是罗列模块名。
- 所有数字（Star、版本、文件数、贡献者）都必须能追溯到本次采集结果；取不到就不写。

### 第四步：竞品研究

方法与输出格式见 @references/competitor-research.md。

硬性要求（细节在该文件）：

- 竞品必须**解决同一层次的问题**；跨领域方案只能进附录并注明定位差异。
- 常规情况 **3–5 个**：至少 2 个同领域直接竞品 + 至少 1 个不同设计哲学路线。
- 每个竞品都要有可点击的 GitHub 或官网链接，Star 数与数据日期能对上。
- 必须写"争议焦点"，呈现真实分歧而不是功能清单。

### 第五步：撰写

先列配图清单，再动笔：

- 每个核心章节最多 1 张必要图：架构图、流程图、界面截图、报错截图。
- 优先官方文档/仓库原图或真实运行截图；找不到合适图就用表格或文字说明。
- 图必须服务于解释，不为"看起来像图文"而配图；不用装饰图、占位图或生成图冒充官方图。
- 图下注明来源与许可，alt 写清这张图说明什么；图片放入 `{标题}/imgs/`，正文用相对路径引用。

- 按所选模板的章节骨架写，**允许按项目特征裁剪**（项目没有 CLI 就不要硬凑安装章节），
  但裁剪要在文首说明。
- 表格必须填满；宁可删章节，也不要留 `...`、`待补充`。
- 代码示例可直接运行，或明确标注所需环境；每个示例前有一句话说明它在做什么。
- 需要流程图时按 @references/mermaid-guide.md 判断，不强制。

### 第六步：自检

对照 @references/style-and-quality.md 的验收清单逐项检查，
重点确认：数据真实、章节完整、表格无空、示例可运行、竞品同领域且有链接；
每张图都有 alt、来源与许可，正文确实引用了它，且没有为配图而配图。

### 第七步：保存与报告

1. 取标题：用 H1 的核心词，去掉 `：` 或 `——` 后的副标题；保留 `C++`、`SpringBoot` 这类技术名里的
   `-`、`+`、`.`；替换 `/ \ : * ? " < > |`，控制在 30 字以内。目录名与文章文件名都用这个标题；
   重名时在两者后加 `-YYYYMMDD`。
2. 建目录：`mkdir -p "output/tech-article-writer/{标题}"`；有合格配图时再建 `imgs/`。
3. 文章写入 `{标题}/{标题}.md`；图片下载到 `{标题}/imgs/`，正文用相对路径 `imgs/xxx.png`，
   图片名用语义化英文（如 `architecture.png`），不用 `1.png`。
4. 用写文件工具把**完整** Markdown 落到磁盘，不能只在对话里展示。
5. **能执行就执行**：能编译就编译，能起服务就起，跑一次端到端（写入 → 检索 → 健康检查），
   把实测结果写进文末「验证状态」；跑不了就注明原因，不要写成"可运行"。
6. 保存后校验：每个 `imgs/` 引用都能命中；`imgs/` 里没有未被引用的文件；
   `wc -l`、`wc -c` 统计文章，`du -sh` 统计整个 bundle。
7. 报告 bundle 路径、文章行数/字节数、图片张数，并问一句是否需要调整。

## 硬性红线

1. 不编造 Star、版本、贡献者、性能数字；取不到就说明"数据获取失败"。
2. 不把不同领域的产品放进同一张对比表。
3. 不写"赋能/抓手/闭环/降维打击"这类黑话，不写"绝对/100%/完美"。
4. 不隐瞒关键限制，不写单向吹捧的软文，也不贬损竞品。
5. 不输出带 `...`、`待补充`、空单元格的半成品表格。
6. 不跳过保存步骤。
7. 不读取、不提交、不上传本地凭据或私有仓库内容。
8. 资料不足时降级并说明，而不是补全想象出来的细节。
9. 不把没跑过的代码称为"可运行"；未执行就在文末标注"未验证"及原因。
10. 不把不同文章的图片混在同一个 `imgs/` 目录；每篇文章的 `{标题}.md` 与 `imgs/` 放在同一 bundle 内。
11. 不为配图而配图；没有合适图片就不建 `imgs/`、不加引用，不用装饰图或占位图凑版面。

## 失败处理

| 情况 | 一线处理 | 仍失败 |
|:---|:---|:---|
| GitHub API 403 / 限流 | 查 `https://api.github.com/rate_limit`，改用 `gh` CLI 或 `git clone --depth 1` | 告知用户限额已用尽及恢复时间，请其提供 README |
| README 取不到 | 试 `/readme` 接口、仓库主页、官网文档 | 请用户粘贴 README 或核心文档 |
| 默认分支非 `main` | 读元数据里的 `default_branch` 后再拼 raw 地址 | 用文件树定位真实路径 |
| 项目过新/过小（Star < 50） | 竞品降到 1–2 个，文首说明"资料有限" | 说明不足以成文，建议换项目或补资料 |
| 用户要求"只写优点" | 说明本技能坚持中立，可写"亮点+适用边界" | 拒绝写纯软文 |
| 章节不适用于该项目 | 跳过并在文首说明原因 | 保留小节写明"不适用及原因" |
| 文章超出单次输出长度 | 分两段写：先章节大纲+前半，确认后补后半 | 压缩非核心章节，保留简介/安装/示例/对比 |

## 参考文件

| 文件 | 何时读 |
|:---|:---|
| @references/data-collection.md | 采集数据前；需要命令、限流策略、工具映射时 |
| @references/topic-tutorial.md | 主题是"技术 X 在 Y 中怎么用"时 |
| @references/competitor-research.md | 做竞品对比与选型矩阵前 |
| @references/template-review.md | 评测/混合视角写作前 |
| @references/template-tutorial.md | 教程视角写作前 |
| @references/mermaid-guide.md | 决定画流程图、或需要图表示例时 |
| @references/style-and-quality.md | 写作中与交付前自检 |
