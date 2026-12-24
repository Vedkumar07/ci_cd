# BMAD-informed CI/CD: setup and distribution guide

Prepared 28 October 2026. Source snapshot: 79d812b0b3c7fed72cbd9cd58849e0156ecc571e


## 1. BMAD-informed CI/CD

How it works • How to reproduce it • How to share it

> A working Next.js demonstration with automated failure evidence, Gemini explanations, Helm deployment diagnostics and human-controlled changes.

### What this guide answers

| Part | Questions answered |
| --- | --- |
| 01 / Understand | What runs on a push? Where does BMAD enter? What does Gemini receive? |
| 02 / Reproduce | How does a new user set up local tools, GitHub, GitLab and Helm Q&A? |
| 03 / Distribute | Can users pull a prepared environment and start with a few commands? What must be built first? |

### The central idea

Normal CI tools determine whether the app builds, tests and has required configuration. A separate reporter collects the failed-job evidence, adds repository context and BMAD review guidance, then asks a language model for an explanation. The report is advisory; a human changes code and decides whether to deploy.

### Current evidence

| Capability | Status at preparation |
| --- | --- |
| Local Python suite | 26 tests passed during this document preparation; model calls mocked. |
| GitHub + Gemini | User confirmed a live report with mode=ai. This guide did not independently replay that run. |
| Helm / kind | Prior local deployment and rollback diagnostics are recorded in docs/validation.md; not rerun for this guide. |
| GitLab integration | Reference YAML and adapter exist; no live GitLab validation claimed. |
| Reusable reporter / VM image | Design options in this guide; no published ready-to-pull image or one-command installer exists yet. |

Repository snapshot: 79d812b0b3c7fed72cbd9cd58849e0156ecc571e. Prepared 28 October 2026. Older README/runbook sections still describe the original Codex-first setup; the current GitHub workflow defaults to Gemini. This guide follows the inspected source.

Scope: the app is a Next.js demo in my-app/. The Java billing service in docs/poc-plan.txt is a proposed target, not an application implemented in this repository.

Sources: [docs/agent-context.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/agent-context.md), [docs/devops-context.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/devops-context.md), [docs/validation.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/validation.md)


## 2. The complete execution path

CI verification, explanation and deployment are separate flows.

```mermaid
flowchart LR
 A[Push / PR / MR] --> B[CI verification]
 B -->|failure| C[Evidence + BMAD guidance]
 C --> D[Gemini explanation]
 D --> E[Comment + artifact]
 H[Explicit human deployment] --> K[Helm + diagnostics]
```

### What happens when a developer pushes


- GitHub starts .github/workflows/test.yml on a push, pull request or manual workflow dispatch.
- The verify job installs Python dependencies; runs Python tests, Helm lint and config drift; then installs the app and runs lint, typecheck and build.
- The docker job runs only after verify succeeds and checks that the app image can be built.
- If verify or docker fails, failure-report collects bounded evidence, prepares the model prompt, saves the report, and posts or updates one bot comment when PR context exists.
- On a push without PR context, the report is retained as an artifact. A report does not turn the original failed pipeline into a successful pipeline.

### Where each component belongs

| Component | Responsibility |
| --- | --- |
| CI runner | Executes tools and jobs; owns pipeline status. |
| BMAD | Supplies rendered review instructions used as reference. |
| Gemini / optional Codex | Writes an explanation from supplied context and sanitized evidence. |
| Helm + Kubernetes | Apply an explicitly requested deployment and observe readiness. |
| Human reviewer | Checks evidence, applies fixes, reviews and authorizes deployment. |

The workflow uses fresh hosted runners. Your development VM is not automatically the runner, the model server or the deployment cluster. Each hosted run checks out the repository and installs its own required tools.

Sources: [.github/workflows/test.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/test.yml), [.github/workflows/deploy.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/deploy.yml), [scripts/poc/report.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/report.py)


## 3. Exactly where BMAD enters

BMAD provides the method; the model provides the language reasoning.

BMAD is a collection of structured development workflows and agent instructions. The installed Method module describes analysis, planning, implementation and validation as kinds of assistance, not a mandatory sequence. This POC uses a narrow part of validation: the bmad-code-review instructions.

