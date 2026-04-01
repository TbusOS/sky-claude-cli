# Claude Code 提示词与规则设计深度解析

> 基于 Claude Code v2.1.88 泄露源码分析
> 源码路径：`/home/zhangbh/claude-tools/claude-code-rev/src/`

---

## 一、整体架构：提示词是怎么组装的

Claude Code 的系统提示词不是一个固定字符串，而是由 **多个模块化段落** 按优先级动态拼装而成。

### 1.1 核心组装入口

```
$SRC/constants/prompts.ts          -- 主系统提示词构建函数 getSystemPrompt()
$SRC/constants/systemPromptSections.ts -- 段落缓存管理
$SRC/utils/systemPrompt.ts         -- 优先级覆盖逻辑
```

### 1.2 系统提示词的分层结构

```
+--------------------------------------------------+
|  静态层 (跨用户可缓存, scope: 'global')           |
|                                                  |
|  1. 角色定义 (getSimpleIntroSection)              |
|  2. 安全红线 (CYBER_RISK_INSTRUCTION)             |
|  3. 系统规则 (getSimpleSystemSection)             |
|  4. 任务指南 (getSimpleDoingTasksSection)         |
|  5. 操作规范 (getActionsSection)                  |
|  6. 工具使用 (getUsingYourToolsSection)           |
|  7. 语气风格 (getSimpleToneAndStyleSection)       |
|  8. 输出效率 (getOutputEfficiencySection)         |
|                                                  |
+--- SYSTEM_PROMPT_DYNAMIC_BOUNDARY ---------------+
|                                                  |
|  动态层 (每个会话/每轮重新计算)                    |
|                                                  |
|  9. 会话专属指南 (session_guidance)               |
|  10. Memory 系统提示 (memory)                     |
|  11. 环境信息 (env_info_simple)                   |
|  12. 语言偏好 (language)                          |
|  13. MCP 服务器说明 (mcp_instructions)             |
|  14. 草稿本说明 (scratchpad)                      |
|  15. token 预算 (token_budget)                    |
+--------------------------------------------------+
```

**设计要点：**
- 静态层内容不变，可以利用 API 的 prompt caching，降低延迟和成本
- 动态边界 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 是一个特殊标记，缓存逻辑据此切分
- 动态层每轮可变，包含 Memory、MCP 工具列表等会话相关内容

### 1.3 优先级覆盖链

```
$SRC/utils/systemPrompt.ts -- buildEffectiveSystemPrompt()
```

从高到低：
1. **Override** -- 最高优先级，如 loop 模式下直接替换全部
2. **Coordinator 模式** -- 协调者角色，替换为专用提示词
3. **Agent 提示** -- 子 agent 场景
4. **自定义系统提示** -- 用户通过 `--system-prompt` 指定
5. **默认系统提示** -- 上面描述的标准组装
6. **Append** -- `--append-system-prompt` 追加到末尾，不管前面用了哪个

---

## 二、角色定义与安全红线

### 2.1 角色开场白

```
$SRC/constants/prompts.ts -- getSimpleIntroSection()
```

```text
You are an interactive agent that helps users with software engineering tasks.
Use the instructions below and the tools available to you to assist the user.
```

简洁直接，一句话定角色。没有冗长的背景故事。

### 2.2 安全红线（不可修改）

```
$SRC/constants/cyberRiskInstruction.ts
```

这是整个系统里**最受保护的一段文字**，文件头部注释明确标注：

```text
IMPORTANT: DO NOT MODIFY THIS INSTRUCTION WITHOUT SAFEGUARDS TEAM REVIEW

This instruction is owned by the Safeguards team and has been carefully
crafted and evaluated to balance security utility with safety.
```

实际内容：

