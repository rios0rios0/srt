---
name: code-review
description: "Review pull requests and diffs in srt — the preserved Delphi 7 SecurityRobot Tool that discovers a router by ARP and maps a UPnP port — against the rios0rios0/guide standards, with extra weight on the hard-coded MAC address, pipe handling, and the security implications of opening a port. Use when reviewing a PR, a branch, or staged changes here."
---

# Code review — `srt`

`srt` is a single-form Delphi 7 application: `BtnProcurar` discovers a router through ARP output, `BtnAtivar` requests a UPnP port mapping, and `RunDosInMemo` runs console commands invisibly through an anonymous pipe into a `TMemo`. It is a preserved archive, discontinued in 2014.

## When to use this skill

Use it whenever you are asked to review a pull request, a diff, a branch, or staged changes
in this repository — and before opening a pull request of your own, as a self-check. It is a
**review** skill: it produces findings, not commits.

## Source of truth

The canonical engineering standards live in the
**[rios0rios0/guide wiki](https://github.com/rios0rios0/guide/wiki)**. This file is a
repo-tailored index into that guide plus the rules that only apply here. Precedence, highest
first:

1. This repository's `.github/copilot-instructions.md` and `CONTRIBUTING.md` —
   they describe *this* codebase and its load-bearing invariants.
2. The **rios0rios0/guide** wiki — the shared standard.
3. General language idiom.

When the guide and a general convention disagree, the guide wins. When this file and the
guide disagree, the guide wins and this file should be corrected in the same pull request.

### Guide pages that apply here

| Topic | Page |
|-------|------|
| YAML Conventions — `.yaml`, single quotes, unquoted scalars | [YAML](https://github.com/rios0rios0/guide/wiki/YAML) |
| Git Flow — branches, commits, SemVer, breaking changes | [Git-Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) |
| Documentation & Change Control — changelog and docs discipline | [Documentation-&-Change-Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) |
| CHANGELOG Formatting — capitalisation and backticks | [CHANGELOG-Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting) |
| Security — OWASP checklist, secret hygiene, SAST | [Security](https://github.com/rios0rios0/guide/wiki/Security) |
| CI & CD — pipeline stages and the local quality gates | [CI-&-CD](https://github.com/rios0rios0/guide/wiki/CI-&-CD) |
| Code Style — baseline naming and the operations vocabulary | [Code-Style](https://github.com/rios0rios0/guide/wiki/Code-Style) |

## How to run the review

1. **Establish the range.** Resolve the default branch with
   `git symbolic-ref refs/remotes/origin/HEAD` (strip `refs/remotes/origin/`; fall back to `main`),
   then read the diff with `git diff <default>...HEAD` and the file list with
   `git diff <default>...HEAD --name-only`.
2. **Read whole files, not just hunks.** All logic is in `USRT.pas` and the form in
   `USRT.dfm`; open both in full when either changes, since component names, `OnClick`
   bindings, and the `SePorta` limits must agree across them.
3. **Check the change set as a unit** — not only the code. A change that alters behaviour,
   configuration, or architecture is incomplete without its changelog entry and its
   documentation update, and that omission is a finding in its own right.
4. **Map every finding to a rule.** Each finding must name the rule it breaks and link the
   guide page (or the repository file) that states it. A comment that cannot be traced to a
   rule is a suggestion, not a defect — label it as such.
5. **Report, do not rewrite.** Produce the review in the output format below. Only edit files
   when the request explicitly asks for fixes.

## What matters most in `srt`

These are the checks that catch real defects in this repository. Work through
them before the generic ones.

- **Opening a port on someone's router is the whole point and the whole risk.** Any change to the UPnP mapping — the external port range (`SePorta`, 1–1024, default 900), the protocol, or the internal target — changes what becomes reachable from the internet. Say so explicitly and record it in the changelog. **Critical** if the change widens exposure silently.
- **The hard-coded MAC address (`88-f7-c7-6e-bc-94`) is a device fingerprint.** It is documented as needing an edit per router. Leaving a *different* real MAC in a commit identifies a real device — flag it. Making the value configurable would be a genuine improvement, and it is a behavioural change.
- **`RunDosInMemo` builds a command line and pipes its output.** Any value that reaches the command string must be validated — a shell metacharacter from a form field is command injection. The pipes are created inheritable (`TSecurityAttributes.bInheritHandle = True`), so every handle — `ReadPipe`, `WritePipe`, `ProcessInfo.hProcess`, `ProcessInfo.hThread` — must be closed on every path, including the error paths, or the child process hangs forever.
- **ARP output parsing is locale- and version-dependent.** A parser change must handle the empty and unexpected-format cases rather than indexing blindly into the memo text.
- **The form conventions are the standard here**: `T`-prefixed types, component prefixes (`Btn`, `Mmo`, `Se`), auto-generated `<Component><Event>` handler names, `try/except` with `ShowMessage` for user-facing errors, Brazilian Portuguese UI strings.
- **Treat this as an archive.** No modernisation, no reformatting, no new dependencies. There is no build system for the Delphi source and no linter; the only CI gate is the shared `checks.yaml` workflow, which checks rebase status and the changelog rule, and `claude-review.yaml` / `claude-mention.yaml` run the Claude review and the `@claude` responder. None of them compiles or tests the code. Unusually for this account there is no `CLAUDE.md`; do not report the absence of a linter, a build, or `CLAUDE.md` as a defect.
- **`.gitignore` here is a Java/IDE template, not Delphi-specific,** below the block between `# >>> pipelines:begin` and `# <<< pipelines:end` that `make gitignore` generates from `rios0rios0/pipelines` — that block is never hand-edited. Delphi build output (`.dcu`, `.exe`, `.dsk`, `.cfg`) must still not be committed.

### Commands a reviewer should be able to quote

```bash
# open SRT.dpr in Borland Delphi 7 and compile (Ctrl+F9)
# run SRT.exe on a Windows machine attached to the target network
```

### YAML

See [YAML Conventions](https://github.com/rios0rios0/guide/wiki/YAML). The extension is `.yaml`, never `.yml`. String values are
single-quoted; double quotes appear only where interpolation or an escape needs them;
booleans and numbers are never quoted. This applies to workflows, compose files, manifests,
and YAML blocks inside Markdown.

## Tests

There is no test suite, no linter, and no build of the Delphi source. The only CI gate is the shared `checks.yaml` workflow on pull requests (rebase status and the changelog rule); neither it nor the two Claude workflows compiles or tests the application. Verification is compiling in Delphi 7 and exercising discovery and mapping against a lab router you own — then removing the mapping afterwards.

## Documentation and change control

See [Documentation & Change Control](https://github.com/rios0rios0/guide/wiki/Documentation-&-Change-Control) and
[CHANGELOG Formatting](https://github.com/rios0rios0/guide/wiki/CHANGELOG-Formatting).

This repository uses **chlog fragments**. `CHANGELOG.md` is generated and is never edited by
hand.

- Every change ships a fragment created with `chlog new --kind <Kind> --body '…'`, staged in
  the **same commit** as the code. Kinds: `Added`, `Changed`, `Deprecated`, `Removed`,
  `Fixed`, `Security`.
- A backward-incompatible change to the public interface additionally carries `--breaking`.
  The kind alone never triggers a major bump.
- A hand-edited `CHANGELOG.md`, or a code change with no fragment under
  `.changes/unreleased/`, is a **Critical** finding — the shared `checks.yaml` PR gate
  (`code-check > quality:basic-checks`) enforces the changelog rule and fails the pull request for it.
- Fragment bodies start with a lowercase verb in simple past tense, capitalise proper nouns
  (GitHub, Go, Docker), and wrap code identifiers and versions in backticks.
- `README.md` is updated whenever usage, setup, configuration, or architecture changes;
  `.github/copilot-instructions.md` whenever the workflow, commands, or structure changes.
  Documentation and code ship in one commit.

## Git Flow and pull-request hygiene

See [Git Flow](https://github.com/rios0rios0/guide/wiki/Git-Flow) and [Merge Guide](https://github.com/rios0rios0/guide/wiki/Merge-Guide).

- Branch names are `feat/`, `fix/`, `refactor/`, `chore/`, `test/`, or `docs/` followed by a
  ticket ID or a short slug — `feat/TICKET-000`, `fix/input-mask`.
- Commit subjects are `type(SCOPE): message`: simple past tense (`added`, `fixed`, `changed`,
  `removed`), lowercase first word, no trailing period, code identifiers in backticks.
- Branches are synchronised with `git rebase`, never `git merge`. A merge commit from the
  default branch inside a feature branch is a finding.
- Breaking changes are flagged in **three** places: the commit footer
  (`**BREAKING CHANGE:** …`), the changelog, and the pull-request description. One or two of
  the three is not enough.
- Versions follow [SemVer](https://semver.org/): MAJOR for incompatible changes, MINOR for
  features, PATCH for fixes.

## Security

See [Security](https://github.com/rios0rios0/guide/wiki/Security).

- **No hard-coded secrets.** API keys, tokens, passwords, and private keys belong in
  environment variables or a secret manager — never in source, tests, fixtures, or the
  changelog. A secret that reaches a commit must be rotated, not merely deleted.
- **Never write a PEM header sentinel or a realistic key shape into a fixture**
  (GitHub `ghp_` prefixes, OpenAI `sk-` prefixes, AWS `AKIA` prefixes, Slack `xoxb`
  prefixes, JWT-shaped strings, or the dashed `BEGIN …` banners). Gitleaks matches
  the shape, not the value, so a placeholder that merely *looks* like a credential
  fails the pipeline. Use inert placeholders such as `fixture-token-placeholder`.
- **Suppressions must be justified.** Entries in `.gitleaksignore`, `.trivyignore`,
  `.semgrepignore`, or `.codeql-false-positives` need a fingerprint, a dated comment, and a
  reason. A suppression added to silence a real finding is a Critical.
- Validate and sanitise every external input; use parameterised queries; apply least
  privilege; keep secrets out of logs.
- Dependency manifest changes are reviewed for new transitive vulnerabilities. When a fix
  exists, bump the version rather than suppressing the finding.

## What not to flag

A review that raises noise gets ignored. Do not report these:

- Anything that amounts to "this is old code". Modernising idiom, renaming identifiers, reformatting, or introducing a framework into a preserved archive is out of scope and destroys the historical record.
- Mixed Portuguese and English identifiers and UI strings — that is the original code.
- The absence of tests, linting, a Delphi build, or a `CLAUDE.md`.
- The generic Java-flavoured `.gitignore`.
- Anything the guide does not require and this file does not list, unless it is a genuine correctness or security defect — say so plainly and label it a Suggestion.

## Review output format

```
## Code review: <branch or PR>

### Critical (must fix before merge)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule> (<guide page or repo file>)

### Warning (should fix)
- `path/to/file.ext:LINE` — <what is wrong> — violates <rule>

### Suggestion (optional)
- `path/to/file.ext:LINE` — <improvement>

### Change-control checklist
- [ ] Changelog entry present for every behavioural change
- [ ] `README.md` updated if usage, setup, or architecture changed
- [ ] `.github/copilot-instructions.md` updated if the workflow, commands, or structure changed
- [ ] Commit messages follow `type(SCOPE): message` in simple past tense
- [ ] Breaking changes flagged in the commit footer, the changelog, and the PR description

### Verdict: APPROVE / REQUEST CHANGES
<one paragraph: the blocking findings, or why the change is ready>
```

## Severity

| Severity       | Use for                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------|
| **Critical**   | A leaked secret, an injection or authentication flaw, a missing changelog entry, a load-bearing invariant broken (silent port exposure, a real MAC committed, a pipe handle left open). |
| **Warning**    | Naming that departs from the form conventions or the guide, an unexplained magic value, a stale README or instructions file. |
| **Suggestion** | Readability, consistency with neighbouring modules, and performance ideas that no rule mandates.                                     |

Rank findings most severe first, and state plainly when nothing blocks the merge — an empty
Critical section is a valid, useful review.