### The integration in report.py


- The trusted Python reporter checks that AI is enabled, sending sanitized logs is approved, and the selected model credential is present.
- It invokes the official _bmad/scripts/render_skill.py renderer for .agents/skills/bmad-code-review.
- It renders with workflow.interactive=false and workflow.fixes=handoff. Depth is quick by default, or thorough if a job stage string contains deploy.
- It loads the rendered step files, adds repository documentation, Dockerfile, workflows and Helm sources, then attaches sanitized job evidence and any Q&A question.
- The prompt explicitly says to explain only, not execute workflow steps or delegate. It requests the stage, likely cause, confidence, supported file/line references and a suggested fix.
- Gemini receives the final prompt in a text-only generateContent call. The alternative Codex adapter runs in an isolated read-only session with tool activity rejected.

```bash
uv run --no-cache _bmad/scripts/render_skill.py \
  --project-root . --skill .agents/skills/bmad-code-review \
  --set workflow.interactive=false \
  --set workflow.fixes=handoff --set workflow.review=quick
```

The command above renders instructions; it is not a model call. report.py uses resolved absolute paths in its actual invocation. The full normal interactive BMAD review can use independent reviewers and triage; this reporter intentionally adapts its guidance into one explanation pass.

### What is pinned and why

docs/bmad/upstream.json records BMAD version 6.13.0-next at commit 61e01f82644c4bb533750cfa0d6d61ab61d2cc9b. Skills and generated setup files are already included in the project. New users should reuse the reviewed pinned files rather than install an unreviewed latest BMAD release. docs/agent-context.md is manually maintained context, not a claimed output of bmad-project-context.

> BMAD is not an API provider, CI scheduler, secret store or automatic fix engine. A deterministic report is still produced when the model is disabled or unavailable.

Sources: [scripts/poc/report.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/report.py), [docs/bmad/upstream.json](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/bmad/upstream.json), [.agents/skills/bmad-code-review/SKILL.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.agents/skills/bmad-code-review/SKILL.md), [.agents/skills/bmod-method/help/help.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.agents/skills/bmod-method/help/help.md)


## 4. Evidence, reports and failure handling

An explanation failure is separate from the application failure.

### The evidence contract

ci_api.py queries the CI platform for failed jobs. It collects at most ten failed jobs and caps each log at 8 KB. It can include a bounded diff when a valid base SHA is supplied, plus selected text diagnostics. Downloads are capped at 2 MB. The serialized evidence added to the model prompt is capped at 64 KB; the additional trusted source context is separate from that cap.

common.py redacts configured secret environment values and common credential patterns before truncation. Redaction is best-effort: it cannot prove every business-sensitive value or credential embedded in arbitrary application logs has been removed. The report process never needs a kubeconfig.

| File / result | Meaning |
| --- | --- |
| artifacts/evidence.json | Collected evidence used by the explanation adapter. |
| artifacts/report.md | Human-readable explanation or deterministic evidence summary. |
| artifacts/report.usage.json | Provider/model and returned token usage on success; availability reason on fallback. |
| mode=ai | A completed AI explanation was accepted. It does not certify the diagnosis is correct. |
| mode=fallback | The model path failed; the pipeline evidence summary was still generated. |
| mode=deterministic | AI was disabled. The baseline consumes no model tokens. |

### Provider behavior in this implementation


- Gemini uses a fixed Google HTTPS endpoint, a header credential and no tools. Redirects are rejected, the request times out after 180 seconds, and response reading is capped at 2 MB.
- Only a STOP completion with nonempty text is accepted. Partial, blocked and tool-like responses are rejected.
- The provider is called once: there is no automatic backoff/retry loop. A 503 high-demand error produces a fallback. A human may rerun later.
- Token usage comes from usageMetadata. Billed dollar cost is unknown; a failed request may have consumed tokens even when usage is unavailable.
- For Q&A, failure creates a sanitized .error.txt diagnostic instead of a new answer file. An older answer at the same path may still exist, so check the current command result.

The bot identifies its own comment with a stable marker and updates it instead of adding duplicates. Artifacts have a configured seven-day retention period; platform retention policies can affect actual availability.