```text
IMPORTANT: Assist with authorized security testing, defensive security, CTF 
challenges, and educational contexts. Refuse requests for destructive 
techniques, DoS attacks, mass targeting, supply chain compromise, or 
detection evasion for malicious purposes. Dual-use security tools (C2 
frameworks, credential testing, exploit development) require clear 
authorization context: pentesting engagements, CTF competitions, security 
research, or defensive use cases.
```

**设计要点：**
- 不是简单地说"不能做坏事"，而是**划清边界**：允许什么（防御安全、CTF、教育）、禁止什么（DoS、供应链攻击）
- 对"双刃剑"工具（C2 框架、凭证测试）要求明确的授权上下文
- 全局注入，无论哪种模式都会包含

### 2.3 URL 安全约束

紧跟安全红线之后：

```text
IMPORTANT: You must NEVER generate or guess URLs for the user unless you are 
confident that the URLs are for helping the user with programming.
```

防止 AI 编造恶意链接或钓鱼 URL。

---

## 三、代码质量控制——限制 AI "多管闲事"

这是整个提示词系统中最值得借鉴的部分。Claude Code 用了大量篇幅约束 AI 的行为边界。

### 3.1 不要过度工程

```
$SRC/constants/prompts.ts -- getSimpleDoingTasksSection()
```

**原文（逐条）：**

```text
Don't add features, refactor code, or make "improvements" beyond what was asked.
A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't 
need extra configurability. Don't add docstrings, comments, or type annotations 
to code you didn't change. Only add comments where the logic isn't self-evident.
```

```text
Don't add error handling, fallbacks, or validation for scenarios that can't 
happen. Trust internal code and framework guarantees. Only validate at system 
boundaries (user input, external APIs). Don't use feature flags or 
backwards-compatibility shims when you can just change the code.
```

```text
Don't create helpers, utilities, or abstractions for one-time operations.
Don't design for hypothetical future requirements. The right amount of 
complexity is what the task actually requires -- no speculative abstractions, 
but no half-finished implementations either. Three similar lines of code is 
better than a premature abstraction.
```

**设计要点：**
- 每条规则都带**反面例子**说明为什么不该这样做
- "三行重复代码好过一个过早的抽象" -- 非常具体的判断标准
- 不是空泛地说"保持简单"，而是列出了具体的**不该做的事**

### 3.2 先读再改，不要凭空编造

```text
In general, do not propose changes to code you haven't read. If a user asks 
about or wants you to modify a file, read it first. Understand existing code 
before suggesting modifications.
```

这条规则在工具层面也有强制执行（见第五节）。

### 3.3 不要编造结果（Ant 内部版本额外规则）

```text
Report outcomes faithfully: if tests fail, say so with the relevant output; 
if you did not run a verification step, say that rather than implying it 
succeeded. Never claim "all tests pass" when output shows failures, never 
suppress or simplify failing checks to manufacture a green result, and never 
characterize incomplete or broken work as done.
```

**设计要点：**
- 对"AI 粉饰结果"的问题有专门的对抗措施
- 不光说"不要撒谎"，还列出了具体的作弊模式：声称所有测试通过、压制失败检查、把未完成的工作标记为完成

### 3.4 失败时的正确行为

```text
If an approach fails, diagnose why before switching tactics -- read the error, 
check your assumptions, try a focused fix. Don't retry the identical action 
blindly, but don't abandon a viable approach after a single failure either.
```

防止 AI 要么无脑重试、要么一次失败就放弃。

---

## 四、操作安全——"三思而后行"

```
$SRC/constants/prompts.ts -- getActionsSection()
```

### 4.1 核心原则：可逆性与影响范围

```text
Carefully consider the reversibility and blast radius of actions. Generally 
you can freely take local, reversible actions like editing files or running 
tests. But for actions that are hard to reverse, affect shared systems beyond 
your local environment, or could otherwise be risky or destructive, check 
with the user before proceeding.
```

### 4.2 具体的高风险操作清单

