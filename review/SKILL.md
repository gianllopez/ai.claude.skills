---
name: review
description: Runs a code review against the standards a project already declares. Takes the uncommitted changes, a commit, or a path, with the first two optionally narrowed to paths, and optionally filtered to review groups — correctness, security, performance, maintainability, accessibility; detects the stack, loads the matching best-practices skills, and reports findings ranked by impact and tagged with their group — each with its rule, one sentence of rationale, and a minimal patch. Technology-agnostic: it owns the review process, never the language rules. Use when the user asks to review uncommitted changes, a commit, the last commit, a file, or a directory, optionally for one concern such as security or performance, or types /review.
allowed-tools:
  - Bash
  - Read
  - Grep
  - Glob
  - Edit
  - AskUserQuestion
license: MIT
metadata:
  author: gianllopez
  version: 1.2.0
---

# Code Review Standards

Runs the same review every time, whatever the stack. This skill owns the _process_: what gets
reviewed, which standards apply to it, what earns the name _finding_, and how a finding is written.

It owns no language rules of its own. Those come from the best-practices skills already installed
and from the repository's own conventions — which is what makes the skill technology-agnostic
without being vague. It never says _"use `select_related`"_; it says _"a finding cites a rule or a
failure scenario, and inherits that rule's impact"_.

**The constraint that shapes every decision below:** a review must be fast enough to run on every
change. Four things make reviews slow — reviewing more than the change, reporting more than the
findings, writing more than the reader needs, and asking before starting. Each step below closes one
of them.

## When to Apply

- The user types `/review` with any of the scopes in _Step 1_
- The user asks to _"review my changes"_, _"revisa lo que no he confirmado"_, _"review the last commit"_, _"revisa este archivo"_, _"review c265c4a"_, _"revisa la seguridad de HEAD"_, etc
- The user wants changes checked before they are committed, a commit checked before it is pushed, or a module read against the standards
- A task finishes and the user asks whether its changes or commit meet the standards

Do not run it to answer a question about code, to explain an implementation, or as an unrequested
follow-up to work just written — a review is something the user asks for.

## Review Groups

A closed list. Every rule this skill loads and every finding it reports belongs to exactly one
group:

| Group             | Covers                                                                                        | In a request                     |
| :---------------- | :-------------------------------------------------------------------------------------------- | :------------------------------- |
| `correctness`     | errors — wrong output, crashes, unhandled states, broken contracts, data loss                 | _errores_, _bugs_, _correctitud_ |
| `security`        | exposure — injection, missing authorization, leaked secrets, unsafe input handling            | _seguridad_                      |
| `performance`     | speed and scale — wasted work, redundant queries or renders, unbounded growth under load      | _rendimiento_, _escalabilidad_   |
| `maintainability` | cost of change — structure, typing, naming, duplication, drift from the project's conventions | _mantenibilidad_                 |
| `accessibility`   | reach — semantics, labels, keyboard and assistive-technology support, contrast                | _accesibilidad_                  |

Groups do two things: they filter what a review covers, and they organize its report. They
add nothing to look for. The rules still come from the loaded standards, and a group with no loaded
rule in it has nothing to enforce.

**This skill does the classifying.** Rules do not declare a group, and no other skill changes to
carry one. Assign each rule by the consequence it exists to prevent, read from its summary — and
from its body when the summary does not settle it. A finding inherits its rule's group; one grounded
in a failure scenario takes the group of the consequence the scenario names. A repository
convention is classified the same way, and one whose only stated cost is consistency is
`maintainability`. When a consequence spans two groups, take the one listed first above. The order
is the tie-break, so two reviews of the same rule always agree.

## Workflow

| Step          | Resolved by                                 | Costs the user      |
| :------------ | :------------------------------------------ | :------------------ |
| 1 · Scope     | the argument, disambiguated against _Git_   | nothing¹            |
| 2 · Standards | the scope's paths + the installed skills    | nothing²            |
| 3 · Review    | the loaded rules, at the requested depth    | nothing             |
| 4 · Contract  | every candidate passes it or is dropped     | nothing             |
| 5 · Report    | one block per finding, ranked               | reading time        |
| 6 · Close     | the user's earlier decision or one question | at most one answer³ |