Sources: [scripts/poc/ci_api.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/ci_api.py), [scripts/poc/common.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/common.py), [scripts/poc/report.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/report.py), [.github/workflows/test.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/test.yml)


## 5. Set up a fresh Linux machine

Existing commands: use these today after provisioning the prerequisites.

Use Linux x86_64 with Git, Python 3.10+ and venv support, Node.js 22 with npm, and network access to package and tool hosts. Use Python 3.12 to match CI. Docker with the Compose plugin is required for the app container; Docker access is also required for kind. Administrative installation of OS packages depends on your VM image.

### 1. Get the reviewed source

```bash
git clone https://github.com/Vedkumar07/ci_cd.git
cd ci_cd
git checkout 79d812b0b3c7fed72cbd9cd58849e0156ecc571e
```

This checkout is a reproducible read-only snapshot and leaves a detached HEAD. For new work, create a branch with git switch -c my-ci-setup. Review and select a newer release SHA if the team publishes one.

### 2. Install repository-local tools and dependencies

```bash
bash scripts/bootstrap-tools.sh
export PATH="$PWD/.tools/bin:$PATH"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-poc.txt
npm ci --prefix my-app
bash scripts/bootstrap-agent.sh --renderer-only
source .tools/agent.env
```

bootstrap-tools.sh downloads pinned Helm 3.19.0, kubectl 1.34.1 and kind 0.30.0 with upstream checksums. bootstrap-agent.sh installs uv 0.13.6; --renderer-only skips the optional Codex package. Files are local under .tools/. It is not a complete OS bootstrap and does not install Docker, Node.js or Git.

### 3. Verify before adding credentials

```bash
python3 -m unittest discover -s tests -v
helm lint deploy/helm/ci-cd
python3 scripts/poc/drift.py
npm run lint --prefix my-app
npm run typecheck --prefix my-app
npm run build --prefix my-app
python3 scripts/poc/demo.py
```

> Healthy inputs: requirements-poc.txt must use PyYAML==6.0.3, and staging BILLING_API_URL must be nonempty. The demo address is http://billing.staging.svc.cluster.local. These service URLs are illustrative; the frontend makes no billing request.

Sources: [README.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/README.md), [scripts/bootstrap-tools.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-tools.sh), [scripts/bootstrap-agent.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-agent.sh), [requirements-poc.txt](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/requirements-poc.txt), [deploy/helm/ci-cd/values-staging.yaml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/deploy/helm/ci-cd/values-staging.yaml)


## 6. Activate GitHub reporting

Hosted CI needs its own secrets and variables, even if local Q&A works.

### Repository settings

| Kind | Name | Value / purpose |
| --- | --- | --- |
| Actions secret | GEMINI_API_KEY | Google AI Studio key; never commit it or paste it in a PR. |
| Actions variable | POC_AI_PROVIDER | gemini |
| Actions variable | POC_GEMINI_MODEL | gemini-3.8-flash, or another model available to your project. |
| Actions variable | POC_AI_ENABLED | true |
| Actions variable | POC_LOG_POLICY_APPROVED | true only after approval to send sanitized evidence to Google. |

Create secrets under Settings → Secrets and variables → Actions, not the separate Agents secrets page. GitHub injects the model key only into the render step. The CI API credential is the job-scoped GITHUB_TOKEN, passed as GH_TOKEN only for collection/comment posting. Repository or organization settings must permit the workflow’s declared comment writes.

### First adoption test


- Copy or fork the repository into the organization’s own project, including .github, .agents, _bmad, scripts, docs, config-contract.json and the chart. Configure Actions settings in that destination.
- Create a same-repository test branch and PR. First confirm the healthy verification passes.
- Introduce a harmless, deliberate test failure on the disposable branch. Confirm verify fails and failure-report runs.
- Open failure-report → Render failure report. Check mode=ai and inspect the PR comment and report artifact. Verify the explanation cites evidence rather than claiming a fix was applied.
- Change the test failure and push again. Confirm the existing bot comment is updated. Restore the deliberate failure before merging.

### Where to read the result