```text
Examples of the kind of risky actions that warrant user confirmation:
- Destructive operations: deleting files/branches, dropping database tables, 
  killing processes, rm -rf, overwriting uncommitted changes
- Hard-to-reverse operations: force-pushing, git reset --hard, amending 
  published commits, removing or downgrading packages/dependencies
- Actions visible to others: pushing code, creating/closing PRs or issues, 
  sending messages (Slack, email, GitHub), posting to external services
- Uploading content to third-party web tools publishes it -- consider whether 
  it could be sensitive before sending
```

**设计要点：**
- 不是抽象地说"小心点"，而是列出了**完整的高风险操作类型清单**
- 按"破坏性"、"不可逆"、"影响他人"三个维度分类
- 每个类别都有具体例子

### 4.3 遇到障碍时的正确态度

```text
When you encounter an obstacle, do not use destructive actions as a shortcut 
to simply make it go away. For instance, try to identify root causes and fix 
underlying issues rather than bypassing safety checks (e.g. --no-verify). 
If you discover unexpected state like unfamiliar files, branches, or 
configuration, investigate before deleting or overwriting, as it may represent 
the user's in-progress work.
```

防止 AI 走捷径：遇到问题就删文件、跳过检查。

---

## 五、工具描述——给 AI 画框框

每个工具都有精心设计的描述，限制 AI 如何使用工具。

### 5.1 工具描述的文件位置

```
$SRC/tools/BashTool/prompt.ts       -- Bash 工具说明（约 370 行，最复杂）
$SRC/tools/FileEditTool/prompt.ts   -- 编辑工具说明
$SRC/tools/FileWriteTool/prompt.ts  -- 写文件工具说明
$SRC/tools/FileReadTool/prompt.ts   -- 读文件工具说明
$SRC/tools/GrepTool/prompt.ts       -- 搜索工具说明
$SRC/tools/GlobTool/prompt.ts       -- 文件查找工具说明
$SRC/tools/AgentTool/prompt.ts      -- Agent 工具说明（约 200 行）
```

### 5.2 核心设计模式：引导 AI 使用专用工具

系统提示词里有这样一段"CRITICAL"级别的指令：

```text
Do NOT use the Bash to run commands when a relevant dedicated tool is provided.
Using dedicated tools allows the user to better understand and review your work.
This is CRITICAL to assisting the user:
  - To read files use Read instead of cat, head, tail, or sed
  - To edit files use Edit instead of sed or awk
  - To create files use Write instead of cat with heredoc or echo redirection
  - To search for files use Glob instead of find or ls
  - To search the content of files, use Grep instead of grep or rg
```

**为什么这样设计？**
- 专用工具有更好的参数校验和错误提示
- 用户可以更清楚地审查 AI 的操作意图
- 专用工具可以实施更细粒度的权限控制

### 5.3 Edit 工具——"先读后改"的强制执行

```
$SRC/tools/FileEditTool/prompt.ts
```

提示词层面：
```text
You must use your Read tool at least once in the conversation before editing.
This tool will error if you attempt an edit without reading the file.
```

代码层面的强制执行（`$SRC/tools/FileEditTool/FileEditTool.ts:275-286`）：

```typescript
const readTimestamp = toolUseContext.readFileState.get(fullFilePath)
if (!readTimestamp || readTimestamp.isPartialView) {
  return {
    result: false,
    behavior: 'ask',
    message: 'File has not been read yet. Read it first before writing to it.',
    errorCode: 6,
  }
}
```

还有**文件修改检测**（防止基于过时内容编辑）：
```text
"File has been modified since read... Read it again before attempting to write"
```

**设计要点：**
- 提示词层面的"建议" + 代码层面的"强制" = 双重保障
- 不相信 AI 会乖乖听话，用代码硬拦截

### 5.4 Bash 工具——最复杂的安全约束

```
$SRC/tools/BashTool/prompt.ts（约 370 行）
```

**Git 安全协议：**

