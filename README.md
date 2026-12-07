# CSCS OpenCode review

## Purpose

This repository provides on-demand, advisory reviews of GitHub pull requests.
GitHub-hosted runners in each participating repository execute OpenCode, which uses the CSCS inference service to inspect PR changes.
The workflow posts the resulting review as a PR Conversation comment.
Findings require human review and are not required merge checks.

## Consumer setup

Install a small caller workflow that invokes [.github/workflows/review.yml](.github/workflows/review.yml), the only supported consumer entry point.

### Requirements

- The consumer must use GitHub.com; repositories may belong to any organization or personal account.
  Public and private repositories can use the public shared workflows, subject to organization and repository Actions policies.
- Allow the caller's `contents: read` and `pull-requests: write` token permissions.
- Provide a `CSCS_INFERENCE_KEY` Actions secret at repository level or grant access to an organization secret.
  Use separate inference keys where repositories need independent budgets or revocation.

Workflow runs, artifacts, comments, and runner charges belong to the consumer.
No GitHub App, hosted receiver, PAT, registry credential, or CSCS-CI registration is required in a consumer.

### Install the caller

1. Review the changes and limitations in the [latest release](https://github.com/eth-cscs/cscs-oc-review/releases/latest).
2. Run this from the consumer repository root to download one caller as `.github/workflows/cscs-review.yml`.
   This overwrites an existing caller at that path.

   ```bash
   mkdir -p .github/workflows &&
     curl --fail --location --silent --show-error \
       https://github.com/eth-cscs/cscs-oc-review/releases/latest/download/cscs-review.yml \
       --output .github/workflows/cscs-review.yml
   ```

3. Review the downloaded file, configure the inference secret, and add optional review settings described below.
4. Merge the caller into the default branch, then [request a review](#request-and-result-behavior).

The caller must be on the default branch because GitHub dispatches `issue_comment` events from that branch; a caller in an unmerged PR will not run.
It pins the shared workflow to a full commit SHA, records the release in a version comment, and forwards only `CSCS_INFERENCE_KEY`.
Do not replace that explicit secret mapping with `secrets: inherit`.

### Review configuration

Add optional `.github/cscs-review-config.yml` on the consumer's default branch:

```yaml
allow-web: false
instructions-path: .github/cscs-review.md
references:
  - url: https://github.com/eth-cscs/stackinator.git
    ref: main
  - url: https://gitlab.example.org/team/schemas.git
    ref: refs/tags/v1
    mount-path: /references/schemas
```

All fields are optional.
Without configuration, web tools are disabled and no review-specific instructions or references are selected.
A present file must contain a YAML mapping; `{}` selects these defaults.
Unknown fields, duplicate keys, and incorrect types stop preparation.

To require another configuration file, add this input to the caller's `jobs.review` invocation:

```yaml
    with:
      config-path: rules/review.yml
```

An omitted or empty `config-path` discovers the optional default; a nonempty value requires that file.
Configuration and selected instruction files come from the default branch, not the PR head.
Their paths must be printable and repository-relative without parent traversal.
Files must be readable UTF-8 regular files within that checkout.
Internal symlinks are allowed; broken, looping, or escaping links fail.

### Project instructions

`instructions-path` selects one Markdown file.
Omitting it or setting it to an empty string selects no review-specific file.
Write project-specific review rules in that file.
Instructions can refer to supplied paths such as `/references/schemas`.

General repository guidance uses the first existing file in this order: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`.
An invalid selected file fails preparation rather than falling back to another source.
Nested instruction discovery and tool-specific rule imports are not supported.
Selected contents are preserved; a file selected as both general and review-specific guidance appears only once with review-specific priority.
Conflict priority is review-specific instructions, then general repository guidance, then default reviewer guidance.
This defines model behavior, not a guarantee of compliance.
Runtime controls are independent of these instructions.

### Reference material

Each `references` entry requires an anonymous HTTPS Git `url` and a `ref`.
GitHub, GitLab, and other Git hosts are supported; credentials, SSH URLs, URL queries, and fragments are rejected.
`ref` accepts a lowercase full 40-character commit SHA, branch, or tag.
Qualify a name as `refs/heads/name` or `refs/tags/name` if a branch and tag share it; revision expressions such as `main~3` are rejected.
Branches and tags are resolved for each review, so they can advance between runs.

Snapshots use depth 1, contain no `.git` directory, and are mounted read-only.
Submodules and Git LFS objects are not fetched.
An omitted `mount-path` uses `/references/<hostname>/<repository-path>`, with the repository path URL-decoded and its trailing `.git` removed.
Derived and custom paths must be strictly below `/references`, use ASCII letters, digits, `.`, `_`, or `-` in each component, and must not contain traversal or overlap another destination.
Set `mount-path` explicitly if the URL cannot produce a valid default destination.
Absolute, escaping, broken, or cyclic snapshot symlinks fail preparation.
Any fetch, validation, or preparation-deadline failure stops the review before inference.
The context's **Supplied reference material** section records each URL, requested ref, resolved commit, and container path.
That list contains provenance, not review instructions; instruction files inside references are not loaded as project guidance.

### Web access and private source

Set `allow-web: true` in the review YAML to enable search and fetch tools.
Search uses TinyFish without a separately configured search credential; service availability is best-effort.

Queries and fetched URLs can disclose repository details outside CSCS.
Disabling web tools does not restrict networking from the agent's shell.
Approve CSCS inference access and external-data policy before reviewing private source; this is not an exfiltration-proof sandbox.
Private-fork access depends on organization and fork-network permissions.
Private-fork and deleted-fork checkouts require a GitHub deployment check.
The workflow does not obtain access to private dependency repositories.

### Upgrades

To upgrade, download the caller from the new release and replace `.github/workflows/cscs-review.yml`, preserving any `config-path` override.
Review and merge the change.
The latest-release download URL selects a release; installed callers remain pinned to full SHAs and do not update automatically.

## Request and result behavior

### Request a review

Anyone with effective repository write access can post a new comment in an open PR's Conversation:

```text
/cscs-review Focus on cache invalidation and registry permissions.
```

The command must start the comment and is case-insensitive.
Separate optional focus text with a space, tab, CR, or LF.
Comment edits and inline diff comments do not trigger reviews.
Same-repository and public-fork PRs use the same entry point.
Authorization checks current GitHub permissions rather than `author_association`; maintain access maps to write access.
Noncommands and missing collaborators are skipped, while other permission API failures fail authorization.

### Results and retries

- An `eyes` reaction confirms receipt after entry-workflow authorization.
- The final review comment identifies the reviewed commit and links to the workflow run.
- A `confused` reaction indicates acknowledgement, review, or publication failure.
  Select **Re-run failed jobs** in Actions or post another command to retry.
  A successful retry removes that token user's failure reactions from the request comment.
- Cancellation leaves existing reactions unchanged.
  Clicking a reaction does not restart a run.
- Post another command after updating the PR head.
  Publication skips a result if its reviewed SHA no longer matches the current head, retaining the result as an artifact.
  The head check and comment creation are separate API calls, so a push between them can still race publication.

If OpenCode produces no final review text, the workflow fails without posting a review comment.
If a review is too long for a GitHub comment, the workflow does not post it; download the complete text from the `opencode-review` artifact.

### Context and concurrency

Each review receives PR metadata, the full merge-base diff, and all pages of previous reviews, Conversation comments, and inline threads, including replies and resolution/outdated state.
The complete context is mounted read-only at `/input/context.md`; inspection is instructed to read it in bounded ranges.
Missing or malformed history stops preparation rather than silently omitting discussion.
OpenCode is instructed to check earlier findings against the current code before reporting them again.

An authorized request replaces an earlier review of the same repository and PR.
Unauthorized comments cannot cancel reviews.
Different PRs and repositories run independently, subject to GitHub runner and inference-service capacity.
There is no organization-wide inference concurrency or spending controller.

## Limits and diagnostics

Consumers cannot override shared model settings, execution budgets, or executable plugins.
Consult these configuration sources for the current limits:

| Control | Definition |
| --- | --- |
| Model/provider selection, agent steps, output-token limits, reasoning effort | [config/opencode.json](config/opencode.json) |
| Trusted inference upstream and allowed proxy routes | [config/credential-proxy.json](config/credential-proxy.json) |
| Runtime timeouts, phase deadlines, termination grace, and progress cadence | [config/limits.json](config/limits.json); [field reference](docs/development.md#runtime-timing-policy) |
| Timing validation and derived execution/job budgets | [common/limits.py](common/limits.py) |
| GitHub job timeouts and artifact retention | [.github/workflows/review-worker.yml](.github/workflows/review-worker.yml) |

Agent `steps` count model iterations, not tool calls or total API requests.
The step allowance is an upper bound; the agent can stop earlier, independently of the phase deadline.
Output-token limits apply per request, include reasoning, and do not define a review-wide token budget.
Provider timeouts limit waits for response headers and gaps between response chunks, not the overall duration of an active stream.
The host execution deadline includes phase deadlines, termination grace, and startup overhead.

Finalization requires an established session and at least one successful source-inspection tool call, which proves neither coverage nor correctness.
Inspection stopped by a deadline, iteration limit, or token truncation can finalize gathered evidence with an incomplete-coverage banner.
Other inspection errors and all finalization failures produce no publishable fallback.

The runner logs progress counts, tool summaries, the current phase, and phase durations/stopping causes, not model text or tool arguments.
Failed reviews report a fixed failure reason in the Actions log, an error annotation, and the job summary; provider error text remains in the diagnostic artifact.
Workflow runs retain these artifacts:

| Artifact | Contents |
| --- | --- |
| `opencode-review` | Extracted final `review.md` |
| `opencode-review-diagnostics` | Counts, [phase durations and stopping causes](docs/development.md#phase-diagnostics), exit/cleanup status, step outcomes, and bounded recent error excerpts |

Inspect `opencode-review-diagnostics` from the failed workflow run for details.
Diagnostics replace known secrets and values in common credential assignments with `[REDACTED]`.
Error excerpts can still contain source text.
Prepared context, raw model events, reasoning, and stderr are not uploaded.
The provider maps returned reasoning through `compatibility.reasoningField`; missing reasoning events do not establish that the model generated none.

## Implementation and maintenance

- [Design](docs/design.md): workflow jobs, trusted source, credential separation, and final-response validation.
- [Development](docs/development.md): source layout, local checks, container tests, and source-file conventions.
- [Releases](docs/releases.md): image publication, source releases, local caller generation, and upstream post-release maintenance.
