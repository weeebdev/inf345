---
theme: seriph
title: "INF345 — Lecture 13: Security Scanning & Module Wrap-up"
info: |
  INF345 — Fundamentals of DevOps
  Lecture 13 of 15
background: /cover-bg.svg
transition: fade
mdc: true
download: true
---

# INF 345 — Fundamentals of DevOps

## Lecture 13: Security Scanning & Module Wrap-up

<div class="pt-8 opacity-70">
Adil Akhmetov · Lesson 13
</div>

---
layout: default
---

# Recap — Lesson 12 (build, test, publish)

<v-clicks>

- Tests are green, but the image crashes on start. Which job should have caught it? <span v-click class="opacity-60">(the smoke test: run the image, `curl -f` a real endpoint)</span>
- Why publish only on a `v*` tag, not on every push to `main`? <span v-click class="opacity-60">(a release is a decision; every push is just work in progress)</span>
- What does `concurrency` with `cancel-in-progress: true` save you? <span v-click class="opacity-60">(minutes: a newer push cancels the stale run)</span>
- Where does `docker login ghcr.io` get its password in CI? <span v-click class="opacity-60">(`GITHUB_TOKEN`, with `packages: write` on that job only)</span>

</v-clicks>

---
---

# Today's agenda

<v-clicks>

- [ ] What's inside your image — and why "it works" isn't "it's safe"
- [ ] CVEs and severities: reading a scan report
- [ ] Trivy in the pipeline: a gate that can say "no"
- [ ] When the gate fails: fix, upgrade, or accept (and write down why)
- [ ] Secrets: how they leak, and what to do when one does
- [ ] The supply chain: dependencies and third-party actions
- [ ] The CI/CD module in one picture
- [ ] Lab 03 work time

</v-clicks>

---
layout: center
class: text-center
---

# The scenario

<div class="text-lg text-left mt-4 max-w-2xl mx-auto">

The notes API builds, passes its tests, starts, answers `/health`, and is
published on every tag. A security engineer pulls the image and runs one
command. The answer: dozens of known vulnerabilities — none of them in
code anyone on the team wrote.

</div>

<div v-click class="mt-8 text-xl font-bold">
Today: the pipeline learns to look inside the image before anyone ships it.
</div>

---
layout: section
transition: slide-left
---

# Block 1
## What's inside your image

---
---

# You wrote 200 lines. You ship thousands of packages.

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

```text
your image
├── your code            ~200 lines
├── pip packages         flask, werkzeug, jinja2, …
├── Python itself        the interpreter + stdlib
└── base OS (Debian)     libc, openssl, zlib, apt, …
```

</div>
<div>

<v-clicks>

- `FROM python:3.12-slim` brings a whole Debian userland with it.
- Every package in every layer can have a **known** bug.
- The image is **frozen** the day you built it. The world keeps finding bugs.
- So an image that was clean in September can be "critical" in December — without a single new commit.

</v-clicks>

</div>
</div>

---
---

# CVE: a bug with a name

<v-clicks>

- **CVE** = Common Vulnerabilities and Exposures: a public ID for one known flaw, e.g. `CVE-2024-6345`.
- Each CVE has a **severity**, usually from its CVSS score (0–10):

</v-clicks>

<div v-click class="mt-2">

| Severity | CVSS | Typical meaning |
|---|---|---|
| **CRITICAL** | 9.0–10 | remote, no login needed, full takeover |
| **HIGH** | 7.0–8.9 | serious, but needs some condition |
| **MEDIUM** | 4.0–6.9 | limited impact or hard to reach |
| **LOW** | 0.1–3.9 | mostly theoretical |

</div>

<div v-click class="mt-4 text-sm opacity-80">
A scanner doesn't find new bugs. It compares the package versions in your image against a database of known ones.
</div>

---
---

# Trivy: one command

```bash
trivy image python:3.12-slim
```