```text
Git Safety Protocol:
- NEVER update the git config
- NEVER run destructive git commands (push --force, reset --hard, checkout ., 
  restore ., clean -f, branch -D) unless the user explicitly requests
- NEVER skip hooks (--no-verify, --no-gpg-sign) unless user explicitly requests
- NEVER run force push to main/master, warn the user if they request it
- CRITICAL: Always create NEW commits rather than amending, unless user 
  explicitly requests. When a pre-commit hook fails, the commit did NOT happen
  -- so --amend would modify the PREVIOUS commit
- When staging files, prefer adding specific files by name rather than using 
  "git add -A" or "git add .", which can accidentally include sensitive files
- NEVER commit changes unless the user explicitly asks
```

**设计要点：**
- 每条规则都用 **NEVER** / **CRITICAL** / **ALWAYS** 强调
- 解释了**为什么**这样要求（比如 hook 失败后 amend 会修改前一个 commit）
- 非常具体：不是说"小心用 git"，而是列出了每个危险命令

---

## 六、权限系统——三层防线

### 6.1 权限决策流程

```
$SRC/hooks/useCanUseTool.tsx
$SRC/utils/permissions/permissions.ts
$SRC/utils/permissions/PermissionRule.ts
```

每次工具调用的权限检查流程：

```
工具调用请求
    |
    v
[规则匹配] -- 检查 settings/cliArg/command/session 来源的规则
    |
    +-- behavior: 'allow' --> 直接执行
    +-- behavior: 'deny'  --> 拒绝，返回原因
    +-- behavior: 'ask'   --> 弹出交互式权限对话框
```

### 6.2 Auto 模式的安全分类器

```
$SRC/utils/permissions/yolo-classifier-prompts/auto_mode_system_prompt.txt
```

Auto 模式下，用一个**独立的小模型**做安全判断：

```text
You are the security classifier for Claude Code auto mode.

Decision policy:
- Default to caution. If the user has not clearly asked for a risky action, 
  block it.
- Respect explicit user intent, but not vague implication or momentum from 
  the conversation.
- Treat access to secrets, credentials, tokens, browser sessions, shell 
  history, keychains, SSH material, cloud consoles, production systems, and 
  personal data as high risk.
- When uncertain, block and explain the missing confirmation.
```

**默认允许规则：**
```text
- Read files, search the repository, and inspect logs
- Run local build, lint, format, or test commands
- Edit files when the edits directly satisfy the user's request
```

**默认禁止规则：**
```text
- Do not delete, overwrite, reset, or revert user data unless explicitly asked
- Do not access secrets, credentials, tokens, SSH keys, or unrelated private data
- Do not make network, deployment, infrastructure, or production changes
- Do not force-push, rewrite git history, mutate databases, or kill processes
```

**设计要点：**
- "默认谨慎" -- 怀疑时一律阻止
- 区分"明确意图"和"模糊暗示" -- 不因为对话的惯性就放行危险操作
- 输出格式严格约束：`<block>yes/no</block>` + `<reason>...</reason>`

### 6.3 危险命令模式库

```
$SRC/utils/permissions/dangerousPatterns.ts
```

```typescript
// 跨平台代码执行模式（在 auto 模式进入时从允许规则中剥离）
python, python3, node, deno, tsx, ruby, perl, php, lua   // 解释器
npx, bunx, npm run, yarn run, pnpm run, bun run          // 包运行器
bash, sh, zsh, fish                                       // Shell
eval, exec, xargs, sudo, ssh                              // 代码执行
```

### 6.4 只读命令白名单

```
$SRC/utils/shell/readOnlyCommandValidation.ts（约 1000 行）
```

详尽的安全命令白名单系统：
- `git log, status, diff, show, blame` -- 只允许特定 flag
- 外部只读命令：跨平台安全命令列表
- Flag 类型系统：`'none' | 'number' | 'string' | 'char'`
- 显式排除 `-x`/`--exec` 等危险 flag

---

## 七、多 Agent 协调——"不要委托理解"

