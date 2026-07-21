---
name: github-issue-pr-triage
description: 开工实现前 triage GitHub issue、维护 issue 候选清单、或判断一个 issue/PR 是否已被覆盖时使用。通过读 issue/PR body、评论、GitHub timeline、递归链接、PR diff 和多关键词搜索，找出 linked PR、cross-reference、重复、closing reference 和相邻工作，避免重复已有 PR 或把已被覆盖的 issue 放进候选清单。若在 myanki/rush 工作区，候选和排除项落盘位置以 `docs/agents/rush-protocol.md` 和对应项目 README 为准。
---

# GitHub Issue/PR 查重 triage

**边界**：本 skill 管 GitHub issue/PR 查重方法和证据门槛。myanki 的 `index.md`、`triage-log.md`、task-id、hunter/worker/manager 流程和归档规则，以仓库 `docs/agents/rush-protocol.md`、`docs/agents/upstream-workflow.md` 和对应项目 README 为准。

## 核心规则

不要从 `gh issue view --comments`、issue-id 搜索、或单个关键词搜索就下"无相关 PR"的结论。GitHub 的 linked PR 和 cross-reference 可能只存在于 timeline 事件、不在普通评论里;覆盖某 issue 的 PR 常根本不提 issue 号。把 issue 标成可开工前,要查:issue body、评论、timeline/cross-reference、多关键词 PR 搜索结果,以及从每个 linked issue/PR 至少递归一跳。

## 血泪教训

- **issue-id 搜索必要但不充分。** #27921 搜 `27921` 没有 PR 结果,但根因搜索 `tool_choice required tool parser validate_json` 找到覆盖它的 open #35936。
- **model/parser/backend 措辞很重要。** #27118 搜 `27118` 没结果,但 `qwen3 thinking parser start token prompt` 找到覆盖它的 open #33866。
- **有 merge conflict / 测试挂 / 无 closing reference 的 PR**,只要 body/评论明确修了同一行为,仍算覆盖。记为 covered,别重复造轮子。
- **timeline cross-reference 可能跨仓库或指向小号 PR。** 别因为 PR 号比当前 upstream vLLM PR 号小很多就当噪音忽略。
- **PR body 可能高度相关却并未覆盖 issue。** 例:#36226 model-tested `UD-IQ2_M`,但它的 diff 加的是 GGUF I-Matrix MMQ kernel,没碰 #42734 点名的 repo-id/file-type 校验路径。body 证据和目标 bug 不一致时,先看 diff 再判覆盖。
- **closed PR 的评论可能藏决定性证据。** 例:#37118 被关是因为 commit `8189a15914ca48461acf106f126c58ef7e41c9ee` 让同样的 routed-experts/hybrid-KV fix 变得多余;目标 issue 该在 main 上重测再决定是否留 top。
- **merged 相邻 PR 改变基线。** 例:merged #41571 澄清/修了 draft `max_model_len` 初始化/日志后,#29945 不再是干净候选,除非 current main 复现出真实 KV/并发影响。
- **AI 生成的 issue 评论或粘贴的"解法"是 hypothesis,不是证据。** 只信 issue/PR body、maintainer 评论、diff、测试、commit,和你自己的复现。
- **搜索词要含语义变体,不只字面错误短语。** 例:搜 "dimension mismatch" 可能漏掉一个标题围绕根因 "Lk > Lv" 的 PR;从错误文本、数学/代码条件、模型名、backend、可能的变量名一起造搜索。
- **删项后提进 top 的替补也要深查。** 别从浅层"clean"扫描就填空 Top 3,要重跑完整的 issue/评论/timeline/PR/diff 协议。
- **跨 agent 的 review 文件是临时证据,不是权威源。** 对账后把持久结论并进主跟踪文档,删掉或明确标记 stale review artifact;否则旧的未核对段落会跟修正后的结论矛盾。

## 工作流

1. 确认 issue 仍 open 并全文读完:

```bash
gh issue view <N> --repo <owner>/<repo> --comments \
  --json number,title,state,url,body,comments
```

2. 查 GitHub timeline/cross-reference 事件。批量初筛至少看最近 100 条;正式开工时若 `pageInfo.hasPreviousPage=true`,用 `before: "<startCursor>"` 继续向前分页,直到 timeline 全覆盖或每个相关 linked item 都读过。

```bash
gh api graphql -f owner='<owner>' -f name='<repo-name>' -F number=<N> -f query='
query($owner:String!,$name:String!,$number:Int!){
  repository(owner:$owner,name:$name){
    issue(number:$number){
      timelineItems(last:100,itemTypes:[CROSS_REFERENCED_EVENT,CONNECTED_EVENT,REFERENCED_EVENT]){
        pageInfo { hasPreviousPage startCursor }
        nodes{
          __typename
          ... on CrossReferencedEvent {
            willCloseTarget
            source {
              __typename
              ... on PullRequest { number title state url }
              ... on Issue { number title state url }
            }
          }
          ... on ConnectedEvent {
            subject {
              __typename
              ... on PullRequest { number title state url }
              ... on Issue { number title state url }
            }
          }
        }
      }
    }
  }
}'
```