```text {all|3|5-6|7}
python:3.12-slim (debian 12)
============================
Total: 41 (UNKNOWN: 0, LOW: 27, MEDIUM: 9, HIGH: 4, CRITICAL: 1)

│ Library │ Vulnerability  │ Severity │ Installed │ Fixed  │
│ openssl │ CVE-XXXX-XXXX  │ HIGH     │ 3.0.11-1  │ 3.0.15 │
│ zlib1g  │ CVE-XXXX-XXXX  │ CRITICAL │ 1.2.13    │        │
```

<v-clicks>

- **Installed** vs **Fixed**: a newer version exists → you can fix it by upgrading.
- An empty **Fixed** column: no fix exists yet. Nobody can upgrade their way out — today.
- Numbers change every week: the database is updated daily (the output above is an illustration).

</v-clicks>

---
---

# Think — 30 seconds

<div class="text-2xl mt-6 max-w-2xl mx-auto">
Your image had <b>0 CRITICAL</b> on Monday. On Friday the same image,
same tag, shows <b>2 CRITICAL</b>. Nobody pushed anything.
<br/><br/>What changed?
</div>

<div v-click class="mt-8 text-lg max-w-2xl mx-auto text-left">

The **vulnerability database**, not the image. New CVEs were published for packages you
already had. That's why you scan on every build — and why real teams also rescan
images that are already running.

</div>

---
layout: section
transition: slide-left
---

# Block 2
## Trivy in the pipeline

---
---

# A scan job that can say "no"

```yaml {all|2|6|8|9|10|11}
  scan:
    needs: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: aquasecurity/trivy-action@v0.36.0   # a pinned release
        with:
          image-ref: notes:${{ github.sha }}
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"
```

<v-clicks>

- `needs: build` — scan the image you **just built**, not some other one.
- `severity` — which findings count. Lab 03: `CRITICAL`; the capstone: `CRITICAL,HIGH`.
- `ignore-unfixed` — don't fail on what nobody can fix yet.
- `exit-code: "1"` — **this** turns a report into a gate. Without it the job is always green.

</v-clicks>

---
---

# Where the scan sits

```mermaid {scale: 0.8}
flowchart LR
  L[lint] --> T[test] --> B["build +<br/>smoke"] --> S["scan<br/>Trivy"]
  S -- "tag v*" --> P["publish<br/>GHCR"]
  S -. "CRITICAL found" .-> X["❌ stop:<br/>nothing published"]
```

<v-clicks>

- **After** build: there's nothing to scan before the image exists.
- **Before** publish: a vulnerable image never reaches the registry.
- `publish` has `needs: scan`, so a red scan blocks the release automatically.

</v-clicks>

---
---

# Predict

<div class="text-xl mt-4 max-w-2xl mx-auto">

The scan step is missing `exit-code: "1"`. Trivy finds 3 CRITICAL.
You push a `v1.0.0` tag. What happens?

</div>

<div class="mt-4 text-lg opacity-70 text-center">Type it in chat.</div>

<div v-click class="mt-8 text-lg max-w-2xl mx-auto text-left">

The scan job prints the table and stays **green**. `publish` runs.
An image with 3 known critical holes is now in GHCR, tagged `v1.0.0`.
A gate that can't fail isn't a gate.

</div>

---
---

# Scan more than the OS

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

| Command | Looks at |
|---|---|
| `trivy image notes:dev` | OS packages **and** pip packages in the image |
| `trivy fs .` | dependency files in the repo (`requirements.txt`) |
| `trivy config .` | misconfigurations: `Containerfile`, Compose, K8s |
| `trivy fs --scanners secret .` | passwords and keys in the files |

</div>
<div>

<v-clicks>

- `image` is the one the pipeline gates on: it scans what you **ship**.
- `config` catches things like "the container runs as root" — the same rule you learned in Lecture 6.
- All four run locally too: the pipeline is just the same command, run every time.

</v-clicks>