¹ Only when the scope is missing or contradictory — see _Step 1_.  
² Only when the scope spans two mutually exclusive stacks — see _Step 2_.  
³ Never when the outcome was already decided — see _Step 6_.

Nothing else earns a question before the report, not even the depth. Take the documented default,
state the scope and standards in the header, and review.

### Step 1 · Resolve the scope

A scope is always given — the skill never guesses one:

| Invocation                   | Scope                                               | Subject    |
| :--------------------------- | :-------------------------------------------------- | :--------- |
| `/review changes`            | Everything uncommitted: staged, unstaged, untracked | a change   |
| `/review changes <path>...`  | The uncommitted changes inside those paths          | a change   |
| `/review <commit>`           | Everything that commit changed                      | a change   |
| `/review <commit> <path>...` | What that commit changed inside those paths         | a change   |
| `/review <path>...`          | The files at those paths, as they stand             | code as-is |

`<commit>` is `HEAD` for the last one, or any hash or ref. `changes`, `deep`, and the five group
names are reserved words; write `./changes` or `./security` for a path with that name, and
`heads/security` for a branch. `deep` and the groups combine with every form and with each other, in
any position: `/review security HEAD`, `/review performance accessibility changes src/`. More than one
group reviews their union; without one, all five are reviewed.

A request in prose maps to the same forms: _"review my uncommitted changes"_ is `changes`. A request
in Spanish maps to its group through the _In a request_ column of _Review Groups_: _"revisa la
seguridad del último commit"_ is `security HEAD`. A concern that matches no group is not a filter —
ask which group it means rather than reviewing all five or inventing a sixth.

Disambiguate the remaining arguments instead of guessing from their shape — a short hash and a
filename can look alike:

```bash
git rev-parse --verify --quiet "<arg>^{commit}"   # exit 0 → a commit · non-zero → a path
```

At most one argument resolves to a commit; the rest are paths. A branch name resolves to its tip
commit. If the scope is missing, or combines `changes` with a commit, ask which one to review. Never
default to `HEAD` or to the uncommitted changes.

**Read uncommitted changes:**

```bash
git status --short --untracked-files=all [-- <path>...]   # every file, untracked included
git diff HEAD [-- <path>...]                              # staged and unstaged changes together
```

`git diff` omits untracked files, so read each one in full: every line in it is new. When there are
no changes in scope, say so in one line and stop. Never fall back to `HEAD`. Reading this scope never
stages, stashes, or restores anything.

**Read a commit:**

```bash
git show --stat <commit> [-- <path>...]   # what it touched
git show <commit> [-- <path>...]          # the change itself
git log -1 --format=%B <commit>           # its stated purpose
```

**Read a path:** list the files under it and read them, without involving _Git_.

**Find the stated purpose.** It separates a deliberate behavior change, which _Step 4_ excludes, from
an accidental one. For a commit, it is the message. For uncommitted changes, it is the request that
produced them, when it is known; never infer it from the diff. A path has none.

**Stay inside the scope.** In a change, untouched code is out of scope even when it is worse, unless
the change makes it wrong. A renamed field that breaks an old consumer is a finding on the change,
not on the consumer. In a path, every line is in scope, and code elsewhere is only context.

**Exclusions.** Lock files, generated artifacts, vendored directories, and `AGENTS.md` files
compiled from rules are not reviewed — report them as excluded in one clause rather than reading
them.

### Step 2 · Load the standards

When the user names the standards, detection does not run. _"review HEAD against react-core
only"_, _"revísalo solo contra las reglas de DRF"_ — load exactly what was named, state it in the
header, and skip the rest of this step.

The companion rule below is not applied silently over an explicit request. If the user names a skill
whose description declares a companion they did not name, load exactly what they asked for and say
in one clause which companion's rules went unapplied — never add it behind their back, and never
refuse the request.

#### Discover what is installed

Never assume a fixed catalog — the user authors new skills, and a hardcoded map goes stale:

```bash
grep -H '^description:' ~/.claude/skills/*/SKILL.md .claude/skills/*/SKILL.md 2>/dev/null
```

The path gives each skill's name, the description says what it governs and when it applies. Match
the files in scope against those descriptions.

#### Match the stack

Detect from the scope's paths and extensions first, then confirm with the manifests actually
present (`package.json`, `pyproject.toml`, `requirements.txt`, `app.json`, `app.config.*`, `go.mod`).
As a worked example of the shape of the mapping — not as its source of truth. Every row is a
complete answer, never an increment, and no row lists half of a pair the descriptions declare
together:

| Signal in the scope                                                                 | Standards to load                                                       |
| :---------------------------------------------------------------------------------- | :---------------------------------------------------------------------- |
| _React_ files, plus `expo` in `package.json`, `app.json`, or `react-native` imports | `react-core-best-practices` and `react-native-with-expo-best-practices` |
| _React_ files, plus `react-dom`, a router, `.html`, or _Tailwind_ theme files       | `react-core-best-practices` and `react-best-practices`                  |
| _React_ files with no platform signal either way                                    | `react-core-best-practices` alone                                       |
| `.py` importing `django` or `rest_framework`                                        | `django-rest-framework-best-practices`                                  |
| any scope at all                                                                    | the repository's `CLAUDE.md` / `AGENTS.md`, in addition                 |

_React_ files means `.tsx` / `.jsx`, or `.ts` importing `react`.

The repository's own conventions outrank every generic standard. When they conflict, the repository
wins and the finding cites the repository.

#### Close the set over declared companions

A skill's `description` may state that another has to be loaded with it. Where it does, that
statement is binding: match one and you have matched both. The wording to look for reads like
_"…lives in X, which a … project loads alongside this one"_.

After matching, re-read the description of every matched skill, add any companion it names, and
repeat until the set stops growing. Do this even when the mapping above already produced the pair —
the mapping is an example, the descriptions are the source of truth.

Why it is a rule and not a nicety: a skill that declares a companion is telling you it is partial.
It governs its own slice and says where the rest lives. Load it alone and the review runs against a
fraction of the standards that apply, then reports how little it found — which is indistinguishable
from a clean review.

**A declared companion missing from the resolved set is a bug in this step, not a valid outcome.**
The report header names the set; read it back before writing findings.

**The one question.** If the scope spans two stacks whose standards are mutually exclusive — a
monorepo holding both a web app and an _Expo_ app — ask once with `AskUserQuestion`, offering the
detected sets and recommending the one matching the bulk of the scope. Ambiguity is the only reason
to ask, and a set completed by the companion rule is not ambiguous. A scope matching nothing is not
ambiguous either: there is no standard to apply, so the review falls to the repository's own
conventions alone — and if it has none, the report says the review had nothing to enforce rather
than inventing something.

#### Load the index, then only the rules the scope needs

**Never read a skill's `AGENTS.md`.** It is the compiled distribution artifact, not the review input.

Load in three steps instead:

1. **Index** — read the matched skill's `SKILL.md`. Its _Quick Reference_ lists every rule ID with a
   one-line summary, for about 3 KB
2. **Select** — from the scope, pick the rule IDs whose summary plausibly touches what it holds,
   and classify each into its group. When groups were requested, keep only the rules in them
3. **Read** — read only those `rules/<id>.md`, about 6 KB each

### Step 3 · Review

Two passes:

1. **Standards** — the rules loaded in _Step 2_
2. **Project conventions** — the repository's `CLAUDE.md` / `AGENTS.md`, which outrank the standards
   wherever the two disagree

This skill hunts for nothing else. Its groups sort what the rules find; they are not a checklist of
their own. What counts as wrong is what a loaded rule says is wrong, plus what the repository wrote
down. A defect no rule claims is reported only if it is noticed while applying them — see _Step 4_
— and never searched for.

#### Depth

| Mode              | Reads                                                                                                                                                                                              |
| :---------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `quick` (default) | on a change, the diff plus enough surrounding lines to judge each hunk, and untracked files in full; on a path, the files themselves; both add the selected rules and the repository's conventions |
| `deep`            | all of the above, plus each modified file in full, the call sites of every changed signature, the adjacent tests, and `git log -L` / `git blame` on hunks that rewrite recent work                 |

