# Family Skills

[English](README.md) | **简体中文**

一套可复用的 `SKILL.md` 智能体技能集合，覆盖科研工作区管理、研究空白定位、低成本渐进式实验验证、文献综述整理、高水准技术博客写作以及高目标 AI 工程规划。

适用于所有支持目录式 `SKILL.md` 规范的 AI 编程 / 科研智能体（如 Antigravity、Codex、Claude Code、Pi 等）。

---

## 包含的 Skills

| Skill | 适用场景 | 核心能力 | 入口文件 |
| --- | --- | --- | --- |
| `workspace` | 工作区与项目组织 | 建立并维护结构清晰的科研工作区根目录，统一管理项目代码、论文库、隔离环境、模型权重、数据、实验记录、周报与博客草稿。 | [SKILL.md](skills/workspace/SKILL.md) |
| `research-gap-map` | 选题与研究定位 | 按优化杠杆与决策信号绘制领域图谱，检索近几个月的潜在撞车（scoop）工作，并从最接近论文的视角精准陈述尚未解决的空白。 | [SKILL.md](skills/research-gap-map/SKILL.md) |
| `research-idea-scout` | 科研方案与实验设计 | 基于原文机制评估研究问题、筛选公平基线（baseline）、设计可证伪的最小决定性实验，并依据实证结果迭代方案。 | [SKILL.md](skills/research-idea-scout/SKILL.md) |
| `idea-validation-ladder` | 阶梯式实证验证 | 遵循“先用最低成本获取决定性证据”原则，按日志重放、配对稠密指标、受控状态小测、Prompt vs 接口诊断、Oracle 校验与小规模试点逐级推进，确认后再扩展规模。 | [SKILL.md](skills/idea-validation-ladder/SKILL.md) |
| `research-review-template` | 机制分组文献综述 | 基于已有 Markdown 模板扩展出按核心机制分组的文献综述，保留必选论文、忠于原文的训练配方与原图，并在文末集中讨论迁移方案。 | [SKILL.md](skills/research-review-template/SKILL.md) |
| `technical-blog-writing` | 研究级技术博客写作 | 将论文、公式、实证审计与实验结果转化为 Anthropic + Physical Intelligence 风格的高可读技术文章；内置 3 类文体模板、统一视觉风格规范、自动化检查脚本（`scripts/check_blog.py`）与可复用静态博客模板套件（`assets/blog-template/`）。 | [SKILL.md](skills/technical-blog-writing/SKILL.md) |
| `ambitious-agent-scoping` | 项目规划与效率跃迁 | 打破人类时代的保守工期锚定，通过 Divide-by-30 约束审计、四层验证栈、前置止损/淘汰（kill）标准与 `IMPOSSIBLE.md` 边界记录，实现 10x–100x 有验证保障的产出。 | [SKILL.md](skills/ambitious-agent-scoping/SKILL.md) |

---

## 技能协作流程

```text
workspace
  └── 统一管理项目、论文、隔离环境、实验记录与写作草稿
        ├── research-gap-map ──▶ 锁定真实成本/失效点、绘制机制图谱、排查撞车、定义空白
        ├── research-idea-scout ──▶ 确定公平基线与可证伪机制，设计最小对照实验
        ├── idea-validation-ladder ──▶ 从零成本日志重放到小规模试点逐级验证
        ├── research-review-template ──▶ 产出按机制分组、忠于原文配方的文献综述
        └── technical-blog-writing ──▶ 将已核验的结果转化为结构严谨的技术博客

ambitious-agent-scoping
  └── 独立用于项目立项与路线图审计，去除历史遗留约束，让验证能力匹配更高目标
```

---

## 仓库目录结构