</div>
</div>

---
---

# Quick check

<div class="text-xl mt-4 max-w-2xl mx-auto text-left">

Your scan uses `severity: CRITICAL`. A HIGH vulnerability with a known fix
is in `openssl`. Does the pipeline fail? Should you care?

</div>

<div v-click class="mt-8 text-lg opacity-70 text-left max-w-2xl mx-auto">

It doesn't fail: HIGH isn't in the list. But yes, care — the fix exists.
The threshold is a **team decision**: Lab 03 starts at CRITICAL, the capstone
raises it to HIGH. Raise it as your base image gets cleaner.

</div>

---
layout: section
transition: slide-left
---

# Block 3
## When the gate fails

---
---

# Red scan: three moves, in this order

<v-clicks>

1. **Rebuild on a newer base.** Most findings live in the base image. `python:3.12-slim` from today has fixes that last month's didn't.
2. **Upgrade the package.** In the final stage: `apt-get update && apt-get upgrade -y` (and clean the apt lists), or bump the pip version in `requirements.txt`.
3. **Accept it — in writing.** No fix exists, or it doesn't affect you: add the CVE to `.trivyignore` with a reason.

</v-clicks>

<div v-click class="mt-6 p-4 border-l-4 border-amber-400 text-sm">

**Never:** remove `exit-code`, lower `severity` until it's green, or delete the scan job.
That doesn't fix the image — it just stops you from seeing it.

</div>

---
---

# Accepting a risk: `.trivyignore`

```text
# CVE-2024-XXXXX — zlib, no fixed version in Debian 12 yet.
# We don't use the affected function (MiniZip). Review on 2027-01-15. — Adil
CVE-2024-XXXXX
```

<v-clicks>

- One line per CVE, a comment **above** it: what, why it's safe, when to look again, who decided.
- It's in git, so it's reviewed in a pull request like any other change.
- An ignore file with 40 lines and no comments is a red flag: the gate is just switched off slowly.

</v-clicks>

<div v-click class="mt-4 text-sm opacity-80">
In the capstone report, "scan exceptions" is one of the <b>Decisions</b> you can write about.
</div>

---
---

# Smaller image, fewer findings

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

| Base | Roughly what's inside |
|---|---|
| `python:3.12` | full Debian + build tools |
| `python:3.12-slim` | minimal Debian |
| `python:3.12-alpine` | musl + busybox |
| distroless | your app and its runtime only, no shell |

</div>
<div>

<v-clicks>

- Every package you don't ship is a CVE you never get.
- Multi-stage (Lecture 4): compilers stay in the build stage, so they never reach the scan.
- The trade-off: less to debug with — no shell, no `apt`, sometimes no `curl` for your healthcheck.

</v-clicks>

</div>
</div>

---
layout: section
transition: slide-left
---

# Block 4
## Secrets

---
---

# How secrets leak

<v-clicks>

- A password hard-coded "just for testing", then committed.
- `.env` committed because `.gitignore` was added one commit too late.
- `echo $TOKEN` in a CI step for debugging — now it's in the job log.
- A key baked into the image: `COPY . .` copied `.env` too. Every `docker pull` gets it.

</v-clicks>

<div v-click class="mt-6 text-lg">

Deleting the line in the next commit **doesn't** remove it: it's still in the git history,
in every clone, and in every fork.

</div>

---
---

# Catch it before it lands

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

### In GitHub

- **Secret scanning** and **push protection** for public repos: a push containing a known token format is **blocked**.
- **Actions secrets**: `${{ secrets.NAME }}` — encrypted, and masked as `***` in logs.

</div>
<div>

### In your pipeline / laptop

```bash
trivy fs --scanners secret .
gitleaks detect           # scans the git history
```

- `.dockerignore` with `.env` and `.git` — so `COPY . .` can't take them.
- `.env.example` in git, `.env` never.

</div>
</div>

---
---

# A secret leaked. Now what?

