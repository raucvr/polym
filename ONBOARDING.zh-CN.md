# Polym 新人 Onboarding 指南

最后更新：2026-12-28

这份指南写给刚加入团队的 SA 新人。目标是让你今天就能把 Polym 跑起来，知道 wiki 在哪里、skills 怎么用、这个 repo 该从哪里读起。更细的贡献流程放在后半段，等你要改 skill 或提 PR 时再看。

## 5 分钟理解 Polym

Polym 不是单个 skill，而是一套团队 skill 包管理器、registry 和贡献流程。它把多个 Claude Code skills 组织成可安装、可版本化、有人维护的目录。

你可以把它理解成三层：

- 使用层：`polym` CLI 负责安装、更新、列出和检查 skills。
- 能力层：`skills/` 下面每个目录都是一个可独立安装的 skill，例如会议总结、IM digest、客户 brief、SA Wiki 查询。
- 治理层：`manifest.yaml`、`profiles/`、`CODEOWNERS`、`tools/lint.sh` 保证每个 skill 有 owner、有版本、有 stage、有基本测试文件。

新人第一天最该记住的是：

- 想上手：先装 `profile:sa-mvp`。
- 想找帮助：在 Claude Code 里说 `help`，会触发 `polym-help`。
- 想让 Codex 也能发现这些 skills：运行 `polym install-codex all`。注意：`install-codex`、`update-codex` 这些 Codex 命令目前只在本仓库（fork）的 CLI 里，上游 `byteplus-sa/polym` 的 CLI 还没有；用上游的 CLI 运行会报 `Unknown command`。要用这些 Codex 命令，就从本 fork 克隆安装，写法和下文的安装命令相同，只是仓库地址换成本 fork：`git clone https://github.com/raucvr/polym.git ~/.local/share/polym && ~/.local/share/polym/install.sh --profile sa-mvp`（`~/.local/share/polym` 已经存在时 `git clone` 会报错停下，要先把旧目录移走再运行）。
- 想查团队知识：问 “SA wiki / knowledge base / 客户档案 / 查一下客户” 之类的问题，会走 `polym-sa-wiki`。
- 想初始化自己的本地知识库：说 `set up my local wiki` 或 `初始化本地 wiki`。

## 第一天下手 Checklist

1. 确认 GitHub 访问方式。

   `byteplus-sa/polym` 是公开仓库，直接 `git clone` 就能拉取，clone 和 install 都不需要 token、SSH key 或 collaborator 权限。只有当你要往这个仓库推送分支时，才需要 repo owner 给你写权限。

2. 安装 Polym。

   直接用 HTTPS clone，不需要任何凭据：

   ```bash
   git clone https://github.com/byteplus-sa/polym.git ~/.local/share/polym \
     && ~/.local/share/polym/install.sh --profile sa-mvp
   ```

   `~/.local/share/polym` 是安装脚本自己的默认位置。这个 clone 要留着：`polym` 命令是指向它的软链，skills 也是从它安装和更新的，所以不要放在 `/tmp`。

   `--profile sa-mvp` 只装 SA 日常最小集合：团队 wiki、会议总结、IM digest、C360 看板、客户 brief、本地 wiki 初始化和 onboarding help。不加 `--profile` 的话，安装脚本会把所有非实验性、未废弃的 skill 都装上。

   可选：如果你已经配置了 GitHub CLI 或 SSH key，也可以用它们 clone，效果一样：

   ```bash
   gh repo clone byteplus-sa/polym ~/.local/share/polym
   # 或
   git clone git@github.com:byteplus-sa/polym.git ~/.local/share/polym
   ```

   然后同样运行 `~/.local/share/polym/install.sh --profile sa-mvp`。

3. 确认 `polym` 命令可用。

   如果 `~/.local/bin` 不在 PATH：

   ```bash
   # zsh
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc

   # bash（macOS）
   echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bash_profile && source ~/.bash_profile
   ```

   然后检查：

   ```bash
   polym list
   polym doctor
   ```

4. 配好 Lark 访问。

   很多 SA skills 需要通过 `lark-cli` 读会议、文档、IM 或 wiki。需要先装 Node.js 16 以上，然后用 `npm install -g @larksuite/cli` 安装（提供 `lark-cli` 命令），再配置并登录：

   ```bash
   lark-cli config init
   lark-cli auth login
   ```

   `lark-cli config init` 会问 App ID、App Secret 和 brand：App ID 和 App Secret 向团队要；brand 选 `lark`（默认是 `feishu`，要改）。

   验证：

   ```bash
   lark-cli im +chat-search --query "test" --as user
   ```

