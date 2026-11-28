# 优质 AI Agent Skill 仓库清单

> 全网调研整理（数据核验日期：2026-09-11，GitHub API 实测）
> 覆盖：官方范本 / 工程开发 / 前端设计 / 科研数据 / 中文场景 / 视频制作 / 营销增长 / 写作创作 / 聚合导航 / 发现平台 / 工具链

## 目录

- [快速使用](#快速使用)
- [S 档精选（行业公认）](#s-档精选行业公认)
- [全量清单（按分类）](#全量清单按分类)
- [避坑清单](#避坑清单)
- [调研口径](#调研口径)

## 快速使用

大多数 Skill 可通过官方 CLI 一行安装：

```bash
npx skills add <owner>/<repo>   # 经 skills.sh（Vercel 官方）安装
```

或手动克隆到 Agent 的技能目录（如 Claude Code 的 `~/.claude/skills` 或项目 `.claude/skills`）。

## S 档精选（行业公认）

| 仓库 | Star | 用途 | 地址 |
|---|---|---|---|
| anthropics/skills | 175.7k | Anthropic 官方示例库，SKILL.md 写法黄金参考 | https://github.com/anthropics/skills |
| obra/superpowers | 285k | agentic 软件开发方法论（TDD/调试/brainstorming） | https://github.com/obra/superpowers |
| pbakaus/impeccable | 67k | 反"AI 味设计"检测（61 条确定性规则） | https://github.com/pbakaus/impeccable |
| vercel-labs/agent-skills | 31k | Vercel 官方前端/设计 skill | https://github.com/vercel-labs/agent-skills |
| agentskills/agentskills | 25k | SKILL.md 开放标准规范站 | https://github.com/agentskills/agentskills |
| remotion-dev/skills | 4.5k | Remotion 官方视频 skill（React 代码渲染） | https://github.com/remotion-dev/skills |
| calesthio/OpenMontage | 56.7k | 开源 agentic 视频生产完整管线 | https://github.com/calesthio/OpenMontage |
| coreyhaines31/marketingskills | 49.5k | 营销领域第一大 skill 集 | https://github.com/coreyhaines31/marketingskills |

## 全量清单（按分类）

### 官方范本

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| anthropics/skills | Anthropic 官方示例库，文档处理四件套 | https://github.com/anthropics/skills | 175.7k | `npx skills add anthropics/skills` 或装到技能目录；依赖 pandoc+LibreOffice+Node |
| agentskills/agentskills | SKILL.md 开放标准规范站 | https://github.com/agentskills/agentskills | 25k | 阅读官网/仓库文档学习 frontmatter 与渐进式加载规范 |

### 工程开发

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| obra/superpowers | 软件开发方法论（TDD/调试/并行子 agent） | https://github.com/obra/superpowers | 285k | 安装到 skills 目录；简单任务可只摘子 skill |
| mattpocock/skills | TypeScript 实战 skill | https://github.com/mattpocock/skills | 259k | `npx skills add mattpocock/skills` |
| addyosmani/agent-skills | Web 性能/工程实践 | https://github.com/addyosmani/agent-skills | 93k | `npx skills add addyosmani/agent-skills` |
| thedotmack/claude-mem | 跨会话持久化记忆 | https://github.com/thedotmack/claude-mem | 93.7k | 按 README 安装 |
| vercel-labs/agent-browser | token 高效浏览器自动化 CLI | https://github.com/vercel-labs/agent-browser | 42.4k | 按 README 安装 CLI |
| hashicorp/agent-skills | Terraform/IaC | https://github.com/hashicorp/agent-skills | 864 | `npx skills add hashicorp/agent-skills` |
| DeadInternetStudios/100x-engineer-skill | 先规划再编码,完成前用测试与形式化验证把关的工程技能集 | https://github.com/DeadInternetStudios/100x-engineer-skill | 763 | 按 README 安装(npm 全局安装后运行 100x install) |
| microsoft/skills | Azure/SDK 生态 | https://github.com/microsoft/skills | 3k | `npx skills add microsoft/skills` |

### 前端设计

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| pbakaus/impeccable | 反"AI 味设计"检测 | https://github.com/pbakaus/impeccable | 67k | `npx impeccable install` |
| vercel-labs/agent-skills | 前端/设计审计（100+ 规则） | https://github.com/vercel-labs/agent-skills | 31k | `npx skills add vercel-labs/agent-skills` |
| uxkero/anydesign | 分析图片/网站/Figma 生成 design.md | https://github.com/uxkero/anydesign | 184 | 配 Figma MCP 使用 |

### 科研数据

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| K-Dense-AI/scientific-agent-skills | 170+ 科研 skill（基因组/药物发现/知识图谱） | https://github.com/K-Dense-AI/scientific-agent-skills | 44.4k | `npx skills add K-Dense-AI/scientific-agent-skills`；只认官方 org |

### 中文场景

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| JimLiu/baoyu-skills | 宝玉维护，国内技术栈 | https://github.com/JimLiu/baoyu-skills | 25.8k | `npx skills add JimLiu/baoyu-skills` |
| larksuite/cli | 飞书官方 CLI（17 个 skill） | https://github.com/larksuite/cli | 17.1k | 安装 lark-cli；非飞书用户价值低 |

### 视频制作

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| calesthio/OpenMontage | agentic 视频生产完整管线 | https://github.com/calesthio/OpenMontage | 56.7k | clone 后按 README 配置各视频模型 API |
| remotion-dev/skills | Remotion 官方（代码渲染视频） | https://github.com/remotion-dev/skills | 4.5k | `npx skills add remotion-dev/skills` |
| A-cat-with-carrots/OnlyShot | 中文 AI 短剧工业流水线 | https://github.com/A-cat-with-carrots/OnlyShot | — | clone 后读 jimeng-failure-modes.md；依赖 dreamina CLI |
| JuneYaooo/awesome-ai-media-skills-cn | 中文 AI 视频+自媒体索引 | https://github.com/JuneYaooo/awesome-ai-media-skills-cn | — | 按分类浏览，注意可用状态标注 |
| cyuanxv/ai-mandrama-skills | 中文 AI 漫剧端到端 | https://github.com/cyuanxv/ai-mandrama-skills | — | clone 按 README 跑通；极早期 |
| scotti1i/seedance-2.0-superprompt | Seedance 提示词 LINT/FIX | https://github.com/scotti1i/seedance-2.0-superprompt | 11 | LINT 打分，FIX 自动重写 |
| songguoxs/seedance-prompt-skill | 自然语言→Seedance 中文提示词 | https://github.com/songguoxs/seedance-prompt-skill | — | 安装后按 10 大能力调用 |
| 6missedcalls/video-editing-skill | ffmpeg+whisper 自动剪辑 | https://github.com/6missedcalls/video-editing-skill | — | 装 ffmpeg+whisper 后导入 SKILL.md |
| Jarad-z/ugc-video-skill | 三模型能力对比参考 | https://github.com/Jarad-z/ugc-video-skill | — | 参考对比表选模型 |
| zhaihao118/Micro-Drama-Skills | OnlyShot 上游灵感 | https://github.com/zhaihao118/Micro-Drama-Skills | — | 参考即可，直接看 OnlyShot |
| bryanwhl/ffmpeg-video-editor | 自然语言→ffmpeg | https://github.com/bryanwhl/ffmpeg-video-editor | — | 三件套装一个即可 |
| MastroMimmo/ffmpeg-skill | 自然语言→ffmpeg | https://github.com/MastroMimmo/ffmpeg-skill | — | 三件套装一个即可 |
| maxazure/video-editing-skill | 自然语言→ffmpeg | https://github.com/maxazure/video-editing-skill | — | 三件套装一个即可 |
| doany-ai/skills | Veo 3.1 i2v 参考实现 | https://github.com/doany-ai/skills | — | 参考实现（一方称） |

### 营销增长

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| coreyhaines31/marketingskills | CRO/文案/SEO/增长 30+ skill | https://github.com/coreyhaines31/marketingskills | 49.5k | `npx skills add coreyhaines31/marketingskills` |
| OpenClaudia/openclaudia-skills | 34 个技术 SEO skill | https://github.com/OpenClaudia/openclaudia-skills | 688 | 配 SemRush/Ahrefs API key |
| thatrebeccarae/claude-marketing | 56 个营销 skill（Ads 检查） | https://github.com/thatrebeccarae/claude-marketing | 136 | 按 SKILL.md 决策树使用 |

### 写作创作

| Skill | 用途 | 地址 | Star | 使用方法 |
|---|---|---|---|---|
| danjdewhurst/story-skills | 英文小说写作+一致性检查 | https://github.com/danjdewhurst/story-skills | 215 | 按 init→character→plot→revision 流程 |
| alonegg/novel-suite | 中文长篇小说套件（写法引擎+37 维校稿） | https://github.com/alonegg/novel-suite | — | 投喂样本→抽文风→37 维校稿 |

### 聚合导航

| Skill | 用途 | 地址 | Star |
|---|---|---|---|
| ComposioHQ/awesome-claude-skills | 分类最系统（11 大类） | https://github.com/ComposioHQ/awesome-claude-skills | 74.8k |
| hesreallyhim/awesome-claude-code | 生态最全导航 | https://github.com/hesreallyhim/awesome-claude-code | 53.9k |
| sickn33/agentic-awesome-skills | 可装 plugin bundle | https://github.com/sickn33/agentic-awesome-skills | 46.3k |
| github/awesome-copilot | GitHub 官方，偏 Copilot | https://github.com/github/awesome-copilot | 38.9k |
| VoltAgent/awesome-agent-skills | 微软 Azure 分语言 skill | https://github.com/VoltAgent/awesome-agent-skills | 34.1k |
| alirezarezvani/claude-skills | 380+ skill 全家桶 | https://github.com/alirezarezvani/claude-skills | 25.8k |
| libukai/awesome-agent-skills | 中文双语指南 | https://github.com/libukai/awesome-agent-skills | 5.1k |
| bergside/awesome-design-skills | 设计垂直 67 个 skill | https://github.com/bergside/awesome-design-skills | 2.7k |

### 发现平台

| 平台 | 用途 | 地址 | 说明 |
|---|---|---|---|
| skills.sh | Vercel 官方发现/安装 | https://skills.sh | `npx skills add owner/repo`，按安装量排序，首选 |
| skillsmp.com | 穷举搜索 320 万 SKILL.md | https://skillsmp.com | 不认证质量，装前必审 |
| localskills.sh | 中立评测博客 | https://localskills.sh | 适合横向对比 |
| ClawHub | OpenClaw 官方技能市场（5700+） | https://hub.openclaw.ai | 仅 OpenClaw 生态；只装官方签名 publisher；曾曝恶意投放事件 |

### 工具链

| 工具 | 用途 | 地址 | Star |
|---|---|---|---|
| anthropics/claude-cookbooks | skill 创建与评估 notebook | https://github.com/anthropics/claude-cookbooks | 52.6k |
| vercel-labs/skills | npx skills 官方 CLI | https://github.com/vercel-labs/skills | 31.3k |

## 避坑清单

以下仓库高频出现在搜索结果中，但实测有问题，**不建议安装**：

| 仓库/类型 | 实测情况 |
|---|---|
| ThibautMelen / munir-abbasi 等 antigravity-awesome-skills 镜像 | 0⭐/0 fork，README 却吹"1900+ skills"，AI 批量生成的 SEO 农场 |
| vivy-yi/awesome-skills | 1⭐，引用 star 数据严重失实 |
| YuAICode/ai-skills | 1⭐，自称"36 个 battle-tested 中文 skill" |
| krzemienski/claude-code-skills-factory | 0⭐，69 个 prompt 预设模板工厂 |
| "Karpathy Skills"（multica-ai 版） | 非 Karpathy 本人仓库，第三方整理已停更 |
| garrytan/gstack | 官方仓库已 404，网上 fork 来路不明 |
| skillsmp 上 seo/tts/voiceover 类目 | 大量套壳第三方 API 的 prompt 模板（SKILL.md 中 curl 占比 >50% 即 wrapper） |
| "AI 短剧量产"营销博客附带仓库 | star <50 且 commit 集中 1-2 天 = 营销稿 |

**识别套路**：① star 数与宣称收录量严重不匹配；② README 模板雷同（"The Ultimate Collection of..."）；③ fork 为 0 但创建时间很新。

## 调研口径

- 特指 **SKILL.md 开放标准**（agentskills.io）生态下的 Agent Skill 仓库，不含 MCP server、Claude Code 插件市场、纯 agent 框架。
- 筛选标准：GitHub star × 最近 commit 活跃度 × 跨社区重复推荐次数 × License 清晰度 × 非 SEO 农场。
- 数据日期：2026-09-11，star 数为 GitHub API 实测；标注"—"的仓库未取得可靠 star 数据或为个人项目。
- 完整多维表格见飞书文档（配套交付）。