<v-clicks>

1. **Revoke / rotate it first.** Assume it's already been copied — bots scan public GitHub within minutes.
2. **Then** clean up: remove it from the code, move it to a secret store or `.env`.
3. Check what it could reach: logs, who used it, since when.
4. Rewriting history (`git filter-repo`) is optional cleanup, **not** the fix.

</v-clicks>

<div v-click class="mt-8 text-xl text-center">
The order matters: <b>rotate, then clean</b>. Never the other way round.
</div>

---
layout: section
transition: slide-left
---

# Block 5
## The supply chain

---
---

# Your pipeline runs other people's code

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

```yaml
- uses: actions/checkout@v4
- uses: actions/setup-python@v5
- uses: aquasecurity/trivy-action@v0.36.0
```

</div>
<div>

<v-clicks>

- Every `uses:` runs someone else's code **with your token and secrets**.
- A tag like `@v4` can be moved to a different commit by whoever controls that repo.
- **March 2025, `tj-actions/changed-files`:** an attacker repointed its tags to a malicious commit that printed CI secrets into public logs — in thousands of repos at once.

</v-clicks>

</div>
</div>

---
---

# Pin what you run

```yaml
# a tag: convenient, but it can move
- uses: aquasecurity/trivy-action@v0.36.0

# a full commit SHA: can't move. The comment says which release it is.
- uses: aquasecurity/trivy-action@<40-character commit sha>   # v0.36.0
```

<v-clicks>

- Pin third-party actions to a **commit SHA**; keep the version in a comment.
- Same idea for images: `python:3.12-slim@sha256:…` pins the exact base.
- Then let a bot propose updates (next slide) — pinned doesn't mean frozen forever.
- And keep `permissions:` minimal: a compromised action can only do what your token allows.

</v-clicks>

---
---

# Dependabot: updates as pull requests

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: pip
    directory: /
    schedule: { interval: weekly }
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
  - package-ecosystem: docker
    directory: /
    schedule: { interval: weekly }
```

<v-clicks>

- A new version → a pull request → **your pipeline** tests it, builds it, scans it.
- Green? Merge. Red? You learned it before production did.
- This is why the pipeline matters: updates are only safe when checking them is cheap.

</v-clicks>

---
---

# Quick check

<div class="text-xl mt-4 max-w-2xl mx-auto text-left">

A teammate writes `- uses: some-user/deploy-action@main` in the deploy job,
which has your production SSH key. What's the risk, and two fixes?

</div>

<div v-click class="mt-8 text-lg opacity-70 text-left max-w-2xl mx-auto">

Whatever is on `main` of that repo **today** runs with your production key —
and it can change tomorrow. Pin it to a commit SHA (after reading the code),
and give that job only the secrets and permissions it needs.

</div>

---
layout: section
transition: slide-left
---

# Block 6
## The CI/CD module in one picture

---
---

# Lab 03: what each job guards against

| Job | It stops… | Lecture |
|---|---|---|
| **lint** | sloppy code, unused imports, obvious bugs | 11 |
| **test** (matrix, coverage ≥ 80 %) | broken behaviour, on more than one Python | 11, 12 |
| **build** | "works on my machine": one image, built the same way every time | 12 |
| **smoke test** | an image that builds but doesn't start or answer | 12 |
| **scan** | known vulnerabilities reaching users | 13 |
| **publish** (tag only, after scan) | releasing something nobody decided to release | 12 |

<div v-click class="mt-6 text-center text-lg">
Each job is a question. The release happens only when every answer is "yes".
</div>

---
---

# Guardrails that apply to every job

<div class="grid grid-cols-3 gap-4 text-sm mt-4">
<div class="p-3 rounded bg-gray-500/10">

### Least privilege

`permissions: { contents: read }` at the top; `packages: write` only on `publish`.

</div>
<div class="p-3 rounded bg-gray-500/10">

### Cost

`concurrency` cancels stale runs; `timeout-minutes` on every job; few big jobs over many tiny ones.

</div>
<div class="p-3 rounded bg-gray-500/10">

### Evidence

Test reports uploaded with `if: always()`; the image tagged with the commit it came from.

</div>
</div>

<div v-click class="mt-8 text-lg text-center">
"Shift left": every check runs as early and as cheaply as possible — on your laptop first, then on every push.
</div>

---
---

# Containers + Ansible + CI/CD

```mermaid {scale: 0.7}
flowchart LR
  C["Containers<br/>weeks 3–6<br/><i>what</i> we ship"] --> CI["CI/CD<br/>weeks 11–13<br/><i>when</i> it's safe to ship"]
  A["Ansible<br/>weeks 7–10<br/><i>where</i> and <i>how</i> it runs"] --> CI
  CI --> Cap["Capstone<br/>weeks 14–15<br/>all three, one repo"]