3. 跨所有 state 搜 PR,用一条必做的查询阶梯。别在 issue-id 搜索后就停。从 issue 标题、错误文本、model/parser/backend 名、文件/函数名、reporter 提的根因造搜索词:

```bash
gh pr list --repo <owner>/<repo> --state all --search "<N>"
gh pr list --repo <owner>/<repo> --state all --search "fixes #<N>"
gh pr list --repo <owner>/<repo> --state all --search "<function-or-file-name>"
gh pr list --repo <owner>/<repo> --state all --search "<error-message-or-keyword>"
gh pr list --repo <owner>/<repo> --state all --search "<model-or-parser> <backend-or-feature>"
gh pr list --repo <owner>/<repo> --state all --search "<root-cause terms from issue/comments>"
```

每个候选 issue,数据存在时至少跑 4 个非 id 搜索:

- 精确 error/assertion 或独特 log 行。
- 关键 function/file/class/API 名。
- model 家族 + parser/backend/feature 名,如 `qwen3 tool parser`、`MTP max_model_len`、`ngram prompt_lookup_min`。
- reporter 或 maintainer 评论里的根因短语,如 `tool_choice required fallback`、`prompt prefix think`。

4. 从 body、评论、timeline 或搜索找到的每个相关 PR,读 body、评论、closing reference:

```bash
gh pr view <PR_N> --repo <owner>/<repo> --comments \
  --json number,title,state,url,body,comments,closingIssuesReferences
```

5. 某相关 PR 看起来可能覆盖目标时,先看它改的文件或聚焦 diff 再判"直接覆盖"还是"相邻工作":

```bash
gh pr diff <PR_N> --repo <owner>/<repo> | rg "<target-function>|<target-error>|<target-file>|<model-or-quant-type>"
gh pr view <PR_N> --repo <owner>/<repo> --json files
```

6. 递归一跳:对 issue body、评论、timeline、PR body、PR 评论、或 `closingIssuesReferences` 里每个 linked issue/PR,读到能判定它对目标 issue 是覆盖/重复/取代/仅相关为止。

## 判定标准

- **标 covered、不开工也不留 top**:存在 open PR 带 `willCloseTarget=true`、`Closes/Fixes #<N>`、或 body/评论明确覆盖所报 bug。
- **即使 PR 不提 issue 号也标 covered**:只要 PR 标题/body/评论匹配同一根因和行为。
- **closed PR 是必读,不是自动放行。** closed PR 可能是重复、被拒方案、部分补丁,或"maintainer 想要别的解法"的有用证据。
- **merged 相邻 PR 当新基线。** merged PR 若修了/澄清了疑似路径,把 issue 降级,直到 current main 复现出剩余行为。
- **没明确覆盖的相邻 open PR 当风险,不自动排除。** 记清它们覆盖什么、目标为何仍可开工。
- **body 提同 model/benchmark 但 diff 碰别的层的 PR**,除非代码路径和行为匹配目标 issue,否则当相邻。
- **多人意见不一时**,收敛到直接证据支持的最窄结论:"covered"、"相邻风险"、"基线变了;重测 main"、或"仍可开工"。支撑某结论的 PR 评论/diff 被推翻后,别再保留更宽的结论。
- **候选清单要记证据**:"open #PR 会关此 issue"、"closed #PR 被拒因为…"、"相关 #PR 不覆盖 X"、或"timeline 已查;无覆盖 PR"。
- myanki rush 文档:covered 的 issue 进 `triage-log.md`,不进 `index.md`；其它仓库按本地候选机制记录。

## 候选清单的最低审计留痕

把 issue 加进/留在 top 前,留够本地证据让另一个 agent 能审你的结论:

- issue state 和最近一条有意义评论的日期。
- timeline/cross-reference 结果,含是否需要分页。
- 用过的 PR 搜索词,尤其非 id 搜索。
- 每个相关 open PR 及它为何覆盖/不覆盖。
- 每个看起来像修复尝试的相关 closed PR 及它为何不充分。

证据没采集就写 "not yet audited",别写"未见覆盖 PR"。

## 要避免的失败模式

- 只 grep 评论找 PR 号。
- 只搜 open PR;closed PR 评论常含 duplicate/fixed-by 链接。
- 读了 PR 描述却不读它评论。
- 忽略 `closingIssuesReferences`。
- 只搜 issue 号和 `fixes #N`。
- 漏掉描述同一 bug 却没链 issue 的 PR。
- 不搜 model/parser/backend 名和 reporter 的根因短语。
- 对活跃 issue 用 `timelineItems(first:100)` 而漏掉更晚的 linked PR。

## 真实事故(为何要全文通读而非 grep)

- **#42781**:CLOSED PR #43055 的第一条评论就写了 "duplicate of #42691";只读 PR 描述(没读评论)导致完整重复实现。
- **#37150**:issue 评论里直接贴了 PR 链接 #37246;grep 没捞到,只有全文通读才发现。
- **#42744**:open PR #42802 根本不在普通评论里;只有 GitHub timeline / cross-reference 显示 `willCloseTarget=true`。