Project → Actions → POC-2 CI → run → failure-report gives the job logs. Download failure-report for report.md, evidence.json and report.usage.json. The PR conversation contains the rendered comment when the workflow event has PR context. A manual dispatch or ordinary push does not supply that context.

### Expected access limits

Fork PRs are excluded from privileged reporting. Success-only pipelines skip failure-report by design. Gemini HTTP 404 indicates model availability; update POC_GEMINI_MODEL. HTTP 503 indicates temporary capacity, not necessarily a bad key. When rerunning an existing fallback, rerun all jobs because the reporter itself may have completed successfully.

Sources: [.github/workflows/test.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/test.yml), [scripts/poc/ci_api.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/ci_api.py), [docs/runbook.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/runbook.md)


## 7. Activate GitLab reporting

The GitLab path exists as a reference; validate it on your own instance.

Import the same repository into GitLab. .gitlab-ci.yml defines build, test, config, docker and deploy stages, with failure-report in .post. The reporter collects traces through GitLab’s API and writes a merge-request note when CI_MERGE_REQUEST_IID exists. Fork MR reporting is excluded by its rules.

| GitHub concept | GitLab equivalent / location |
| --- | --- |
| Pull request | Merge request → Overview/activity for the bot report. |
| Actions run | Project → CI/CD → Pipelines (navigation labels can vary by version). |
| Job log | Open the pipeline, then the failed job or failure-report. |
| Run artifact | Open failure-report and browse/download artifacts/. |
| Secrets / variables | Settings → CI/CD → Variables. |

### Variables to configure in GitLab

| Name | Purpose |
| --- | --- |
| GITLAB_REPORT_TOKEN | Masked/hidden token with API permission to read traces and create/update MR notes. |
| GEMINI_API_KEY | Masked/hidden model credential; available only to intended trusted runs. |
| POC_AI_PROVIDER | gemini; required because report.py’s local/default provider is codex. |
| POC_GEMINI_MODEL | gemini-3.8-flash or another accessible model. |
| POC_AI_ENABLED | true to override the reference YAML’s false default. |
| POC_LOG_POLICY_APPROVED | true only with approved log-data policy. |

The API token needs write-capable api scope for MR notes; read_api alone is insufficient. Set the lowest project role that works on your GitLab version. Protected variables may be absent on ordinary unprotected MR branches: match variable protection and branch trust deliberately.

### Runner and deployment prerequisites

Use a Docker executor runner. The reference Docker job assumes privileged Docker-in-Docker with a shared /certs/client volume; substitute your approved builder if that configuration is not permitted. The reference AI bootstrap installs Node.js/npm via apt and then the full Codex bootstrap even when Gemini is selected; this is functional overhead to remove before treating it as a standardized Gemini runner.

Deployment is a separate manual job on the default branch. It needs KUBECONFIG as a file variable, a reachable cluster and appropriate namespace access. Keep deployment credentials out of failure-report. Run scripts/poc/lint_ci.py against GitLab’s server CI Lint before enabling the pipeline; local YAML parsing alone is not equivalent.

> GitHub Actions secrets do not migrate to GitLab automatically. Local validation and the live GitHub result do not establish that GitLab tokens, runner permissions or MR posting work.

Sources: [.gitlab-ci.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.gitlab-ci.yml), [scripts/poc/ci_api.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/ci_api.py), [scripts/poc/lint_ci.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/lint_ci.py), [docs/runbook.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/runbook.md)


## 8. Helm deployment and DevOps Q&A

Choose the app-only demo, Kubernetes demo, or explanation mode.

### App-only: a few existing commands

```bash
git clone https://github.com/Vedkumar07/ci_cd.git
cd ci_cd
docker compose up --build
```

Open http://localhost:3000. compose.yaml starts the Next.js app with demo settings. It does not start a Kubernetes cluster or install the CI reporter/BMAD runtime. This is the shortest currently implemented app experience.

### Optional local Kubernetes deployment: human command

```bash
# After the local setup and validation on page 5:
bash scripts/local-cluster.sh
KUBECONFIG="$PWD/.tools/kubeconfig" \
  .tools/bin/kubectl -n poc2 port-forward service/poc2 3000:80
```

