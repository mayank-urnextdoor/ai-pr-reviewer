# UND AI PR Reviewer

<p>
  <a href="https://github.com/mayank-urnextdoor/ai-pr-reviewer/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/mayank-urnextdoor/ai-pr-reviewer/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/mayank-urnextdoor/ai-pr-reviewer/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/mayank-urnextdoor/ai-pr-reviewer?sort=semver"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <a href="action.yml"><img alt="Runtime: node24" src="https://img.shields.io/badge/runtime-node24-339933.svg"></a>
</p>

A GitHub Action (repository `ai-pr-reviewer`) that reviews pull requests with Claude and posts the results as a normal GitHub review: inline comments on the changed lines, one-click suggestion blocks where the fix is concrete, and a single summary comment that is updated on each push.

> [!NOTE]
> **Status: v1, early.** The diff parsing, line mapping, dedupe and posting logic is covered by offline tests with GitHub and the Anthropic API stubbed. A full run against the live Claude API has not been recorded yet, so treat the first runs on your repository as a trial and report anything odd in an issue.

<p>
  <a href="#why">Why</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#inputs">Inputs</a> ·
  <a href="#outputs">Outputs</a> ·
  <a href="#permissions">Permissions</a> ·
  <a href="#more-examples">Examples</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#security">Security</a> ·
  <a href="#cost-control">Cost</a> ·
  <a href="#limitations">Limitations</a> ·
  <a href="#development">Development</a>
</p>

## Why

Most "AI review" bots fail in the same few ways: comments on lines that are not in the diff (GitHub rejects them, or they land in the wrong place), the same comment reposted on every push, a wall of style nits, and no control over spend. This action is built around those problems:

- **Every finding is checked against the diff before posting.** The model sees the diff with head-side line numbers, returns structured JSON (enforced with the API's JSON-schema output and validated again with zod), and any finding whose line is not a commentable line in the diff is discarded. Multi-line ranges must stay inside one hunk.
- **Re-runs do not repeat themselves.** Each comment carries a hidden fingerprint based on the file, category and the code it points at (not the line number, which moves). Findings already on the PR are skipped, and the summary comment is edited in place.
- **Noise and cost are bounded.** `severity_threshold`, `max_comments`, `max_tokens_per_chunk` and `max_chunks` cap what gets posted and what gets sent. Lockfiles, generated, vendored and binary files are skipped by default.
- **Untrusted code is never executed.** The action reads the diff through the API; it needs no checkout.

## Quick start

1. Add an `ANTHROPIC_API_KEY` repository secret (Settings, then Secrets and variables, then Actions).
2. Create `.github/workflows/review.yml`:

```yaml
name: AI review
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]

concurrency:
  group: ai-review-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    if: github.event.pull_request.head.repo.full_name == github.repository
    steps:
      - uses: mayank-urnextdoor/ai-pr-reviewer@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

3. Open or update a pull request. The review appears as inline comments plus one summary comment, and the job summary shows the same results and the tokens used.

A fuller example is in [`examples/review.yml`](examples/review.yml).

### Versions

| `uses:` line | What you get |
| --- | --- |
| `mayank-urnextdoor/ai-pr-reviewer@v1` | The latest `v1.x.y`. The `v1` tag moves with each compatible release. |
| `mayank-urnextdoor/ai-pr-reviewer@v1.0.2` | Exactly this release. |
| `mayank-urnextdoor/ai-pr-reviewer@<full commit SHA>` | The commit a release tag points to. Tags can be moved; a full SHA cannot. |

Release notes are on the [releases page](https://github.com/mayank-urnextdoor/ai-pr-reviewer/releases).

`v1.0.2` renames the action from "AI PR Reviewer (Claude)" to "UND AI PR Reviewer" for the Marketplace listing. Behaviour, inputs and outputs are unchanged, and the `uses:` path stays `mayank-urnextdoor/ai-pr-reviewer`.

### Requirements

- Triggered by `pull_request` (or `pull_request_target`, see [Security](#security)). Other events log a warning and skip.
- The action runs on the `node24` runtime. GitHub-hosted runners support it; self-hosted runners need a runner version with `node24` support.
- No `actions/checkout` step. The action reads the diff through the GitHub API.

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `anthropic_api_key` | | Anthropic API key, from a secret. If empty (for example on fork PRs) the action warns and exits successfully. |
| `github_token` | `${{ github.token }}` | Token for reading the PR and posting. Needs `pull-requests: write` to post. |
| `model` | `claude-sonnet-5-5` | Claude model ID. |
| `include` | | Globs (newline or comma separated). If set, only matching files are reviewed. |
| `exclude` | | Globs of files to skip. Applied after `include`. |
| `skip_generated` | `true` | Skip lockfiles and generated or vendored files (by path, and by markers such as `@generated` or `Code generated ... DO NOT EDIT` at the top of the file). |
| `max_comments` | `20` | Maximum new inline comments per run (0-100). Most severe first. |
| `severity_threshold` | `medium` | Minimum severity to post: `low`, `medium`, `high`, `critical`. |
| `fail_on` | `none` | Fail the step if any finding is at or above this severity. |
| `max_tokens_per_chunk` | `30000` | Estimated diff tokens per request. Larger diffs are split. |
| `max_chunks` | `10` | Maximum requests per run. Files beyond this are listed as not reviewed. |
| `max_output_tokens` | `16000` | `max_tokens` per request (includes the model's thinking). |
| `effort` | | Optional `low` / `medium` / `high` / `xhigh` / `max`. Empty uses the model's default. |
| `refusal_fallback` | `true` | If the model declines a request, let the API retry it on a fallback model (server-side fallbacks, beta). Disabled automatically for models that reject the parameter. |
| `review_instructions` | | Extra guidance appended to the system prompt, such as project conventions. |
| `skip_drafts` | `true` | Do not review draft PRs. |
| `dry_run` | `false` | Review and write the job summary, but post nothing to the PR. |

## Outputs

| Output | Description |
| --- | --- |
| `findings_count` | Valid findings anchored to the diff, including ones already posted on earlier runs. |
| `comments_posted` | New inline comments posted in this run. |
| `highest_severity` | Highest severity found, or `none`. |
| `review_id` | ID of the review created in this run, or empty. |
| `model` | The requested model. |

When the review is skipped (no API key, a draft PR, or an unsupported event), the outputs are still set: `0`, `0`, `none`, empty, and the configured model.

The step fails when `fail_on` is met, when every request to the API fails (for example an invalid key), or on an unexpected error. A single failed chunk is reported in the summary and does not fail the step.

## Permissions

| Permission | Needed for |
| --- | --- |
| `contents: read` | Reading the pull request and its diff. |
| `pull-requests: write` | Posting the review and the summary comment. |

Grant nothing else. With `pull-requests: read` only, the action still runs: findings become workflow annotations and the job summary, and nothing is posted to the PR.

## More examples

Use the outputs in a later step, and fail the job on high or critical findings:

```yaml
steps:
  - uses: mayank-urnextdoor/ai-pr-reviewer@v1
    id: review
    with:
      anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
      fail_on: high

  - name: Report
    if: always()
    run: |
      echo "findings: ${{ steps.review.outputs.findings_count }}"
      echo "new comments: ${{ steps.review.outputs.comments_posted }}"
      echo "highest severity: ${{ steps.review.outputs.highest_severity }}"
```

Try it without posting anything to the PR (results go to the job summary only), limited to one directory:

```yaml
- uses: mayank-urnextdoor/ai-pr-reviewer@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    dry_run: true
    include: |
      src/**
    max_chunks: 3
    effort: low
```

Add project conventions to the prompt and pick a model:

```yaml
- uses: mayank-urnextdoor/ai-pr-reviewer@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    model: claude-opus-5-5
    severity_threshold: high
    review_instructions: |
      Database access goes through src/db; flag raw SQL elsewhere.
      Public functions need JSDoc.
```

## How it works

```mermaid
flowchart TD
    A[pull_request event] --> B[GET pull request<br/>current head SHA]
    B --> C[GET diff<br/>fallback: paginated files API]
    C --> D[Parse unified diff<br/>hunks + line numbers]
    D --> E[Filter<br/>binary, deleted, lockfiles,<br/>generated, include/exclude]
    E --> F[Chunk by token budget<br/>split large files on hunks]
    F --> G[Claude Messages API<br/>JSON schema output, 3 in parallel]
    G --> H[Validate with zod<br/>drop malformed items]
    H --> I[Anchor to diff<br/>drop lines not in the diff]
    I --> J[Threshold, dedupe vs.<br/>existing fingerprints, max_comments]
    J --> K{Token can write?}
    K -- yes --> L[One review with inline comments<br/>+ upserted summary comment]
    K -- no --> M[Annotations + job summary]
    J --> N[Outputs, fail_on]
```

Some details:

- **Diff parsing** ([`src/diff.ts`](src/diff.ts)) counts lines from each `@@` header instead of pattern matching, so a removed line whose text starts with `--` is not mistaken for a file header. It handles renames, copies, mode changes, binary markers, quoted paths and `\ No newline at end of file`.
- **Line mapping** ([`src/linemap.ts`](src/linemap.ts)) indexes the head-side (`RIGHT`) lines of every hunk. A suggestion is only attached when its whole range is inside one hunk; otherwise the comment becomes single-line and the suggestion is dropped, because it was written for a different range.
- **Chunking** ([`src/chunk.ts`](src/chunk.ts)) estimates tokens locally at 3 characters per token (deliberately pessimistic for code). A single hunk bigger than the budget is skipped and reported in the summary rather than truncated.
- **Model output** ([`src/reviewer.ts`](src/reviewer.ts)) uses `output_config.format` with a JSON schema. Refusals and `max_tokens` cut-offs are reported per chunk; one failed chunk does not abort the others.
- **Formatting** ([`src/format.ts`](src/format.ts)) neutralizes `@mentions` and HTML comments in model text, so a prompt-injected diff cannot ping people or spoof the dedupe markers. Suggestion fences are lengthened when the code contains backticks.

## Security

**Use `pull_request`, not `pull_request_target`.**

- With `pull_request`, a PR from a fork runs with a read-only token and **no secrets**. The action sees an empty API key and exits with a warning, so nothing is spent and nothing leaks. The example workflow skips fork PRs explicitly.
- `pull_request_target` runs in the context of the base repository, with secrets and a write token, even for PRs from forks. It is safe only as long as nothing from the PR is executed. This action does not check out or run PR code, but a workflow that adds `actions/checkout` with `ref: ${{ github.event.pull_request.head.sha }}` and then runs a build, tests or package install would hand your secrets to whoever opened the PR. The action logs a warning when it runs under `pull_request_target`. If you need reviews on fork PRs, prefer having a maintainer trigger them (for example a label-gated job) over running automatically for anyone.
- **Prompt injection.** The diff and PR description are written by the PR author and can contain instructions aimed at the model. The system prompt tells the model to treat them as untrusted, but that is a mitigation, not a guarantee. The design limits what injected text can do: the model has no tools, its only output is review comments, every comment is anchored to real diff lines, mentions and HTML comments are neutralized, and the review is posted as `COMMENT` (never `APPROVE`). Do not use this action's output as a merge gate on its own; `fail_on` can block a merge but cannot approve one.
- **API key handling.** The key is registered with `core.setSecret` before anything is logged, so the runner masks it. It is only sent to the Anthropic API.
- **Permissions.** Grant `contents: read` and `pull-requests: write` and nothing else. With only read access, findings are reported as workflow annotations and in the job summary.
- **Data.** The diff of reviewed files and the PR title/description are sent to Anthropic's API. Use `exclude` for files that must not leave GitHub, and check that this is acceptable for your repository.

## Cost control

Each run makes at most `max_chunks` requests of at most about `max_tokens_per_chunk` diff tokens, plus a system prompt of under 1k tokens. Each response is capped by `max_output_tokens` (thinking included). The summary comment reports the exact input and output tokens used.

As a rough guide (check [current pricing](https://platform.claude.com/docs/en/about-claude/pricing) for the model you choose):

- A typical PR with a few hundred changed lines is one request of a few thousand input tokens and a few thousand output tokens.
- The defaults cap input at roughly 300k tokens per run, plus output capped by `max_output_tokens` per request.

To spend less: narrow `include`, add `exclude` patterns, lower `max_chunks`, set `effort: low`, skip drafts (default), and use the `concurrency` block from the example so superseded pushes are cancelled.

## Limitations

- The model only sees the diff, not the rest of the repository. It cannot know that a function called in the diff already validates its input elsewhere, so some findings will be wrong. Treat comments as review suggestions, not verdicts.
- Comments can only be placed on head-side lines in the diff. Problems in deleted code or in unchanged code outside the hunks are mentioned in the summary at best.
- Token counts are estimated locally, not with the token-counting API, so chunk sizes are approximate (on the conservative side).
- When GitHub refuses the full diff as too large, the files endpoint is used; it returns at most 3000 files and omits patches for very large files, which are then treated like binary files and skipped.
- Dedupe is keyed on the code a comment points at. If that code changes, a still-relevant finding may be posted again; if the model files the same problem under a different category, it can also be posted twice.
- Fork PRs are not reviewed under `pull_request`, by design (see Security).
- Behavior against a live PR (comment placement, suggestion rendering, permission fallbacks) is covered by mocked tests here; GitHub's API is the final judge.

## Roadmap

- Optional repository context: fetch the full content of changed files (within budget) so the model sees code around the hunks.
- Prompt caching for the shared prefix when a large repository context is included.
- Resolve or mark outdated the bot's earlier comments whose code has since changed.
- Count tokens with the API's token-counting endpoint instead of estimating.
- A `workflow_dispatch` / label-triggered mode for reviewing fork PRs safely.
- Per-path instructions (for example stricter rules for `migrations/**`).

## Development

```sh
npm ci
npm run typecheck
npm run lint
npm test
npm run build   # writes dist/index.js; commit it with your change
```

Tests run offline: Octokit and the Anthropic client are stubbed. See [CONTRIBUTING.md](CONTRIBUTING.md).

Pull requests to this repository also run the action on themselves from the PR branch (`uses: ./`, see [`.github/workflows/self-review.yml`](.github/workflows/self-review.yml)). Without an `ANTHROPIC_API_KEY` repository secret that job takes the no-key path: it warns and passes.

## Contributing

Issues and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for setup, the project layout and the rule that `dist/` is rebuilt and committed with each change.

## License

[MIT](LICENSE)