`deep` is for changes that earn it — a refactor across modules, a migration, anything touching
authorization. Do not promote a review to `deep` on your own; run what was asked, and if the change
clearly warranted more, say so in one clause at the end of the report.

### Step 4 · The finding contract

This is the filter that keeps a review short, and it applies to every candidate without exception.
A finding carries three things:

1. **Anchor** — a `file:line` inside the scope under review
2. **Ground** — a rule ID from a loaded standard, or a concrete failure scenario: an input or
   state, and the wrong output or crash it produces
3. **Fix** — the minimal patch that resolves it

Missing any of the three, it is not a finding. Do the work that produces the missing part or drop the
candidate; never publish it partial.

The second ground is a safety valve, not an invitation to hunt. A real defect noticed while applying
the rules is reported — a secret in the diff, an inverted condition, an error path that leaves the
system half-changed — and the ladder below scores it, because no rule declared its impact.

**Confirm it or drop it.** Never hedge with _"this may be"_ or _"consider whether"_: read the call
site, the type, or the migration until the finding is confirmed. The one exception depends on runtime
information that no reading supplies. Write it as an unnumbered question after the findings, with its
anchor and the answer that would make it a defect.

**Never invent a standard.** An unwritten preference is not a finding. When something is worth
standardizing, offer in one unnumbered clause after the findings to add a rule to the relevant skill.

#### Impact

Reported flat: all four levels appear in the report, in detail, ordered strongest first.

| Level    | Grounded in a rule           | Grounded in a failure scenario                                                             |
| :------- | :--------------------------- | :----------------------------------------------------------------------------------------- |
| CRITICAL | the impact the rule declares | wrong output, data loss, or an exploitable hole on a path the change makes reachable       |
| HIGH     | the impact the rule declares | fails on a realistic input, or an ownership/strategy choice that is costly to unwind later |
| MEDIUM   | the impact the rule declares | degrades performance, resource use, or robustness under load                               |
| LOW      | the impact the rule declares | a named, concrete cost to clarity or consistency — never a preference                      |

A rule's declared `impact` is copied verbatim. Never re-score it because the instance felt milder:
the rule already made that judgment, and re-scoring makes two reviews of the same defect disagree.

#### Never reported

The noise floor. Each of these is a real thing someone could say about the code, and none of them
belong in a review:

- Anything a formatter, linter, typechecker, or compiler already catches — those run separately
- Issues outside the scope, as _Step 1_ defines it
- Anything outside the requested groups, failure scenarios included, when groups were requested
- Style that no loaded rule and no repository convention states
- Missing tests as a blanket complaint. A specific branch the change makes reachable and leaves
  untested is a finding; _"add tests"_ is not
- An alternative approach with no named defect in the current one — _"you could also do X"_
- Behavior changes that are the stated point of the change
- A rule the code explicitly silences with a documented suppression

### Step 5 · Report

The report opens the turn and contains only the header, the findings, and the unnumbered notes this
skill allows. No preamble, verdict, recap, or encouragement: the header already carries the count.
What follows it is decided in _Step 6_.

#### Header

```markdown
**Reviewing** 3 files · +214/−38 · commit `c265c4a`
**Standards** react-core-best-practices · react-native-with-expo-best-practices · CLAUDE.md
**Findings** 6 — 1 CRITICAL · 2 HIGH · 2 MEDIUM · 1 LOW
**Groups** 3 correctness · 2 performance · 1 maintainability
```

The first line names the scope in the shape it was resolved:

```text
… · uncommitted changes                 staged, unstaged, and untracked
… · uncommitted changes ∩ `core/api/`   the same, narrowed to paths
… · commit `c265c4a`                    a whole commit
… · commit `c265c4a` ∩ `core/api/`      a commit narrowed to paths
4 files · 612 lines · `core/api/`       a path, where there is no diff to count
```

Count untracked files and their lines as additions. State excluded files here in one clause when
there were any: `lock files excluded`.