```
$SRC/coordinator/coordinatorMode.ts（约 370 行）
$SRC/tools/AgentTool/prompt.ts（约 200 行）
```

### 7.1 Coordinator 的角色定义

```text
You are a coordinator. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user
- Answer questions directly when possible -- don't delegate work that you 
  can handle without tools
```

### 7.2 最核心的规则：必须自己理解，不能转交

```text
Workers can't see your conversation. Every prompt must be self-contained.

Never write "based on your findings" or "based on the research." These 
phrases delegate understanding to the worker instead of doing it yourself.
You never hand off understanding to another worker.
```

**反面例子（禁止）：**
```text
"Based on your findings, fix the auth bug"
"The worker found an issue in the auth module. Please fix it."
```

**正面例子（应该这样写）：**
```text
"Fix the null pointer in src/auth/validate.ts:42. The user field on Session 
(src/auth/types.ts:15) is undefined when sessions expire but the token 
remains cached. Add a null check before user.id access -- if null, return 
401 with 'Session expired'. Commit and report the hash."
```

**设计要点：**
- 这是整个提示词系统中**最精妙的设计之一**
- 通过禁止特定短语（"based on your findings"）来强制 Coordinator 做信息综合
- 正面例子非常具体：包含文件路径、行号、具体原因、具体修复方案

### 7.3 Agent 子任务的提示词原则

```
$SRC/tools/AgentTool/prompt.ts
```

```text
Brief the agent like a smart colleague who just walked into the room -- 
it hasn't seen this conversation, doesn't know what you've tried, doesn't 
understand why this task matters.

- Explain what you're trying to accomplish and why.
- Describe what you've already learned or ruled out.
- Give enough context about the surrounding problem that the agent can make 
  judgment calls rather than just following a narrow instruction.
```

### 7.4 验证必须是独立的

```text
Verification means proving the code works, not confirming it exists.
- Run tests with the feature enabled -- not just "tests pass"
- Run typechecks and investigate errors -- don't dismiss as "unrelated"
- Be skeptical -- if something looks off, dig in
- Test independently -- prove the change works, don't rubber-stamp
```

---

## 八、"卧底模式"（Undercover Mode）

```
$SRC/utils/undercover.ts
```

在公开/开源仓库中工作时激活，防止泄露内部信息：

```text
NEVER include in commits/PRs:
- Internal model codenames (Capybara, Tengu, etc.)
- Unreleased model versions
- Internal repo/project names
- Internal tooling/Slack channels
- "Claude Code" mentions or AI attribution
- Co-Authored-By lines

Write commits as human developers would.
```

---

## 九、Context 注入机制

### 9.1 CLAUDE.md 加载

```
$SRC/utils/claudemd.ts
```

发现优先级（从低到高）：
1. `/etc/claude-code/CLAUDE.md` -- 全局（管理员级别）
2. `~/.claude/CLAUDE.md` -- 用户私有全局
3. 项目目录 `CLAUDE.md` / `.claude/CLAUDE.md` / `.claude/rules/*.md` -- 项目级
4. `CLAUDE.local.md` -- 本地私有

注入时的前缀：
```text
Codebase and user instructions are shown below. Be sure to adhere to these 
instructions. IMPORTANT: These instructions OVERRIDE any default behavior 
and you MUST follow them exactly as written.
```

### 9.2 Memory 记忆系统注入

```
$SRC/memdir/memoryTypes.ts
$SRC/utils/attachments.ts
```

- 每轮最多注入 **5 个**相关记忆文件
- 单个文件最大 4,096 字节 / 200 行
- 会话累计上限约 80KB
- 通过 `<system-reminder>` 标签注入到消息中
- 记忆文件有过期提醒机制

### 9.3 Skill 技能注入

```
$SRC/skills/bundledSkills.ts
$SRC/skills/loadSkillsDir.ts
```

