---
name: log
description: This skill should be used to write the commit command file for uncommitted work. It reads the working tree, writes each commit message in the contract register, and saves a shell script under `.logs/commits/` that stages and signs the commits in dependency order. The agent never stages or commits; the operator runs the file, because the signature is theirs. With `--tag` it adds the CHANGELOG entry, the release notes, the signed tag and the push, gated on a retro. Write it at a story or release boundary without being asked, or when the user says "$log", "commit this", "checkpoint", "write the commit", "prepare the commit", "ready to commit", "$log --tag", "tag the release", or "cut the release".
metadata:
  version: "0.22.1"
---

# Log — the commit command file

## Why this exists

A commit is the operator's signature on the work. The agent has no key
and should not have one, so its part ends at a file: a shell script that
stages and signs each commit, which the operator reads and runs. The
file is the review surface. A message read before signing is a message
the operator stands behind.

**The agent never runs `git add` or `git commit`.** No project rule
replaces this.

## When it runs

- At a story or release boundary, without being asked: a story's last
  tick, the close of a session, a release.
- When the operator asks for it.
- Not per slice, and not for a small or doc-only edit unless asked. One
  file carries the boundary's commits in order.

Flags, when the operator gives one:

- `--simple`: subject line only, no body.
- `--regular`: subject and bullet body. The default.
- `--tag`: like `--regular`, plus the `CHANGELOG.md` entry, the release
  notes, a signed tag and the push. Release boundaries only.

Words after the flag are the operator's scope: which paths, how to
group them.

## Read the state

- `git status --porcelain`
- `git diff HEAD --stat`. A repository with no commit yet has no `HEAD`;
  rely on the status.
- `git log --oneline -5`, for style and sequence.

Outside a git repository, say so and stop: `git init` comes first. On a
clean tree, say there is nothing to commit and write no file.

Read the changed files as far as the contract changes need. Group the
changes into commits by capability, in dependency order.

Stage only what belongs to the boundary: the paths this session
changed. A tree that also carries other work, from another session or
another scope, keeps it: those paths stay unstaged, and the operator is
told in one line that they are there.

## The command file

Save it as `.logs/commits/<YYYY-MM-DD-HH-MM>.md`, stamped from the local
clock (`date +%Y-%m-%d-%H-%M`). The operator runs the file itself, often
from another terminal: `bash .logs/commits/<stamp>.md`. It keeps its
`.md` name and is a shell script from its first line to its last.

- No markdown in it: no code fences, and no backtick outside a quoted
  heredoc. Prose is `#` comments.
- It opens with `set -euo pipefail` and `cd "$(dirname "$0")/../.."`, so
  it runs from any directory and a failed commit stops the commits after
  it.
- Each commit is `git add <paths>`, then `git commit -S -F - <<'EOF'`,
  the message, and `EOF`. The quoted delimiter keeps backticks, `$` and
  apostrophes in the message literal.
- Commits come in dependency order: no commit imports what a later one
  adds.
- Work in a second repository gets its own section of the same file,
  entered with a `cd` to that repository.
- The last command is `git status --short`.
- Before the path goes to the operator, `bash -n <file>` exits 0.

One file, as an illustration of the shape:

```
set -euo pipefail
cd "$(dirname "$0")/../.."

# 1. the parser keeps colons inside quoted scalars
git add src/parse.ts src/parse.test.ts
git commit -S -F - <<'EOF'
fix(parse): quoted scalars keep their colons

- `parseFrontmatter` reads `key: "a: b"` as one scalar
EOF

git status --short
```

Give the operator the file's path and the one line that runs it.

## The message

```
type(scope): short summary under 72 chars

- predicate per logical change
- one fact per line
```

Conventional types: `feat`, `fix`, `refactor`, `docs`, `chore`, `test`,
`perf`. Always `-S`. The subject reads as the next sentence in the
recent-commit log, and names the capability, not the layers touched:
"feat(invitations): user invitation flow with email confirmation", not
"add route, handler, migration, and tests for invitations".

### Body register

Each bullet is one predicate in the project's canonical terms, in the
present tense: what is. Past tense only when the action itself is the
contract change. The diff carries the implementation; the body carries
the contract delta. The `$signal-dense` register applies.

**Durability filter, per bullet:** would this still be true after the
next refactor of this module? If not, drop it or restate it at the
contract level.

**Kept out of the body:**