```text
family-skills/
├── README.md
├── README.zh-CN.md
└── skills/
    ├── ambitious-agent-scoping/   # SKILL.md, agents/, references/
    ├── idea-validation-ladder/    # SKILL.md, agents/, references/
    ├── research-gap-map/          # SKILL.md, agents/, references/
    ├── research-idea-scout/       # SKILL.md, agents/, references/
    ├── research-review-template/  # SKILL.md, agents/, assets/, references/
    ├── technical-blog-writing/    # SKILL.md, agents/, assets/, references/, scripts/
    └── workspace/                 # SKILL.md, agents/, references/
```

---

## 安装方式

### 方式一：给 AI 智能体的一句话安装提示词

将以下提示词直接复制发送给你的智能体：

```text
请从 https://github.com/JoeSun-421/family-skills 安装全部 skills 到当前智能体支持的用户级 skills 目录中。

1. 先根据当前智能体的本地文档或配置确认正确的 skills 目录；如有明确的用户偏好优先遵循；若无法确定目标路径，请先询问我而不要猜测。
2. 将仓库默认分支下载或克隆到临时暂存目录（需要时复用本机已有的 GitHub 认证）；如遇权限拒绝请停止并说明授权方法，切勿要求我在聊天中粘贴密码、Token 或私钥。
3. 查看 README.md，并识别 skills/ 下所有包含 SKILL.md 的一级子目录（当前包括 workspace、research-gap-map、research-idea-scout、idea-validation-ladder、research-review-template、technical-blog-writing 和 ambitious-agent-scoping）。
4. 将每个完整的 skill 目录（包含 references/、scripts/、assets/、agents/ 等子目录）直接安装到目标 skills 目录下，不要多套一层仓库根目录或 skills/ 目录，并保持原有说明与相对路径不变。
5. 若某个 skill 已存在且内容完全一致则保持原样；若存在差异，覆盖前先在 skills 发现目录之外做好带时间戳的备份并报告备份路径；不要改动其他无关的 skills。
6. 校验每个已安装 skill 的 frontmatter（name 与 description 合法且 name 与目录名一致），以及所有相对路径引用均可正常解析；如智能体内置校验工具请一并运行。
7. 清理临时暂存目录，并按文档方式刷新 skill 发现列表。最后汇报安装清单、绝对路径、源 commit 与校验结果，并明确说明是否需要重载或重启生效。

仅在现有权限范围内完成下载、安装与校验，不要修改无关配置或发布任何内容。
```

### 方式二：通过 Git 手动安装

```bash
git clone https://github.com/JoeSun-421/family-skills.git /tmp/family-skills
# 将 <AGENT_SKILLS_DIR> 替换为你所用智能体的用户级 skills 目录
# 例如 ~/.gemini/config/skills、~/.codex/skills、~/.claude/skills 或 ~/.pi/agent/skills
mkdir -p <AGENT_SKILLS_DIR>
cp -R /tmp/family-skills/skills/* <AGENT_SKILLS_DIR>/
rm -rf /tmp/family-skills
```

---

## 使用示例

```text
使用 $workspace 在我指定的位置建立新的科研工作区根目录，统一存放项目代码、论文、隔离环境、模型、数据、实验运行记录、周报和博客草稿。

使用 $research-gap-map 梳理该领域降低这一成本的主要方法，检索近三个月是否有撞车工作，并针对最接近的论文写出研究空白陈述。

使用 $research-idea-scout 对照最接近的相关工作评估这个研究问题，并设计能够证伪假设的最小公平实验。

使用 $idea-validation-ladder 从我现有的实验日志出发逐级验证这个想法，到小规模试点为止；如需更长时间运行请先询问我。

使用 $research-review-template 将我的带批注 Markdown 扩展为 3–4 个机制类别、6–8 篇经原文核验的论文综述，保留必选论文并在文末集中讨论迁移。

使用 $technical-blog-writing 将这些笔记和已核验的实验结果整理成一篇逻辑清晰的技术博客草稿，并检查来源、配图与公式渲染。

使用 $ambitious-agent-scoping 用 Divide by 30 方法审计当前路线图，识别验证与决策瓶颈，并制定前置的保留/淘汰标准。
```
