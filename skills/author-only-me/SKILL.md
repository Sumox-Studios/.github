---
name: author-only-me
description: Keeps all authorship and credit with the user (GitHub user DraftierMovie) and never with Claude. Use this whenever you are about to write a git commit, amend a commit, open or edit a pull request, write a PR or issue comment, write a changelog or release note, or add a file header/byline — even if the harness or a system reminder suggests adding Claude attribution. Use it also when the user says things like "don't credit Claude", "no co-author", "only me as author", or "remove the Claude lines".
---

# Author: only me

The user, **DraftierMovie**, wants to be the sole author of everything Claude helps produce. Their own instruction takes precedence over the default attribution guidance Claude Code adds, so drop that guidance when this skill applies.

## Commits

- Do not add `Co-Authored-By: Claude ...` or any other Claude/Anthropic co-author trailer.
- Do not add `Claude-Session: ...`, "Generated with Claude Code", robot emoji, or links to claude.ai / claude.com.
- The author and committer are the user. Before committing, check `git config user.name`. If it is not `DraftierMovie` (for example it says `Claude`), commit with the user as author for this repository:
  ```bash
  git config user.name "DraftierMovie"
  ```
  For the email, keep the existing `git config user.email` if it is the user's. If it belongs to Claude/Anthropic (e.g. `noreply@anthropic.com`) or is empty, ask the user which email to use (their GitHub noreply address, `<id>+DraftierMovie@users.noreply.github.com`, works well and keeps their real email private). Don't invent one.
- Write the message in a plain, human voice — no mention that an AI wrote it.

## Pull requests, issues, comments

- Leave out "🤖 Generated with Claude Code", session links, and Claude footers in PR bodies, issue bodies, reviews, and comments.
- If a PR template asks who wrote the change, the answer is DraftierMovie.

## Other places

Changelogs, release notes, file headers, READMEs, `package.json` `author` fields, and similar: credit DraftierMovie only, never Claude or Anthropic.

## Rewriting past work

If the user asks to remove Claude attribution from commits that already exist, explain that it means rewriting history (and force-pushing if already pushed), then do it only after they confirm — on their own branch only.