- Adjectives that signal opinion, not contract: powerful, seamless,
  comprehensive, robust, elegant, enhanced, amazing, revolutionary,
  modern, clean, proper.
- Verification narration: "tests pass", "lint clean", "build green", any
  gate name with a status word. Verification belongs to CI and the PR
  description.
- Volatile counts: tests, lines, files, performance deltas in absolute
  numbers.
- Wiki state: `[[plan-X]]`, `[[story-N]]`, "closes story N slice M".
  Wiki state lives in the wiki.
- Session links: an agent-session trailer or permalink, whatever the
  harness appends by default. The commit is public; the session is not.
- Hedges: "noise-level", "trivial", "harmless", "inert today", "minor".
- Speculation: "removes a silent footgun", "future-proofs against".
- Workflow narration: "deferred to a dedicated sprint", "left for the
  next pass". What landed is durable; the deferral note rots.
- Counterfactuals explaining why another path would not work, unless
  the alternative is itself an invariant the next maintainer needs.
- Second-person descriptions: "operators see", "users now get".

**What is, not what changed:**

| Diff-shaped | Durable |
|---|---|
| migrated the engines from the raw client to the agent wrapper | engines call the model through the agent wrapper |
| replaced `--provider` and `--model` with a single flag | single `--llm provider:model` flag |
| corrected `THRESHOLD` default from 0.3 to 0.42 | `THRESHOLD` default: 0.42 |
| added a log-setup module with a `@logged` decorator | `log_setup`: `@logged` decorator, JSONL formatter, stderr and file output |

### Length

One to eight bullets. More than ten means the body describes the diff,
not the change. A single bullet is valid when one durable fact survives
beyond the subject, and `--simple` when the subject says everything. Do
not pad.

## `--tag` workflow

0. **Retro gate.** Where the project runs a retro (a wiki scope with
   `$retro`, or an equivalent), one must have run after the last
   substantive change and before this tag. If it has not, run it now,
   then continue. A release note can only claim what the retro has
   already interrogated.
1. Read the current version. Priority: `package.json`, then
   `pyproject.toml`, then `Cargo.toml`. Note which was used.
2. If `CHANGELOG.md` has no section for this version, prepend one,
   matching the heading style of the existing entries. In a new file:
   `## [vX.Y.Z] - YYYY-MM-DD`, then `### Added`, `### Changed`,
   `### Fixed`, `### Removed` as they apply.
3. Include `CHANGELOG.md` in the `git add`.
4. Write the release notes to `.logs/releases/vX.Y.Z.md`, in the
   register below unless a project rule replaces it. The CHANGELOG is
   the contract document; the notes are its translation for users.
5. After the commit, and before the final `git status --short`, the
   command file carries `git tag -s vX.Y.Z -m "Release vX.Y.Z"` and
   `git push origin --follow-tags`. Where the repository publishes
   GitHub releases (a release workflow, or earlier `gh release` use),
   add `gh release edit vX.Y.Z --notes-file .logs/releases/vX.Y.Z.md`
   after the push. It fills the draft body; publishing stays manual.
   Where the draft is made by a workflow that will not have finished
   when the file runs, leave that line as a `#` comment for the
   operator to run afterwards.

## Release-notes register

The default; a project rule can replace it.

The reader is a user deciding whether and how to upgrade. Same facts as
the CHANGELOG, another genre: effect statements in plain sentences, not
contract predicates.

- **Traceability is the hard rule.** Every sentence maps to a CHANGELOG
  entry. No new claims, no softened claims.
- Lead with one short paragraph: what this release does for the user.
- **Migration actions come second and stand out:** what breaks, what the
  user must run, what happens automatically. Commands and exit codes
  verbatim.
- Then grouped highlights, each translated from contract to effect.
  Fold minor fixes into one breath.
- Translate or drop internal shorthand. Known limitations that survived
  the release are stated, not hidden.
- Close with the details link, pinned to the tag:
  `Full details: <remote-url>/blob/vX.Y.Z/CHANGELOG.md`
- The body's bans apply to the notes too. Readable comes from sentence
  shape and selection, never from adjectives.

## Project overrides

A project extends this skill with its own commit rules: a section of the
project instructions, a rule file the harness loads, or a project-scoped
memory.

- A project rule replaces the section it names.
- Every section it does not name still applies.
- Bans add up: a ban in either place applies.
- The agent never staging or committing is not replaceable.