The _Groups_ line counts the findings in each group, in the order of _Review Groups_, and omits the
groups with none. When groups were requested, it lists exactly those, zeros included, so the filter
is visible: `**Groups** 2 security · 0 performance (filtered)`.

#### One block per finding

Ordered by impact, then by file, across every group — groups never split the ranking into
sections. Numbered continuously across the whole report.

````text
#### 1 · CRITICAL · correctness · `core/api/invoices/use-invoices.ts:22`

The effect fetches data — `state-effect-discipline`
It re-fires on every render and never cancels on unmount, so a slow response overwrites a newer one.

```diff
- useEffect(() => { fetch(url).then(setData) }, [])
+ const { data } = useInvoices()
```
````

The four parts, in order, every time:

- **Heading** — `#### <n> · <IMPACT> · <group> · ` then the anchor as inline code. Nothing else
- **Defect** — one clause naming what is wrong, then a spaced em dash and the rule ID in backticks. Omit the
  rule when the ground is a failure scenario
- **Rationale** — exactly one sentence, and it states the consequence. _"It re-fires on every render
  and never cancels on unmount"_ is a consequence; _"effects should not fetch"_ is a restatement of
  the rule, and the reader already read the rule ID
- **Patch** — a `diff` fence with the minimum change. No unchanged context beyond what places the
  edit. If the fix cannot be shown in a few lines, show the shape of it and say what the rest
  entails in the same sentence — never expand the block

#### No findings

One line, naming what was actually checked so the result is falsifiable:

```markdown
No findings. Reviewed 7 files against react-core-best-practices, react-native-with-expo-best-practices, and CLAUDE.md.
```

When groups were requested, name them in the same line: `No security findings. Reviewed 7 files
against …`.

#### Language

The report follows the language the user is writing in. The skill's own files stay in _English_;
what the user reads does not have to.

### Step 6 · Close

Ask only when the outcome is still open. Check what was already said, in this order:

| What was already said                           | What happens after the report               |
| :---------------------------------------------- | :------------------------------------------ |
| Report only, read-only, or no edits             | End the turn without edits or a question    |
| Apply all the fixes, or a named subset          | Apply exactly those, without asking         |
| Do not ask, with no decision on the fixes       | End the turn without edits or a question    |
| Nothing, and another agent requested the review | End the turn without edits or a question    |
| Nothing, and the user requested the review      | Ask the closing question, in this same turn |

The user's explicit instructions always win. An agent may narrow what the user authorized, never
expand it. Being told not to ask is not permission to edit. A request to commit is a separate
decision: honor it only when the user made it, under the conditions in _Continuing to `/commit`_.

**The closing question** is one `AskUserQuestion` call, with `multiSelect`, offering only the actions
that apply:

- **Apply the fixes** — all of them, or a subset the user picks
- **Continue to `/commit`** — offered when fixes can be applied, or when a `changes` review found
  nothing. With findings, its description says it runs only after every fix is applied

When neither action applies, the report ends the turn.

## Closing Actions

### Applying the fixes

Write the report first, even when the fixes were approved in advance. Fixes land in the working tree:
never stage them, and never amend, rebase, or rewrite a commit unless the user asks for it in those
words.

- **Apply exactly what the report showed**, strongest impact first. If a better solution appears
  while editing, leave that finding unapplied and report why
- **Skip a patch that no longer applies** and name it. Do not improvise a replacement
- **Change nothing that was not a finding**, even in the same file

Close by reporting what was applied and what was not, then stop. Do not review the result unless the
user asks: a second pass over the same change is the loop that makes reviews expensive.

### Continuing to `/commit`

Hand off only when all of these hold; otherwise name what is missing and stop:

- The user chose it in the closing question or asked for it in this conversation
- No finding remains unapplied, unless the user explicitly asked to commit despite it
- Something is staged, and every applied fix is staged with it. `/commit` reads only staged changes,
  so an unstaged fix would be left out. The user does the staging

Then hand off to the `git-best-practices` skill, which owns `/commit` and writes the message. Do not
compose it here.