5. 在 Claude Code 里问一句：

   ```text
   help
   ```

   这会触发 `polym-help`，它是 repo 内置的新人引导 skill。

6. 如果你也使用 Codex，把 skills 同步到 Codex。这两条命令需要本 fork 的 CLI，上游的 CLI 还没有（见「5 分钟理解 Polym」一节的说明）。

   ```bash
   polym install-codex all
   polym list --codex-installed
   ```

   Codex 安装位置是 `~/.codex/skills/`。安装时会给每个 Codex 副本加一段兼容说明，用来把 Claude Code 工具名映射成 Codex 的命令、文件和子任务能力。

7. 可选但推荐：初始化个人本地 wiki。

   在 Claude Code 里说：

   ```text
   Set up my local wiki
   ```

   默认位置通常是 `~/sa-wiki`。团队 wiki 是共享知识库；个人本地 wiki 用来沉淀你自己的私有材料和工作上下文。

## Wiki 怎么用

Polym 里有两类 wiki 能力：

- `polym-sa-wiki`：团队共享知识库，物理上是 Lark Wiki + Bitable。它支持查询客户、主题、SOP、历史沉淀，也负责安全地提交知识更新。
- `polym-local-wiki-init`：初始化你的本地 LLM wiki，创建 `raw/`、`wiki/entities/`、`wiki/concepts/`、`wiki/interactions/` 等目录。

关键规则：

- 查询团队知识时，默认走 `polym-sa-wiki`。复杂问题会同时看 SA Wiki、Lark 消息和 BytePlus 官方文档，再综合回答。
- 写团队知识时，必须走 `write_queue`。不要直接更新 wiki 页面。
- 本地 wiki 已存在时，相关 skill 会按规范静默维护本地副本；没有本地 wiki 时，系统会询问一次是否创建。
- 写入前要做脱敏检查。不要提交 AK/SK、token、密码、客户 PII、L4 文档全文等敏感内容。
- 查到有价值但 wiki 里缺失的信息时，应该沉淀回知识库，而不是让答案只留在聊天窗口。

日常知识流大致是这样：

```mermaid
flowchart LR
  lark["Lark 群聊 / P2P"] --> im["polym-im-digest"]
  meetings["Lark VC / Minutes"] --> meeting["polym-meeting-summary"]
  c360["C360 用量看板"] --> dashboard["polym-dashboard-watch"]
  docs["Lark 文档 / 官方文档"] --> ingest["polym-lark-doc-ingest"]

  im --> sawiki["polym-sa-wiki\n团队知识库"]
  meeting --> sawiki
  dashboard --> sawiki
  ingest --> sawiki

  im --> local["个人本地 wiki\n存在时静默维护"]
  meeting --> local
  ingest --> local

  sawiki --> brief["polym-customer-brief\n会前客户 brief"]
  local --> brief
  sawiki --> answer["日常问答 / 客户档案 / SOP 查询"]
```

图里的 `polym-lark-doc-ingest` 不在 `sa-mvp` 里，文档入库需要单独安装：`polym install polym-lark-doc-ingest`。

常用问法：

```text
查一下客户 Acme 最近有什么进展
What do we know about Seedance quotas?
帮我把这条信息归档到 wiki
整理昨天的会议
给我一份 Acme 的会前 brief
```

## Repo 地图

这个仓库的核心结构如下：

```mermaid
flowchart TB
  repo["polym/"]

  readme["README.md\n入口与路由手册"]
  contributing["CONTRIBUTING.md\n新增或修改 skill 的流程"]
  codeowners["CODEOWNERS\n路径 owner 与 review 归属"]
  registry["registry.yaml\n自动生成的 catalog 索引"]

  skills["skills/\n所有 skill 源码"]
  template["skills/_template/\n新 skill 模板"]
  skilldir["skills/polym-name/\nSKILL.md + manifest.yaml + tests"]

  profiles["profiles/\n可安装的 skill bundle"]
  samvp["profiles/sa-mvp.yaml\nSA 日常最小集合"]
  evalprofile["profiles/eval.yaml\n评测与 benchmark 集合"]

  core["core/\n共享契约与 UX 标准"]
  signal["signal-envelope.schema.json\n客户信号写入结构"]
  localux["local-wiki-ux.md\n本地 wiki 交互规范"]

  cli["cli/polym\n安装、更新、发布 CLI"]
  tools["tools/\nlint 与 registry 构建脚本"]
  github[".github/\nPR review 与自动化工作流"]

  repo --> readme
  repo --> contributing
  repo --> codeowners
  repo --> registry
  repo --> skills
  repo --> profiles
  repo --> core
  repo --> cli
  repo --> tools
  repo --> github

  skills --> template
  skills --> skilldir
  profiles --> samvp
  profiles --> evalprofile
  core --> signal
  core --> localux
```