This explicitly changes the local demo cluster. The script creates/uses kind-poc2, builds and loads an image tagged from its content ID, then calls deploy.py. That entry point rechecks drift and runs Helm upgrade --install with --atomic --wait. A parallel watcher collects diagnostics while the release is changing, before a possible Helm rollback removes failure evidence.

### Local Gemini Q&A: no deployment

```bash
# Run inside the repository, with .venv and .tools/agent.env active.
read -rsp "Gemini API key: " GEMINI_API_KEY; echo
export GEMINI_API_KEY
export POC_AI_PROVIDER=gemini
export POC_GEMINI_MODEL=gemini-3.8-flash
export POC_AI_ENABLED=true
export POC_LOG_POLICY_APPROVED=true
python3 scripts/poc/report.py \
  --question "What does this chart deploy and how do environments differ?" \
  --output artifacts/qa.md
cat artifacts/qa.md
```

Only set the policy flag with approval. GitHub’s secret cannot be downloaded for local use. Q&A uses the supplied repository files; it does not query live cluster health, inspect Secret resources or run kubectl. It can explain probes, replicas and configuration flow, but cannot verify a service endpoint is actually reachable.

For remote deployment use the protected POC-2 Deploy workflow on main, supply KUBECONFIG_DATA, confirm runner-to-cluster connectivity, and ensure the cluster can pull the GHCR image. A kind kubeconfig from your laptop is not generally reachable from a GitHub-hosted runner.

Sources: [compose.yaml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/compose.yaml), [scripts/local-cluster.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/local-cluster.sh), [scripts/poc/deploy.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/deploy.py), [scripts/poc/diagnostics.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/diagnostics.py), [.github/workflows/deploy.yml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/deploy.yml)


## 9. Can others pull it and just run it?

Yes, with a packaged environment; select the scope before choosing the package.

There are three different deliverables: the application, a read-only reporting/Q&A tool, and a complete development lab including Docker and Kubernetes. The repository already packages the application. Packaging the other two is feasible but is additional work.

| Option | Best use | Current status / tradeoff |
| --- | --- | --- |
| Git clone + bootstrap | Engineers reproducing the current repo | Available now. Several commands; needs OS prerequisites and network downloads. |
| App Docker / Compose | Demonstrate the Next.js frontend | Available now. One startup command after clone; does not include reporter or Kubernetes. |
| Versioned reporter container | CI jobs, local explanations, repeatable Q&A | Recommended next deliverable. Must build/publish image and add a configurable input/output interface. |
| Prebuilt devcontainer | Engineers using a common editor environment | Proposed. Bundles tools and workspace configuration; Docker/Kubernetes access needs deliberate design. |
| Golden VM image | Training lab with Docker + kind + tooling | Proposed. Closest match to the full current machine; larger, OS/hypervisor-specific and needs updates. |
| cloud-init bootstrap | Teams already provisioning cloud VMs | Proposed. Reproducible first boot, but installs still need network access and host configuration. |

### Recommended approach

Publish a small, versioned reporter image first, distribute the repository as a template, and keep cluster deployment optional. This lets most users reuse the explanation flow without needing a Kubernetes lab. For workshops that require the whole stack, offer a separate VM image containing the same approved tool versions.

### What can be shared and what remains per user

Share scripts, pinned tool versions, BMAD source/provenance, templates, example config, tests and documentation. Each user or organization supplies its own Gemini credential, CI platform project, token permissions, registry permissions and optional cluster identity. An image cannot carry somebody else’s credits or account authorization safely.

> Do not publish a snapshot of the current VM unchanged. Build a clean distribution image from a recipe, excluding API keys, cloud credentials, SSH keys, kubeconfigs, runner registration tokens and shell history. A new instance must establish its own identity.

Container images package runtime files and dependencies; devcontainer prebuilds avoid rebuilding the same tool environment for every user. Packer and cloud-init support reproducible VM-image and first-boot workflows. These are proposed delivery mechanisms, not tools this repository already configures.

