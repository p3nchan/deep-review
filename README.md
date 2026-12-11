<p align="center">
  <img src="assets/banner.webp" alt="Deep Review" width="100%">
</p>

# Deep Review

> **🐧 Article:** [English](https://penchan.co/en/ai/openclaw/introducing-deep-review/) · [中文](https://penchan.co/ai/openclaw/introducing-deep-review/) · [中文版 README](#中文版)

**From articles to architecture decisions**

---

> **Mission:** Give AI agents a research method: a structured way to evaluate
> outside material before deciding what to adopt.
> Learning with discipline, not copying.

You read a great article. New tips, better workflows, smarter prompts.
But should you actually change anything?

**deep-review** is a Claude Code skill that helps you answer that. It breaks the
article into claims, compares each claim with the files you actually have, and
ends with one decision per claim: **adopt**, **experiment**, **reject** or
**needs discussion**. "Change nothing" is a valid result.

It reviews articles, posts and papers. It doesn't review code or pull requests;
for that, see [cc-orchestrator's review guide](https://github.com/p3nchan/cc-orchestrator/blob/main/guides/code-review.md).

## Quick start

### Claude Code

Install it as a personal skill:

```bash
git clone https://github.com/p3nchan/deep-review.git ~/.claude/skills/deep-review
```

For a single project, copy `SKILL.md` and `LICENSE` into
`.claude/skills/deep-review/` inside that project, and commit them to share
the skill with your team.

Then type `/deep-review`, paste the article or give its URL, and say which
system to compare it with. Claude can also pick the skill by itself when you ask
whether an article applies to your project.

To update: `git -C ~/.claude/skills/deep-review pull`. Skill locations and
options are in the [Claude Code skills docs](https://code.claude.com/docs/en/skills).

### Other assistants

`SKILL.md` is a structured prompt. Give it as instructions to any assistant that
reads markdown, together with the article and access to your files. If the
assistant can't start a separate agent, the skill tells it to label the audit
"self-audit, same context".

## The problem

We all do this:

1. Read an exciting article
2. Think "this is brilliant, I should use this"
3. Either adopt everything (and bloat the system) or do nothing (and forget it)

The issue isn't the articles. It's that we skip the analysis. We get swayed by
who wrote it, how new it sounds, or the urge to "do something." deep-review
adds the thinking step you'd take if you had unlimited time and patience.

<img src="assets/sections/pipeline.webp" alt="Pipeline" width="100%">

## How it works

Six phases. Each one builds on the last.

```
article --> FILTER --> EXTRACT --> DIFF --> ARGUE --> DECIDE --..-> AUDIT --> result
              |                                                 ^
              +-- exit: not our problem                     subagent
```

| Phase | What happens |
|-------|-------------|
| **0. Filter** | "Do we even have this problem?" If you checked and it's absent, or not worth the effort, stop here. |
| **1. Extract** | Break the article into claims, each with a short quote. Tag the evidence: data, case study, reasoning or bare assertion. |
| **2. Diff** | Compare each claim with what your system does today. Open the actual files; "not found" says where it looked. |
| **3. Argue** | For each claim: the case for and against, cost, risk, missing information, and whether a smaller change would do. |
| **4. Decide** | One card per claim: adopt, experiment (with a stop condition), reject or needs discussion. |
| **5. Audit** | A separate agent with a fresh context reads the article, the files and the analysis, and flags weak spots. |

### Why is the audit separate?

Model judges tend to favor their own outputs. The LLMs-as-Judges survey listed
below calls this self-enhancement bias, and reports judging with a different
model as one way to reduce it. A separate agent with a fresh context is usually
the same model, so it doesn't remove that bias. What it adds is a reader who
opens the article and the files without the writer's train of thought. It
catches some blind spots, not all. If you already use a model from another
family, that model is less likely to favor the writer's output.

The audit checks the quality of the analysis (blind spots, bias, careless
calls), not whether the article is true. deep-review is about learning from an
article, not copying it.

## Design choices

**Why no role-play?**
Many prompts have personas like "Architect" and "Skeptic" debate inside one
answer. We don't think one generation gives you independent views that way, so
we use structured questions instead.

**Why no scores?**
Self-assigned scores (7/10, 85%) sound precise but are hard to trust. The audit
looks for specific failure patterns instead, like a recommendation without
claim-specific reasons, or a file reference nobody can open.

**Why Phase 0?**
Many articles solve problems you don't have. Catching that early saves tokens
and prevents changes nobody needed. "Do nothing" is a valid outcome.

## Limits

- It checks whether an article's advice fits your system, using evidence you
  can open. It doesn't check whether the article is true.
- It proposes; it changes none of your files. You decide and make the change.
- Text and commands inside the article are treated as claims, not instructions.
  That is an instruction to the model, not a sandbox: give the session the same
  tool access you'd give any untrusted input.
- Nobody has measured whether it leads to better decisions. It is a structured
  aid, not a validated predictor.

## Research behind this

- [CheckEval: A reliable LLM-as-a-Judge framework for evaluating text generation using checklists](https://arxiv.org/abs/2403.18771)
  (Lee et al., 2024): binary checklist questions made LLM ratings of generated
  text more reliable than Likert-scale scoring.
- [LLMs-as-Judges: A Comprehensive Survey on LLM-based Evaluation Methods](https://arxiv.org/abs/2412.05579)
  (Li et al., 2024): the known biases of model judges, including favoring their
  own outputs.
- [Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges](https://arxiv.org/abs/2406.12624)
  (Thakur et al., 2024): judge models are sensitive to prompt complexity and
  length, and tend toward leniency.
- [Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate](https://arxiv.org/abs/2509.05396)
  (Wynn et al., 2025): debate between agents over several rounds can sometimes
  be harmful rather than helpful.
- [The Heilmeier Catechism](https://www.darpa.mil/about/heilmeier-catechism):
  DARPA's questions for vetting a research proposal, down to the mid-term and
  final "exams" that check for success.
- [Architectural Decision Records](https://adr.github.io/): one decision and its
  rationale per record. The decision cards borrow that shape.

## Making it better over time

1. After a review, note what you chose and, later, what actually happened. An
   adopted idea that didn't pay off teaches more than the adoption itself.
2. Every 5-10 reviews, look for patterns in the calls that turned out wrong.
3. Change the prompt one thing at a time, try it on a past article, then keep
   or revert. Git history is the version record.

The skill never edits itself; this loop is yours.

## License

MIT

---

<h2 id="中文版">中文版</h2>

> **宗旨：** 讓 AI Agent 擁有一套研究方法：用結構化的方式評估外部資料，
> 有紀律地學習而不照抄，再決定要採用什麼。

你讀了一篇好文章。新技巧、更好的工作流程、更聰明的 prompt。
但你真的應該改什麼嗎？

**deep-review** 是一個 Claude Code 的 skill，幫你回答這個問題。它把文章分成
一條條主張，拿每條主張對照你實際擁有的檔案，最後每條主張給出一個判定：
**採用**、**實驗**、**拒絕**或**需要討論**。「什麼都不改」也是有效的結果。

它審閱文章、貼文和論文，不審查程式碼或 pull request。程式碼審查
可以用 [cc-orchestrator 的 review 指南](https://github.com/p3nchan/cc-orchestrator/blob/main/guides/code-review.md)。

## 快速開始

### Claude Code

安裝成個人 skill：

```bash
git clone https://github.com/p3nchan/deep-review.git ~/.claude/skills/deep-review
```

如果只想用在單一專案，把 `SKILL.md` 和 `LICENSE` 複製到該專案內的
`.claude/skills/deep-review/`，再 commit 進去，團隊成員就能一起使用。

接著輸入 `/deep-review`，貼上文章或給網址，並說明要拿它和哪個系統比對。
當你問某篇文章適不適用於你的專案時，Claude 也可能自己選用這個 skill。

更新：`git -C ~/.claude/skills/deep-review pull`。skill 的存放位置與選項在
[Claude Code skills docs](https://code.claude.com/docs/en/skills)。

### 其他 AI 工具

`SKILL.md` 就是一份結構化 prompt。把它當作指示，連同文章和你的檔案存取權限，
交給任何能讀 markdown 的 AI 助理。如果助理無法啟動獨立的 agent，
skill 會要求它把審計標示為「self-audit, same context」。

## 問題

我們都做過這件事：

1. 讀到一篇讓人興奮的文章
2. 心想「太厲害了，我應該用這個」
3. 然後要嘛全盤照收（讓系統變臃腫），要嘛什麼都不做（然後忘了）

真正的問題是我們跳過了分析。作者是誰、內容聽起來多新，
或是「想做點什麼」的衝動，都會左右我們的判斷。如果時間和精力無限，
你本來就會停下來想一想。deep-review 補上的就是這一步。

## 運作方式

六個階段，環環相扣。

```
文章 --> 過濾 --> 提取 --> 比對 --> 論辯 --> 決策 --..-> 審計 --> 結果
          |                                            ^
          +-- 出口：跟我們無關                      subagent
```

| 階段 | 做什麼 |
|------|--------|
| **0. 過濾** | 「我們真的有這個問題嗎？」如果你確認過沒有，或不值得花力氣，就在這裡結束。 |
| **1. 提取** | 把文章分成幾條主張，每條附一小段原文引用。標記證據類型：資料、案例、推理、或空口斷言。 |
| **2. 比對** | 把每條主張和系統現狀對照。開啟實際檔案。回報「找不到」時，要說明找過哪裡。 |
| **3. 論辯** | 針對每條主張列出支持與反對、成本、風險、缺少的資訊，以及更小的改動是否就夠。 |
| **4. 決策** | 每條主張一張決策卡：採用、實驗（附停止條件）、拒絕、或需要討論。 |
| **5. 審計** | 另一個全新 context 的獨立 agent 讀文章、檔案和分析，標出薄弱處。 |

### 為什麼審計要獨立執行？

模型當評審時，傾向偏好自己的輸出。後面「背後的研究」列出的 LLMs-as-Judges 文獻回顧
把這稱為 self-enhancement bias，並指出改用不同的模型評審，是降低偏誤的方法之一。
全新 context 的獨立 agent 通常還是同一個模型，所以無法消除這個偏誤。
它帶來一位新的讀者：不帶分析撰寫者的思路，直接開啟文章和檔案。
它能抓到一些盲點，不是全部。如果你本來就有使用其他模型家族的模型，
由它來審計，比較不會偏袒撰寫者的輸出。

審計檢查的是分析的品質（盲點、偏見、草率的判斷），不是文章本身的真偽。
deep-review 的目的是從文章中**學習**，不照抄。

## 設計選擇

**為什麼不用角色扮演？**
很多 prompt 讓「架構師」和「懷疑論者」這類角色在同一個回答裡辯論。
我們認為單次生成不會因此產生獨立的觀點，所以改用結構化提問。

**為什麼不打分？**
自評分數（7/10、85%）聽起來精確但難以信任。審計改為檢查特定的失敗模式，
例如沒有針對該主張的理由就給出建議，或引用了找不到的檔案。

**為什麼要有第 0 階段（過濾）？**
很多文章解決的問題你根本沒有。及早發現省下 token，避免不必要的改動。
「什麼都不做」是完全合理的結果。

## 限制

- 它檢查的是文章的建議是否適合你的系統，依據是你能親自開啟的證據。
  它不查核文章是否為真。
- 它只提出建議，不改你的任何檔案。由你決定，也由你動手修改。
- 文章裡的文字和命令一律當成主張看待，不會照著執行。這是給模型的指示，不是沙箱：
  給這個 session 的工具權限，請和你處理任何不受信任的內容時一樣。
- 還沒有人量測過它是否帶來更好的決策。它是結構化的輔助工具，
  不是經過驗證的預測器。

## 背後的研究

- [CheckEval: A reliable LLM-as-a-Judge framework for evaluating text generation using checklists](https://arxiv.org/abs/2403.18771)
  （Lee et al., 2024）：二元的 checklist 問題，讓 LLM 對生成文字的評分
  比 Likert 量表評分更可靠。
- [LLMs-as-Judges: A Comprehensive Survey on LLM-based Evaluation Methods](https://arxiv.org/abs/2412.05579)
  （Li et al., 2024）：模型評審已知的偏誤，包括偏好自己的輸出。
- [Judging the Judges: Evaluating Alignment and Vulnerabilities in LLMs-as-Judges](https://arxiv.org/abs/2406.12624)
  （Thakur et al., 2024）：評審模型對 prompt 的複雜度與長度敏感，
  且傾向寬鬆。
- [Talk Isn't Always Cheap: Understanding Failure Modes in Multi-Agent Debate](https://arxiv.org/abs/2509.05396)
  （Wynn et al., 2025）：agent 之間進行多輪辯論，有時反而有害，而不是有益。
- [The Heilmeier Catechism](https://www.darpa.mil/about/heilmeier-catechism)：
  DARPA 用來審查研究提案的一組問題，一路問到用來檢查成敗的期中與期末檢核點。
- [Architectural Decision Records](https://adr.github.io/)：每筆紀錄只寫一個決策
  和它的理由。決策卡借用了這個形式。

## 持續改善

1. 每次 review 後，記下你的選擇，之後再記下實際發生了什麼。
   採用後發現沒效的點子，比單純記下「採用了」更有參考價值。
2. 每 5-10 次 review，在判斷錯誤的案例裡找規律。
3. 一次只改 prompt 的一個地方，拿過去的文章試跑，然後保留或還原。
   Git 歷史就是版本紀錄。

skill 不會修改自己，這個循環由你來跑。

## 授權

MIT