目录怎么看：

| 路径 | 你应该怎么理解 |
|---|---|
| `README.md` | 总入口。新人安装、agent 路由、repo 概念都在这里。 |
| `CONTRIBUTING.md` | 改 skill 或新增 skill 前必读。 |
| `skills/` | 每个子目录是一个 skill。主要看 `SKILL.md` 和 `manifest.yaml`。 |
| `skills/_template/` | 新建 skill 时复制或通过 `polym new` 使用的模板。 |
| `profiles/` | skill bundle。新人优先看 `sa-mvp`，评测同学看 `eval`。 |
| `core/` | 跨 skill 的共享规则。改这里影响大，需要谨慎。 |
| `cli/` | `polym` 命令本体。 |
| `tools/` | 本地校验和 registry 构建。 |
| `registry.yaml` | 自动生成，不要手改。 |
| `.github/` | PR review、CI 和自动化。 |
| `CODEOWNERS` | 谁负责 review 哪些路径。 |

安装位置：

| Runtime | 路径 |
|---|---|
| Claude Code | `~/.claude/skills/<skill-name>/` |
| Codex | `~/.codex/skills/<skill-name>/` |

一个标准 skill 目录通常长这样：

```text
skills/polym-example/
├── SKILL.md          # Claude Code 运行时读到的指令
├── manifest.yaml     # 版本、owner、依赖、触发词、IO contract
├── CHANGELOG.md      # 版本变更记录
├── references/       # 长文档，按需加载
├── scripts/          # 可执行辅助脚本
└── tests/smoke.sh    # 最小可运行测试
```

## 常用 Skill 分组

### SA MVP：新人优先安装

`profiles/sa-mvp.yaml` 当前包含：

- `polym-sa-wiki`：团队知识库读写。
- `polym-meeting-summary`：整理 Lark 会议和 Minutes。
- `polym-im-digest`：整理昨天的 IM 消息。
- `polym-dashboard-watch`：查询 C360 客户用量看板。
- `polym-local-wiki-init`：初始化个人本地 wiki。
- `polym-customer-brief`：会前客户情报 brief。
- `polym-help`：Polym 新人帮助。

第一天的安装步骤已经装过这一组。以后要重装：

```bash
polym install profile:sa-mvp
```

### Eval / Benchmark

`profiles/eval.yaml` 面向模型评测，包含：

- 图片/视频生成：Gemini、GPT Image、Seedream、Seedance、Sora、Veo。
- Gemini 图片/视频打分。
- eval SQLite DB、评测编排、报告生成、prompt optimizer。
- Seed LLM / Seedance / Seedream GTM 分析。

安装：

```bash
polym install profile:eval
```

### 实验性工具

`stage: experimental` 的 skill 不会被 profile 默认安装，通常用于还在验证或依赖上游不稳定的能力。需要时可以显式安装：

```bash
polym install polym-meeting-recorder
```

实验性 skill 会随仓库变化，这里不逐个列名字。用 `polym list` 看每个 skill 的 stage。

## 改 Skill / 提 PR 最短路径

如果你只是使用 Polym，先不用读这一节。等你要新增或修改 skill 时，再按这个顺序来。

1. 先读 `README.md` 和 `CONTRIBUTING.md`。

2. 判断你改的是哪类内容：

   - 新增或修改 skill：看 `CONTRIBUTING.md`。
   - 改 profile：看 `profile.schema.yaml` 和 `profiles/sa-mvp.yaml`。
   - 改共享契约：看 `core/`，并找 owner 确认。
   - 改 CLI：看 `cli/README.md` 和 `cli/polym`。

3. 新建 skill 用模板，不要从空目录开始。

   ```bash
   polym new my-skill
   ```

   CLI 会自动使用 `polym-` 前缀，生成 `skills/polym-my-skill/`。