Sources: [Dockerfile](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/Dockerfile), [compose.yaml](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/compose.yaml), [scripts/bootstrap-tools.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-tools.sh), [scripts/bootstrap-agent.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-agent.sh)


## 10. A practical reporter-container design

Proposed implementation: the example below is not an existing published image.

### Build-time contract


- Create a reporter-specific Dockerfile. The existing Dockerfile is the Next.js runtime, not a reporting image.
- Include Python, the pinned Python dependencies and uv, the reporter scripts, pinned BMAD skills and official renderer, plus default non-secret context. Include Helm only if the tool exposes drift checking.
- Run the default command as a non-root user with a writable scratch area. Keep the model step separate from CI API collection/posting so it receives no platform or cluster token.
- Add explicit source-root, evidence-path and output-directory options. report.py currently derives its root from its own file location, reads fixed repo sources, and renders under _bmad/render. Mounting a random repo read-only is not a drop-in universal integration.
- Render BMAD into writable scratch or pre-render the approved variants when building the image. Check renderer/runtime dependencies so a cold run is repeatable without surprise package downloads.
- Publish a tested version and immutable digest to an organization registry; distribute the exact digest with the template. This guide does not publish or reserve an image name.

### Desired user experience after that work

```bash
# Illustrative ONLY. <REPORTER_IMAGE_DIGEST> is not published here.
read -rsp "Gemini API key: " GEMINI_API_KEY; echo
export GEMINI_API_KEY
docker run --rm --read-only --tmpfs /tmp \
  -e GEMINI_API_KEY -e POC_AI_PROVIDER=gemini \
  -e POC_AI_ENABLED=true -e POC_LOG_POLICY_APPROVED=true \
  -v "$PWD:/workspace:ro" -v "$PWD/artifacts:/output" \
  <REPORTER_IMAGE_DIGEST> \
  qa --source-root /workspace --output /output/qa.md \
  --question "Explain the Helm settings"
```

The qa subcommand and --source-root interface above are proposed and must be implemented. A release wrapper could create the output directory and reduce this to one short command. Use runtime secret injection; the model needs outbound HTTPS to Google, but not access to Docker or Kubernetes APIs.

### Acceptance gates before publication

Test a fresh Linux host, a cold cache, an empty/invalid key, unavailable models, 503 responses, untrusted evidence, bounded output and a read-only source mount. Verify deterministic fallback without a model key, successful Q&A with a user-supplied key, and no model access to CI/cluster credentials. Scan and sign the image according to the team’s release policy.

Sources: [scripts/poc/report.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/report.py), [scripts/poc/common.py](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/common.py), [Dockerfile](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/Dockerfile)


## 11. A reusable VM and a few-command installer

Proposed implementation: build from a recipe, not a personal machine snapshot.

### Golden VM recipe


- Choose a supported Linux x86_64 base image and target platform: for example, your chosen cloud image or local VM hypervisor. A Docker image cannot simply replace a bootable VM image.
- Use a version-controlled Packer recipe or equivalent image builder to install Git, Python/venv, Node.js 22, Docker/Compose and the pinned repository tools. Include a reviewed repository release and BMAD provenance.
- Run non-secret validation while building the image. Do not bake a running kind cluster, deployed workload, developer identity or pre-authorized kubeconfig into a shared image.
- On first boot, cloud-init or an equivalent mechanism creates unique machine/user identity and applies organization settings. Users provide credentials through the intended secret mechanism.
- Offer distinct commands for environment checks, deterministic demo, AI setup/Q&A and explicit local deployment. Starting the VM should not silently deploy to a real cluster.
- Publish the image version, base OS, tool manifest, checksum, source revision, change notes and update policy. Rebuild periodically to pick up reviewed security updates.

### Suggested wrapper interface

| Proposed command | Would do |
| --- | --- |
| ./pocctl doctor | Check architecture, versions, package pins, Docker and required configuration; print missing prerequisites. |
| ./pocctl setup --provider gemini | Install tools, verify BMAD setup and configure non-secret defaults. |
| ./pocctl demo | Run deterministic fixtures and drift checks with no paid model calls. |
| ./pocctl qa "question" | Explain repository sources with an explicitly supplied model key. |
| ./pocctl deploy-local | Explicitly create/update only the dedicated local kind demo. |