```

<div v-click class="mt-6 text-lg text-center">
Next week the pipeline stops at "published" no more: it deploys — staging on every push, production on a tag.
</div>

---
layout: section
transition: slide-left
---

# Block 7
## Lab 03 work time

---
---

# Lab 03 — the checklist

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

- [ ] `lint` → `test` → `build` → `scan` → `publish`, chained with `needs:`
- [ ] `test`: matrix 3.11 + 3.12, coverage ≥ 80 %, report uploaded with `if: always()`
- [ ] `build` + smoke test: `curl -f` on `/health`
- [ ] `scan`: Trivy pinned, on the built image, `CRITICAL`, `exit-code: "1"`
- [ ] `publish`: `v*` tags only, `ghcr.io`, `GITHUB_TOKEN`, `packages: write`
- [ ] `permissions`, `concurrency`, `timeout-minutes`

</div>
<div>

<v-clicks>

- Push to `main`; read the grader's `FAIL:` lines in **Actions → classroom.yml → Summary**.
- Your own `ci.yml` being green is **not** your score.
- Push a tag (`git push origin v1.0.0`) and find the image under **Packages**.
- Stuck more than an hour? Ask, with the error and what you tried.

</v-clicks>

</div>
</div>

---
---

# Common mistakes we already see

| Symptom | Cause | Fix |
|---|---|---|
| Trivy prints CRITICAL, job is green | no `exit-code: "1"` | add it |
| Trivy fails on CRITICAL | it's working | newer base, `apt-get upgrade`, or bump the package |
| Tag pushed, nothing ran | no `tags: ["v*"]`, or the tag wasn't pushed | add the trigger; `git push origin v1.0.0` |
| Smoke test passes on a 500 | `curl` without `-f` | `curl -fsS` |
| ruff fails on CI, not locally | unused import, different config | `ruff check --isolated .` before pushing |

---
---

# By the end of this lesson, you should be able to

<v-clicks>

- [ ] Explain what a CVE and its severity are, and why a frozen image gets "worse" over time
- [ ] Add a Trivy scan that fails the pipeline, between build and publish
- [ ] Choose between fixing, upgrading and documenting an exception when the scan fails
- [ ] Keep secrets out of git, logs and images — and know to rotate first when one leaks
- [ ] Pin third-party actions and keep dependencies updated with Dependabot
- [ ] Say what each job of a CI/CD pipeline protects against

</v-clicks>

---
layout: default
---

# Before next lecture

- [ ] Finish **Lab 03** — due **Wed, Nov 25, 23:59**
- [ ] Run `trivy image` on your Lab 03 image locally and read one finding end to end
- [ ] Check your repos: is any `.env` committed? Is there a `.dockerignore`?

<div class="mt-8 text-sm opacity-60">
Next time: the capstone — everything from the course, in one repo, from a commit to a running deployment.
</div>

---
layout: end
---

# Next lecture

Capstone kickoff — containers, Ansible and CI/CD together:
ship one service end to end.