4. 先写 `manifest.yaml`，再写 `SKILL.md`。

   `manifest.yaml` 是治理源头，必填字段有 5 个：

   - `name`
   - `version`
   - `stage`
   - `owners`
   - `description_for_install`

   建议填 `triggers`（触发词；lint 用它检查和其他 skill 有没有冲突）。如果 skill 依赖其他工具或会产生客户相关输出，再声明 `depends_on` 和 `io_contract`。

5. 不要跨 skill 读文件。

   一个 skill 不应该读取另一个 skill 目录下的 `references/` 或脚本。跨 skill 协作应该通过 CLI、外部 binary 或 `core/` 里的共享 schema。

6. 加最小 smoke test，并自己跑一遍。

   ```bash
   bash skills/polym-my-skill/tests/smoke.sh
   ```

   `tests/smoke.sh` 应该能在没有真实 secret 的情况下快速通过。CI 不会替你跑它：CI 只跑 `tools/lint.sh`，而 lint 只检查这个文件在不在。

7. 跑 lint。

   ```bash
   bash tools/lint.sh polym-my-skill   # 只查这一个 skill
   bash tools/lint.sh                  # 全仓，含触发词冲突检查
   ```

8. 版本和 changelog 要同步。

   ```bash
   polym bump polym-my-skill 0.2.0
   ```

   然后编辑 `CHANGELOG.md`，说明变化。

9. 建分支、按路径 `git add`、开 PR。

   ```bash
   git switch -c feat/polym-my-skill
   git add skills/polym-my-skill/
   git commit -m "feat(polym-my-skill): describe the change"
   git push -u origin feat/polym-my-skill
   ```

   然后在 GitHub 上对这个分支开 PR（装了 GitHub CLI 的话可以用 `gh pr create`）。`origin` 是你 clone 的仓库；没有写权限的话，先 fork，再推到自己的 fork。

   只 `git add` 你改的路径，不要用 `git add -A` 或 `git add .`，也不要直接推 `main`。`registry.yaml` 不用手改，也不用放进 PR：它由 `tools/build-registry.sh` 生成，仓库的 CI（`.github/workflows/lint.yml`）配置为在改动合并到 `main` 之后重建它。

## 常用命令速查

```bash
# 查看
polym list
polym list --installed
polym doctor

# 安装
polym install profile:sa-mvp
polym install profile:eval
polym install polym-sa-wiki
polym install-codex all          # Codex 命令目前只在本 fork 的 CLI 里

# 更新
polym self-update
polym update
polym update profile:sa-mvp
polym update-codex               # 同上

# 开发
polym new my-skill
polym bump polym-my-skill 0.2.0
bash skills/polym-my-skill/tests/smoke.sh
bash tools/lint.sh polym-my-skill
bash tools/lint.sh
```

## 入职时容易踩的小坑

- `registry.yaml` 是自动生成索引，不要手动编辑，也不用放进 PR。
- `tools/lint.md` 仍写着 lint 未实现，但当前 `tools/lint.sh` 已经可以运行。
- `stage: experimental` 的 skill 不会通过 profile 默认安装，但可以显式安装。
- `polym install-codex all` 会把实验性 skill 也装进 Codex，方便完整发现本地 catalog；使用前仍要看具体 skill 的依赖和状态。
- `profiles/` 只能包含 `beta` 或 `stable` skill，不能包含 `experimental`。
- 改 `core/` 的影响范围最大，尤其是 `signal-envelope.schema.json`，要找 owner 评审。
- 写团队知识必须走 `write_queue`，不要直接更新 wiki 页面。
- `SKILL.md` 是 runtime prompt，`manifest.yaml` 是治理 metadata。两者职责不同，名字和版本要保持一致。

## 你今天的推荐路线

1. 把 `profile:sa-mvp` 装好，跑通 `polym doctor`。
2. 在 Claude Code 里说 `help`，快速过一遍内置引导。
3. 问一次 SA Wiki，例如：

   ```text
   查一下客户档案怎么维护
   ```

4. 初始化本地 wiki：

   ```text
   Set up my local wiki
   ```

5. 跑一次你最需要的日常 skill：

   ```text
   给我一份某客户的会前 brief
   ```

   或：

   ```text
   帮我总结一下昨天的会
   ```

6. 如果你要改仓库，再读 `CONTRIBUTING.md`，从 `polym new` 或目标 skill 的 `SKILL.md` 开始。