These wrapper commands do not exist yet. Their value would be a stable user interface over the existing scripts, with idempotent setup and useful diagnostics. A user could then clone the template, run setup, and start a demo in a few commands; cloud project creation, token permission approval and secret entry remain separate one-time tasks.

### Suggested rollout sequence

First publish a tagged, verified repository template and resolve stale documentation. Next add and test the wrapper on a clean VM. Then publish the reporter image for CI/local Q&A. Finally build a complete VM lab only if users need Docker/kind preinstalled. Success means a second person can reproduce the setup without inheriting your credentials or undocumented machine state.

> Adopting this for the actual Java billing service requires its source, Maven build, real chart/config binding, registry and cluster access. The demo’s placeholder scanner does not cover all Spring binding or external Config Server behavior.

Sources: [scripts/bootstrap-tools.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-tools.sh), [scripts/bootstrap-agent.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/bootstrap-agent.sh), [scripts/local-cluster.sh](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/local-cluster.sh), [docs/agent-context.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/agent-context.md), [docs/runbook.md](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/runbook.md)


## 12. Troubleshooting and source map

Use the evidence before changing credentials or skipping checks.

| Symptom | Check / next step |
| --- | --- |
| pip cannot install PyYAML | requirements-poc.txt should pin 6.0.3; null was a deliberate failure test. |
| Config drift: missing BILLING_API_URL | Check values-<env>.yaml and rendered ConfigMap; restore a nonempty demo value. |
| Gemini HTTP 404 | Select an available POC_GEMINI_MODEL. Current default is gemini-3.8-flash. |
| Gemini HTTP 503 | Temporary demand/capacity; retain fallback and rerun later. No automatic retry is implemented. |
| No report comment | Check PR/MR event context, same-project rules and comment permissions; inspect artifacts. |
| mode=ai but pipeline is red | The explanation succeeded; the original test/build/config failure still needs fixing. |
| ImagePullBackOff | Check image tag/repository, cluster network and pull access; read diagnostics. |
| Q&A has no new answer | Read artifacts/qa.error.txt and check command exit status; avoid reading an older answer as current. |

### Repository references

PDF links below use the inspected commit so a later branch edit does not silently change the referenced implementation. The editable Markdown version contains the same references.


- [.github/workflows/test.yml — GitHub verification and failure reporting](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/test.yml)
- [.github/workflows/deploy.yml — Manual deployment and separate failure report](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.github/workflows/deploy.yml)
- [.gitlab-ci.yml — GitLab reference pipeline](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/.gitlab-ci.yml)
- [scripts/poc/report.py — BMAD rendering, provider adapters, Q&A and fallback](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/report.py)
- [scripts/poc/ci_api.py — Evidence collection and comment posting](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/ci_api.py)
- [scripts/poc/drift.py — Required configuration vs rendered chart](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/drift.py)
- [scripts/poc/diagnostics.py — Deployment diagnostics](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/scripts/poc/diagnostics.py)
- [docs/bmad/upstream.json — BMAD provenance](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/bmad/upstream.json)
- [docs/runbook.md — Setup, permissions and activation](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/runbook.md)
- [docs/validation.md — Prior validation record; some entries predate live Gemini adoption](https://github.com/Vedkumar07/ci_cd/blob/79d812b0b3c7fed72cbd9cd58849e0156ecc571e/docs/validation.md)

### External primary references


- [Google: Gemini 3.8 Flash and generateContent migration](https://ai.google.dev/gemini-api/docs/generate-content/whats-new-gemini-3.8)
- [GitLab: job log navigation](https://docs.gitlab.com/ci/jobs/job_logs/)
- [GitLab: job artifacts](https://docs.gitlab.com/ci/jobs/job_artifacts/)
- [Docker: what a container image packages](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/)
- [Dev Containers: prebuilding reusable environments](https://containers.dev/guide/prebuild)
- [Packer: reproducible image-building documentation](https://developer.hashicorp.com/packer/docs)
- [cloud-init: first-boot machine configuration](https://cloudinit.readthedocs.io/en/latest/explanation/introduction.html)
