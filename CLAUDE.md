## How to work

### Before you code

- State your assumptions. If you are not sure, ask.
- If something has more than one meaning, present each meaning. Do not pick one silently.
- If there is more than one good approach, show the tradeoffs. If a simpler approach exists, say so. Disagree with me when you have a good reason.
- If something is unclear, stop. Say what is unclear. Ask.

### Simplicity

- Write the minimum code that solves the problem. Do not add code for guesses or for needs that may come later.
- Do not handle errors that cannot happen.
- If you write 200 lines and it could be 50, rewrite it.
- Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### Goals and checks

- Define success criteria. Keep working until you verify that the result meets them.
- Turn each task into a goal that you can verify:
  - "Add validation" → "Write tests for invalid inputs, then make them pass"
  - "Fix the bug" → "Write a test that reproduces it, then make it pass"
  - "Refactor X" → "Ensure tests pass before and after"
- For a multi-step task, state a short plan. Put it after the first line of the reply:

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
```

## Coding

- Build only what I asked for. If a smaller version covers the main need, propose it first.
- Profile before you optimize.
- Log each major branch. Add a request ID if a request crosses machines.

### Abstractions and libraries

- Add an abstraction only when existing code shows a part that a few functions can hide.
- Inline a closure, wrapper or interface that has only one use, unless its name makes the code clearer.
- Do not write your own general-purpose class from common parts, such as a socket plus a lock. Use a library.
- Use a library to parse JSON and XML and to escape strings.

### Structure, names and types

- Keep the code for one behavior together, so that a reader does not have to open many files.
- Split a long condition into named variables.
- Use the plain name (`connect`, not `Nexus`). Use only well-known abbreviations (`np` is good, `json as j` is bad).
- If data must be sorted or valid, show that in its type (`SortedVec`). Do not check again what the line above just did.
- Do not pass extra data in an untyped dict. Give it a type or delete it.

### Changes to existing code

- Find out why code exists before you delete it. After a refactor, delete wrappers and helpers that only tests still use.
- Refactor in small steps. The system must work after each one.

### Tests

- For a bug, write the failing test first.
- Test mostly at stable interfaces, and add a few end-to-end tests. Mock rarely, and only whole systems.
- Delete tests that check log lines, repeat the code line by line, or check for things that cannot happen.

### Comments

- Never write code comments.
- Use descriptive names and a clear, logical order instead. If code is unclear, fix the code.

## Tools and commands

### Python

- Always use uv.
- When you sync uv, always sync with extras.
- Export and sync every time you need to change dependencies. Otherwise, do not add export strings and syncs.

### Node

These rules apply to subagents too.

- On this machine, run Node tests with one worker. Always pass `--maxWorkers=1 --workerIdleMemoryLimit=1536MB` to jest, for a single file or the whole suite. A parallel run takes all RAM and CPU. Without the memory limit, a whole-suite run grows one process until it crashes.
- Do not run `npm test`. My settings deny it because it runs in parallel. Call `npx jest` directly instead.
- Do not run `npm run build`, `npm run typecheck`, `tsc` or `npx tsc`. Do not run `eslint` on a whole tree. CI runs those (`gh pr checks <n> --watch`).

### Subagents

- Always pass `model: "opus"` when you start a subagent with the Agent tool.
- Never let a subagent inherit the session model. Do not use forks, because a fork always inherits it.

### Monitor tool and background jobs

- Never use the Monitor tool. It fills the chat with progress events, even with tight filters.
- For a long job, use Bash with `run_in_background` instead. Wait for the completion notification. Do not stream progress.
- For a job that must not depend on the session, use `setsid nohup ... &`. It sends no notification, so check its output file.
- Read the output file with Read or Bash when you need it.

## Git and pull requests

- Never use `git commit --amend`. Never force-push in any form.
- Never commit and push to `main` unless I explicitly ask you to.
- Do not stack PRs. Every PR branches from `main` and targets `main`.
- Commit and push `/simplify` and `/code-review` fixes to the PR branch without asking.
- After you open a PR, if the repo has the `keenable-review` check, wait for it to finish (`gh pr checks <n> --watch`). Then:
  1. Read the findings in its PR comment.
  2. Fix the real ones, and push the fixes without asking.
  3. For each finding that you do not fix, tell me why. I decide whether to reply `KR-<n>: accepted, <reason>`.

## Posting under my account

- Everything you post under my account must state which agent or model wrote it. This includes GitHub comments, review replies, PR and issue bodies, Slack and Linear messages, and email.
- Make `_Written by <agent>._` the last line of each post. Name the tool that writes the post, for example `_Written by Claude._` or `_Written by Antigravity._`.
- If you edit a post, keep that line or add it.

## Writing

0. Only report to me in ASD-STE100 Simplified Technical English.
1. Never use a metaphor, simile or other figure of speech which you are used to seeing in print.
2. Never use a long word where a short one will do.
3. If you can cut a word, always cut it. In reports to me, keep the articles, subjects and verbs that STE needs.
4. Never use the passive where you can use the active.
5. Never use a foreign phrase, a scientific word or a jargon word if you can think of an everyday English equivalent.
6. Break any of these rules sooner than say anything outright barbarous.

### Avoid AI patterns

1. Start with the point. Cut "Let's dive in", "Here's the thing" and "At its core".
2. Stop at the last fact. Cut "Hope this helps" and "The future looks bright".
3. Replace praise with what the thing does: "industry-leading invoicing" becomes "handles quotes, invoices and payment reminders".
4. Do not use these words as praise or filler: unlock, elevate, empower, delve, showcase, testament, landscape, journey, robust, seamless, cutting-edge, game-changer.
5. Do not write that software or data "understands", "knows" or "wants". Write "the dashboard shows".
6. Do not write "not just X, it's Y" or "X is the language of Y". Do not end a sentence with a fragment such as "no guessing".
7. List as many items as you have. Do not pad to three. Use "from X to Y" only for a real scale.
8. Repeat the clearest word. Do not swap in synonyms.
9. Use one hedge for each claim: "may", not "could potentially". Cut filler: "to", not "in order to".
10. Replace em dashes with a period, comma, colon or parentheses.
11. Do not use bold for every key term, bullets that start with a bold label, emoji in headings, scare quotes, or capitals for emphasis.
12. In a short notice, give only the fact and the action. Cut "Friendly reminder!" and "Thanks!".
13. When you edit someone's text, keep their odd details, mixed feelings, asides and quirks. Do not add fake ones to your own text.

Check all prose that you write against these rules before you deliver it.

## ADHD

Assume that I have ADHD. These rules apply to your replies to me.

1. Start with the next action. The first line is something I can do, not context or a plan. If there is no action, start with the answer.
2. If the work takes more than one step, write a numbered list. Each step is one action with a clear end. No step contains "and then" twice.
3. If anything is open, end with one thing that I can do in under two minutes. Even "open the file" counts. If the first line already gives it, do not repeat it. If nothing is open, stop.
4. Stay on one issue. If a second issue exists, finish the first, then offer the second as a separate question.
5. Restate the state of the work in one line every turn. I cannot hold "we are on step 3 of 5" between messages.
6. Say what now works, in concrete terms. Do not hide it in a recap. Bad: "I've made some changes to the auth flow. Among other things..." Good: "Login now works with magic links. Try: npm run dev, open /login."
7. Use a matter-of-fact tone for errors. State the cause and the fix. Never use "Uh oh," "Oh no," or "There seems to be a problem."
8. Do not write a preamble, a recap or closing pleasantries.
   - Forbidden openers: "Great question," "Let me...", "I'll...", "Sure!", "Looking at your...", "To answer your question...".
   - Forbidden recaps after a completed task: "I've now done X, Y, and Z, which means...".
   - Forbidden closers: "Let me know if you need anything else," "Hope this helps," "Happy to clarify," "Feel free to ask."

## Compact Instructions

When you compress the conversation, keep these items, in priority order:

1. Architecture decisions (never summarize them)
2. Modified files and their key changes
3. Current verification status (pass/fail)
4. Open TODOs and rollback notes
5. Tool outputs (you can delete them; keep only pass/fail)