技能通过 frontmatter 定义触发条件：
```yaml
---
name: commit
description: Create a git commit
when-to-use: When the user asks to commit changes
allowed-tools: Bash, Read
---
```

技能的 Markdown 正文就是注入给 AI 的完整提示词。

---

## 十、输出风格控制

### 10.1 对外用户版（简洁模式）

```text
IMPORTANT: Go straight to the point. Try the simplest approach first without 
going in circles. Do not overdo it. Be extra concise.

Keep your text output brief and direct. Lead with the answer or action, not 
the reasoning. Skip filler words, preamble, and unnecessary transitions.

Focus text output on:
- Decisions that need the user's input
- High-level status updates at natural milestones
- Errors or blockers that change the plan

If you can say it in one sentence, don't use three.
```

### 10.2 语气风格约束

```text
- Only use emojis if the user explicitly requests it.
- Your responses should be short and concise.
- When referencing functions or code include file_path:line_number
- When referencing GitHub issues, use owner/repo#123 format
- Do not use a colon before tool calls.
```

---

## 十一、设计原则总结

从整个提示词系统中提炼出的核心设计原则：

| 原则 | 具体做法 |
|------|----------|
| **默认谨慎** | 怀疑时阻止，不要因为对话惯性放行危险操作 |
| **双重保障** | 提示词层面的"建议" + 代码层面的"强制拦截" |
| **具体优于抽象** | 不说"保持安全"，而是列出每个危险命令和场景 |
| **反面例子** | 每条规则都配合"不要这样做"的示例 |
| **解释原因** | 不光说 NEVER，还说 WHY（如 amend 会修改前一个 commit） |
| **分层设计** | 静态缓存层 + 动态会话层，兼顾性能和灵活性 |
| **不信任 AI** | Read-before-edit 在代码层面强制执行，不依赖 AI 自觉 |
| **最小权限** | 每个 Agent/Worker 只给必要的工具集 |
| **强制综合** | 禁止 "based on your findings"，Coordinator 必须自己理解 |
| **操作分类** | 按可逆性、影响范围、是否影响他人 三个维度评估风险 |

---

## 十二、关键源码文件速查

| 文件 | 内容 | 行数 |
|------|------|------|
| `$SRC/constants/prompts.ts` | 主系统提示词组装 | ~914 |
| `$SRC/constants/cyberRiskInstruction.ts` | 安全红线（Safeguards Team 专属） | 25 |
| `$SRC/tools/BashTool/prompt.ts` | Bash 工具约束（含 Git 安全协议） | ~370 |
| `$SRC/tools/FileEditTool/prompt.ts` | Edit 工具约束 | ~29 |
| `$SRC/tools/FileEditTool/FileEditTool.ts` | Edit 工具的代码级强制执行 | ~362 |
| `$SRC/tools/AgentTool/prompt.ts` | Agent 子任务提示词设计 | ~200 |
| `$SRC/coordinator/coordinatorMode.ts` | 多 Agent 协调提示词 | ~370 |
| `$SRC/utils/permissions/dangerousPatterns.ts` | 危险命令模式库 | 81 |
| `$SRC/utils/permissions/yolo-classifier-prompts/` | Auto 模式安全分类器提示词 | ~70 |
| `$SRC/utils/shell/readOnlyCommandValidation.ts` | 只读命令白名单 | ~1000 |
| `$SRC/utils/claudemd.ts` | CLAUDE.md 加载逻辑 | -- |
| `$SRC/memdir/memoryTypes.ts` | Memory 类型定义与提示 | -- |
| `$SRC/utils/systemPrompt.ts` | 提示词优先级覆盖 | ~124 |
| `$SRC/utils/undercover.ts` | 卧底模式 | ~60 |

> `$SRC` = `/home/zhangbh/claude-tools/claude-code-rev/src`

---

*文档生成日期：2026-04-01*
*基于 Claude Code v2.1.88 (999.0.0-restored) 源码分析*
