---
theme: seriph
title: "INF345 — Lecture 14: Capstone Kickoff"
info: |
  INF345 — Fundamentals of DevOps
  Lecture 14 of 15
background: /cover-bg.svg
transition: fade
mdc: true
download: true
---

# INF 345 — Fundamentals of DevOps

## Lecture 14: Capstone Kickoff

<div class="pt-8 opacity-70">
Adil Akhmetov · Lesson 14
</div>

---
layout: default
---

# Recap — Lab 03 (your pipeline)

<v-clicks>

- Trivy prints CRITICAL findings, but the `scan` job is green. Why? <span v-click class="opacity-60">(no `exit-code: "1"` — Trivy reports, but never fails the job)</span>
- You pushed a `v1.0.0` tag and nothing ran. Two possible reasons? <span v-click class="opacity-60">(no `tags: ["v*"]` under `push:` — or you pushed the commit, not the tag: `git push origin v1.0.0`)</span>
- The smoke test passes even though `/health` answers 500. <span v-click class="opacity-60">(`curl` without `-f` exits 0 on an HTTP error)</span>
- Your `ci.yml` is green. Is that your score? <span v-click class="opacity-60">(no — the score comes from the grader's `classroom.yml` run)</span>

</v-clicks>

---
---

# Today's agenda

<v-clicks>

- [ ] **Recap** and today's outcomes · *3 min*
- [ ] **The course in 12 minutes:** every module, in ideas and in practice · *12 min*
- [ ] **Feedback on Lab 03** · *guided* — three mistakes, three fixes · *3 min*
- [ ] **Capstone kickoff** · *facilitated* — what you build, how it's graded, your questions · *15 min*
- [ ] **Start now** · *autonomous* — 8 min live on my screen, then 14 min on your own repo · *22 min*
- [ ] **Did we get there?** and your plan to Monday · *5 min*

</v-clicks>

<div v-click class="mt-10 text-sm opacity-70">
One deadline for everything: <b>Monday, 7 December, 23:59 (Almaty)</b>.
</div>

---
---

# By the end of this lesson, you will be able to

<v-clicks>

1. **Name** the two most common Lab 03 mistakes and the fix for each
2. **Draw** the capstone: image → Compose stack → Ansible role → pipeline with staging and production
3. **State** how the 100 capstone points split: code 40, report 30, video 30
4. **Run** `scripts/my-ports.sh` and `scripts/my-questions.sh` in your own repo
5. **Push** a first commit and read your score from the grader's output

</v-clicks>

<div v-click class="mt-6 text-sm opacity-70">
We'll check each one at the end.
</div>

---
layout: center
class: text-center
---

# Why this matters

<div class="text-lg text-left mt-4 max-w-2xl mx-auto">

All term you built the pieces one at a time: an image, a Compose stack,
an Ansible role, a pipeline. Each one worked on its own.
In a real team nobody ships a piece. They ship a **service**.

</div>

<div v-click class="mt-8 text-xl font-bold">
The capstone: one commit goes all the way to a running deployment —
and you can explain every step.
</div>

---
layout: section
transition: slide-left
---

# Block 1
## The course in 12 minutes

---
---

# The course in one picture

<div class="grid grid-cols-5 gap-3 text-xs mt-4">
<div class="p-3 rounded bg-gray-500/10">

### Weeks 1–2
**Foundations**

1 · the DevOps landscape<br/>
2 · Git, GitHub, Linux CLI

</div>
<div class="p-3 rounded bg-gray-500/10">

### Weeks 3–6
**Containers**

3 · containers 101<br/>
4 · images, multi-stage<br/>
5 · networking, volumes<br/>
6 · security

<div class="opacity-60 mt-2">Lab 01 · RHA DO188</div>

</div>
<div class="p-3 rounded bg-gray-500/10">

### Weeks 7–10
**Automation**

7 · Ansible basics<br/>
8 · playbooks, roles<br/>
9 · idempotence, Molecule<br/>
10 · Ansible in production

<div class="opacity-60 mt-2">Lab 02 · RHA RH294</div>

</div>
<div class="p-3 rounded bg-gray-500/10">

### Weeks 11–13
**CI/CD**

11 · GitHub Actions<br/>
12 · build, test, publish<br/>
13 · security scanning

<div class="opacity-60 mt-2">Lab 03 · GitHub</div>

</div>
<div class="p-3 rounded border-2 border-amber-400">

### Weeks 14–15
**Capstone**

**14 · kickoff ← you are here**<br/>
15 · wrap-up

<div class="opacity-60 mt-2">Final Exam · due 7 Dec</div>

</div>
</div>

<div v-click class="mt-8 text-center">
Three modules, three labs. The capstone puts all three in one repo.
</div>

---
---

# Foundations · weeks 1–2

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

- **DevOps:** the people who build software also run it — a culture first, tools second.
- **Git** stores snapshots: working tree → staging → commit.
- A **branch** is just a pointer; work lands on `main` through a **pull request**.
- **Fast feedback:** every push is checked automatically, in minutes.

</v-clicks>

</div>
<div v-click>

### CALMS

| | |
|---|---|
| **C**ulture | Dev and Ops own the service together |
| **A**utomation | if you do it twice, script it |
| **L**ean | small batches, less waiting |
| **M**easurement | decide from data, not opinions |
| **S**haring | knowledge and tools are shared |

</div>
</div>

---
---

# Foundations in practice: one change, start to finish

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

```bash {1|2|3|4}
git status                    # what changed?
git add README.md             # stage it
git commit -m "Document idempotence check"
git push                      # share it
```

</div>
<div>

<v-clicks>

- `add` moves the change to **staging**; `commit` records a **snapshot**; `push` sends it to GitHub.
- On GitHub, the push starts the **checks** — your practices were graded this way all term.
- Green checks + a review → **merge** into `main`.
- Small, frequent commits: easy to review, easy to undo. That's **Lean** in practice.

</v-clicks>

</div>
</div>

---
---

# Containers · weeks 3–6

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

- **Image** = read-only layers; **container** = a running instance of it.
- **Layer order** is the cache; **multi-stage** leaves build tools behind.
- Containers find each other **by name** on a user-defined network; data lives in a **named volume**; **Compose** describes it all.
- **Security:** non-root numeric uid, minimal pinned base, no secrets in layers, scan the result.

</v-clicks>

</div>
<div>

```dockerfile
FROM golang:1.23 AS builder
RUN CGO_ENABLED=0 go build -o /out/server .

FROM alpine:3.20
COPY --from=builder /out/server /usr/local/bin/server
USER appuser
```

```bash
docker compose up -d
```

</div>
</div>

---
---

# Containers in practice: ~800 MB → ~15 MB

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

### Before — one stage

```dockerfile
FROM golang:1.23
COPY app/ .
RUN go build -o server .
CMD ["./server"]
```

The compiler ships with the app: **~800 MB**.

</div>
<div v-click>

### After — two stages

```dockerfile
FROM golang:1.23 AS builder
COPY app/ .
RUN CGO_ENABLED=0 go build -o /out/server .

FROM alpine:3.20
COPY --from=builder /out/server /usr/local/bin/
USER appuser
CMD ["server"]
```

Same binary, **~15 MB** — and nothing to attack but the app (Lecture 4).

</div>
</div>

---
---

# Automation with Ansible · weeks 7–10

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

- **Inventory** says where, **playbook** says what, **modules** do it — declaratively.
- **Roles** bundle tasks, defaults, templates and handlers; precedence decides which variable wins.
- **Idempotent:** the second run says `changed=0`. **Molecule** tests a role: converge → idempotence → verify.
- **Production:** one playbook, separate staging and production inventories; `ansible-vault` + `no_log` for secrets.

</v-clicks>

</div>
<div>

```bash
ansible-playbook -i inventories/staging site.yml --check --diff
ansible-playbook -i inventories/production site.yml
molecule test
```

</div>
</div>

---
---

# Automation in practice: a task that lies

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

### Before

```yaml
- ansible.builtin.shell: >
    echo "APP_ENV=prod" >> /tmp/app/.env
```

- Run it twice → the line is there **twice**.
- Reports `changed` on **every** run — the recap can't be trusted.

</div>
<div v-click>

### After

```yaml
- ansible.builtin.lineinfile:
    path: /tmp/app/.env
    line: APP_ENV=prod
    create: true
```

- Describes the **state**, not the steps.
- Second run: `ok`, **`changed=0`** — what Molecule's idempotence check and the capstone grader look for (Lecture 9).

</div>
</div>

---
---

# CI/CD with GitHub Actions · weeks 11–13

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

<v-clicks>

- A **workflow**: triggers (`on:`) → **jobs** on runners → **steps**; `needs:` sets the order.
- **Matrix** tests several versions; **cache** speeds up; **artifacts** keep results.
- **Build** the image once, **smoke-test** it, **scan** it, **publish** only on a `v*` tag.
- **Least privilege:** `contents: read` by default, write only where needed; `concurrency`, timeouts.

</v-clicks>

</div>
<div>

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
permissions:
  contents: read
jobs:
  test:  { needs: lint, … }
  build: { needs: test, … }
```

</div>
</div>

---
---

# CI/CD in practice: the `needs:` chain

```mermaid {scale: 0.8}
flowchart LR
  L[lint] --> T["test<br/>3.11 · 3.12"] --> B["build +<br/>smoke test"] --> S["scan<br/>Trivy"] --> P{"tag v*?"}
  P -- yes --> G[("publish<br/>ghcr.io")]
  P -- no --> X[stop]
```

```yaml
  build:   { needs: test, … }
  scan:    { needs: build, … }
  publish: { needs: scan, if: "startsWith(github.ref, 'refs/tags/v')",
             permissions: { contents: read, packages: write }, … }
```

<v-clicks>

- A red job stops everything after it: no image from failing tests, no publish of a vulnerable image.
- Only `publish` can write — and only for a release tag (Lab 03).

</v-clicks>

---
---

# What you can do at the end of the course

| You can… | Learned in | Assessed by |
|---|---|---|
| **Explain** containers vs VMs, and why it matters | Foundations, Containers | RHA DO188 labs |
| **Write** a secure, non-root Containerfile | Containers | Practices 03–06 · Lab 01 |
| **Write** an idempotent Ansible playbook | Automation | Practices 07–10 · Lab 02 |
| **Build** a working CI/CD pipeline in GitHub Actions | CI/CD | Practices 11–12 · Lab 03 |
| **Adapt** DevOps tooling to a new problem | all of it | **Capstone**: code, report, video |

<div v-click class="mt-6 text-sm opacity-80">
The first four you have practised. The capstone checks the fifth: all of
them, together, on a service you haven't deployed before.
</div>

---
---

# How the course is assessed

<div class="grid grid-cols-2 gap-8 text-sm">
<div>

| Assessment | % |
|---|---|
| Lab 01 — Containers | 15 |
| Lab 02 — Automation | 15 |
| Lab 03 — CI/CD | 15 |
| Weekly practices (best 10) | 10 |
| Attendance | 5 |
| **Final Exam — Capstone** | **40** |

</div>
<div v-click>

### The capstone's 40 %

| Part | Share | Graded by |
|---|---|---|
| Code | 40 | autograder |
| Report | 30 | teacher |
| Video | 30 | teacher |

Many small, fast checks all term; one integration project at the end.

</div>
</div>

---
---

# How the tools fit

```mermaid {scale: 0.75}
flowchart LR
  A["Maru<br/>Accept"] --> R["your private repo<br/>weeebdev-edu"]
  R -- "git push" --> G["GitHub Actions<br/>classroom.yml"]
  G -- "score in minutes" --> M[("Maru<br/>gradebook")]
  H["Red Hat Academy<br/>DO188 · RH294"] -- "Labs 01–02<br/>lab completion" --> M
```

<v-clicks>

- **Maru**: one place to accept work, see scores, attendance and grades.
- **GitHub Actions** grades every push — practices, Lab 03, the capstone code.
- **Red Hat Academy** cloud labs graded Labs 01 and 02.
- The capstone report and video are read by the teacher; the score lands in the same gradebook.

</v-clicks>

---
---

# → The capstone uses all of it

| Capstone part | Comes from | Weeks |
|---|---|---|
| **Image**: multi-stage, non-root, `HEALTHCHECK` | Containers | 4, 6 |
| **Compose stack**: app + postgres, volume, network | Containers | 5 |
| **Ansible role**: templates, inventories, Molecule | Automation | 8–10 |
| **Pipeline**: test, scan, publish, deploy | CI/CD | 11–13 |

<div v-click class="mt-8 text-center text-lg">
Nothing here is new. What's new is making the pieces work <b>together</b>.
</div>

---
layout: section
transition: slide-left
---

# Block 2 · guided
## Feedback on Lab 03

---
---

# Feedback on Lab 03: three mistakes, three fixes

<div class="text-sm opacity-70 mb-2">From the grader's first run on each of your 68 pipelines — 45 were already 100.</div>

| Mistake | Wrong | Right |
|---|---|---|
| **ruff fails** <span class="opacity-60">(10)</span> | `import os` left in, never used | delete it; run `ruff check --isolated .` before you push |
| **Least privilege left as a TODO** <span class="opacity-60">(5)</span> | no top-level `permissions:` / `concurrency:` | `permissions: { contents: read }` + `concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: true }` |
| **Test report missing** <span class="opacity-60">(4)</span> | `--cov-report=xml`, upload without `if: always()` | `--junitxml=report-<ver>.xml`, `upload-artifact` with `if: always()` |

<div v-click class="mt-6 text-sm">

**Our mistakes, too:** the grader misread `docker push "$IMAGE"` and lines split with `\`. Fixed on 25 Nov, re-graded automatically; the 21–24 Nov minutes outage runs were counted on time.

</div>

---
layout: section
transition: slide-left
---

# Block 3 · facilitated
## Capstone kickoff: Ship It End to End

---

# The goal

<div class="text-2xl mt-6 font-bold">
commit → tested image → running deployment
</div>

<div class="text-lg text-left mt-8 max-w-2xl mx-auto">

<v-clicks>

- The app is **notes**, the JSON API from Lab 03, now on **PostgreSQL**.
- You **don't write application code**. Your job is everything around it.
- Every module of the course, in one repo: image · Compose · Ansible · CI/CD.

</v-clicks>

</div>

---
---

# What you build

```mermaid {scale: 0.52}
flowchart TB
  subgraph CI["ci.yml"]
    direction LR
    L[lint] --> T["test<br/>coverage ≥ 80%"] --> B["build +<br/>smoke test"] --> S["scan<br/>Trivy"]
    M[molecule]
    S -- "push to main" --> DS[deploy-staging]
    S -- "tag v*" --> P["publish<br/>GHCR"] --> DP["deploy-production<br/>environment"]
  end
  CI == "ansible-playbook deploy.yml" ==> HOST
  subgraph HOST["target host"]
    direction LR
    R["role: notes<br/>renders compose + .env"] --> C
    subgraph C["Compose stack · user-defined network"]
      direction LR
      A["app<br/>non-root · HEALTHCHECK"] --> DB[(postgres)]
      DB --- V[("named volume")]
    end
  end
```

<div v-click class="text-sm mt-2">

Same playbook for both environments: `-i inventories/staging` or `-i inventories/production`.

</div>

---
---

# How it's graded: 100 points

| Part | Points | Graded by |
|---|---|---|
| **Code** | 40 | the autograder, on every push · best on-time run |
| **Report** — `docs/report.md` | 30 | the teacher |
| **Video presentation** — on YouTube | 30 | the teacher |

<v-clicks>

- The capstone is the course **Final Exam**: **40 %** of your course grade.
- **Solo.** Your repo, your report, your voice.
- Timebox: **~12–15 hours.** Stuck for more than an hour on one thing? Ask.

</v-clicks>

---
---

# Code: 40 points in five areas

| Area | What the grader checks | Points |
|---|---|---|
| 1 · Container image | multi-stage, non-root, `HEALTHCHECK`, `/health` = 200 | 7 |
| 2 · Compose stack | app + postgres, network, named volume, healthy-wait, data survives a restart | 8 |
| 3 · Ansible | role + `deploy.yml`, staging ≠ production, `changed=0` on run 2, lint, Molecule | 12 |
| 4 · Pipeline | Lab 03 + molecule, publish, deploy-staging, deploy-production | 11 |
| 5 · Report structure | `docs/report.md` has all seven sections + a YouTube link | 2 |

<div v-click class="mt-6 text-sm opacity-80">
Same loop as Lab 03: push, read the <code>FAIL:</code> lines, fix, push again.
</div>

---
---

# 1 · The image (7)

```dockerfile {1-3|5-7|8|9-10}
FROM python:3.12-slim AS build
RUN python -m venv /opt/venv
RUN /opt/venv/bin/pip install -r requirements-app.txt

FROM python:3.12-slim
COPY --from=build /opt/venv /opt/venv
COPY notes/ notes/
USER 10001
HEALTHCHECK --interval=10s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health')"
```

<v-clicks>

- **Multi-stage:** pip and build tools stay in `build`; only the result is copied (Lecture 4).
- **Non-root** (Lecture 6), and a `HEALTHCHECK` that asks the app, not just "is the process alive".
- A sketch, not the full file: you still need `WORKDIR`, `ENV PATH`, `CMD`, and the `requirements` file copied in.

</v-clicks>

---
layout: center
class: text-center
---

# Think — 30 seconds

<div class="text-2xl mt-6 max-w-2xl mx-auto">
Your stack needs a Postgres password.<br/>Where does it <b>live</b>?
</div>

<div class="mt-6 text-lg opacity-70">
On your laptop? In the role? In the pipeline? — and why not in git?
</div>

<div v-click class="mt-10 text-lg max-w-2xl mx-auto text-left">

Locally: in `.env`, which git ignores; `.env.example` shows the names.
In the role and the pipeline: that's one of the twelve video questions —
work it out in your repo.

</div>

---
---

# 2 · The Compose stack (8)

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

```yaml
services:
  app:
    depends_on:
      db:
        condition: service_healthy
    networks: [backend]
  db:
    image: postgres:17-alpine
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready …"]
    networks: [backend]
networks: { backend: {} }
volumes: { pgdata: {} }
```

</div>
<div>

<v-clicks>

- The app starts only when Postgres **answers**, not when its container exists.
- Named volume → the notes survive a restart. The grader creates a note, restarts **both** containers, and reads it back.
- Passwords come from `.env` (**not** committed). `.env.example` **is** committed.
- The app finds the database through `DATABASE_URL`.

</v-clicks>

</div>
</div>

---
layout: center
class: text-center
---

# Predict

<div class="text-2xl mt-6 max-w-2xl mx-auto">
You run the playbook. It deploys. You run it <b>again</b>, unchanged.<br/>
What does the PLAY RECAP say?
</div>

<div class="mt-4 text-lg opacity-70">Type it in chat.</div>

<div v-click class="mt-8">

```text
localhost : ok=…  changed=0  unreachable=0  failed=0
```

</div>

<div v-click class="mt-4 text-lg">
<code>changed=0</code>: nothing to do, because everything already matches (Lecture 9).
The grader checks exactly this.
</div>

---
---

# 3 · The Ansible role (12)

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

```text
roles/notes/
  tasks/  handlers/  defaults/
  templates/
    compose.yaml.j2
    env.j2
deploy.yml
inventories/
  staging/      ← your staging port, image tag
  production/   ← your production port, image tag
molecule/default/
```

```bash
scripts/my-ports.sh     # your two ports
```

</div>
<div>

<v-clicks>

- The role **renders** `compose.yaml` and `.env` from templates, then starts the stack and waits for `/health`.
- The grader runs the staging playbook on the runner, **twice**: the second run must say **`changed=0`** (Lecture 9).
- Every repo has **its own ports**, derived from the repo name. The grader checks you use yours.
- `ansible-lint` clean, `molecule test` green.

</v-clicks>

</div>
</div>

---
---

# 4 · The pipeline (11)

| Job (one job each is fine) | Runs on | After |
|---|---|---|
| lint + test (`ruff`, pytest ≥ 80 %, one Python version) | push to `main`, tag `v*` | — |
| build + smoke + scan (Trivy) | push to `main`, tag `v*` | tests |
| deploy-staging + `molecule test` | push to `main` | scan |
| publish → GHCR | tag `v*` | scan |
| deploy-production · `environment: production` | tag `v*` | publish |

<v-clicks>

- Only `main` is graded; report edits (`docs/**`) skip the pipeline. Few big jobs: each is billed per started minute.
- Trivy fails on **HIGH** too. Guardrails as in Lab 03: `permissions`, `concurrency`, `timeout-minutes`.

</v-clicks>

---
---

# Discuss: push or pull?

<div class="text-lg mb-4">
Your pipeline <b>pushes</b> to production: the CI runner runs Ansible against the server.
The other way: the server <b>pulls</b> — it watches the registry or the repo and updates itself.
</div>

<div class="grid grid-cols-2 gap-6 text-sm">
<div v-click>

### Push from CI

- every deploy visible in one place: the run log
- tests, scan and deploy in one chain
- but CI needs **credentials to production**

</div>
<div v-click>

### Pull from the server

- production holds its own credentials; CI never touches it
- the server keeps fixing drift by itself
- but who sees a failed update? where are the logs?

</div>
</div>

<div v-click class="mt-6">
Which would you choose for a bank? For a student project? Say why in one sentence.
</div>

---
---

# The report — `docs/report.md` (30)

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

| Section | Points |
|---|---|
| Architecture (diagram + parts) | 6 |
| Run locally (exact commands) | 3 |
| Release and deploy (step by step) | 3 |
| Decisions (≥ 3, with the rejected alternative) | 8 |
| Problems and fixes (≥ 2) | 6 |
| Security (and what's missing) | 4 |
| Video (the link) | — |

</div>
<div>

<v-clicks>

- Write it for **a colleague who takes over your service tomorrow**.
- English, about **1,500–2,500 words**. Mermaid diagrams are fine.
- **Problems and fixes:** what broke, how you found the cause, how you fixed it. Write it **as you go**, not from memory on Monday.
- **Decisions** is worth the most: *why* this base image, *why* this variable layout — and what you didn't choose.

</v-clicks>

</div>
</div>

---
---

# The video (30): what to show

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

**8–12 minutes**, your screen and **your own voice**, in this order:

1. **Walk-through** (~4 min): image, stack, role, pipeline — what runs when, and why in that order.
2. **Release** (~4 min): small change → `v*` tag → test, scan, publish, deploy to production → `curl` the new version.
3. **Your three questions** (~3 min): read each aloud, answer, point to the file.

</div>
<div v-click>

| Criterion | Points |
|---|---|
| Walk-through | 8 |
| Release, tag to `curl` | 8 |
| Your three questions | 10 <span class="opacity-60">(4 + 3 + 3)</span> |
| Clarity and time | 4 |

- After **12:00** nothing is watched.
- Cut the waiting, not the path from tag to result.
- Your GitHub account and repo name visible at least once. No generated voice.

</div>
</div>

---
---

# The video: upload and share privately

<v-clicks>

1. Upload to YouTube with visibility **Private**.
2. YouTube Studio → your video → **Visibility** → **Share privately** → add **adil.akhmetov@sdu.edu.kz**.
3. Paste the link into the **Video** section of `docs/report.md`.

</v-clicks>

<div v-click class="mt-8 p-4 border-l-4 border-amber-400 text-sm">

A private video that isn't shared with that address **can't be watched**,
and gets **0**. Check it before Monday: the address must be in the
*Share privately* list.

</div>

---
---

# Your three questions

`scripts/my-questions.sh` picks **3 of 12** for your repo — everyone's set is different.

<v-clicks>

- *Your second playbook run reports `changed=0`. Pick one task in your role and explain what makes it idempotent.*
- *Walk through the `needs:` in your `ci.yml`: why can't publish run before the scan, and what happens to deploy-production if the scan fails?*
- *How does the database password get into the containers, locally and in the pipeline, and why isn't it in git?*

</v-clicks>

<div v-click class="mt-6 text-sm opacity-80">
Good answers are about <b>your</b> repo: "line 14 of <code>roles/notes/tasks/main.yml</code> …", not a definition from the slides.
</div>

---
---

# One deadline

<div class="text-3xl font-bold mt-8">
Monday, 7 December 2026, 23:59 (Almaty)
</div>

<div class="text-lg mt-4">code · report · video</div>

<v-clicks>

- Code: your **best on-time run** counts.
- Report and video link: read as they are in your repo **at the deadline**.
- Don't edit `classroom.yml`: that voids the attempt.

</v-clicks>

---
---

# Your work, explained by you

<v-clicks>

- **Solo.** Discuss ideas freely; the repo, the report and the voice in the video are yours.
- **Explain every line.** A part you can't explain doesn't count — for the video **or** the code.
- **Your own ports** in every repo, and all capstone repos are **compared with each other** before grading.
- **AI tools:** if you use them, you must understand and be able to explain anything you submit. Your three video questions test exactly that.
- **Problems and fixes** in your report is where your own process shows. Write it as it happens.

</v-clicks>

---
---

# Definition of done — rate yourself

<div class="text-sm mb-3"><b>0</b> not started · <b>1</b> in progress · <b>2</b> done. Write your numbers now; again on <b>Friday</b>.</div>

<div class="grid grid-cols-2 gap-6 text-xs">
<div>

| | Now | Fri |
|---|---|---|
| Image: multi-stage, non-root, `HEALTHCHECK`, `/health` = 200 | | |
| Compose: postgres, volume, network, healthy-wait, no secrets in git | | |
| Role renders compose + `.env`; `deploy.yml`; staging ≠ production | | |
| 2nd run `changed=0`; `ansible-lint`; `molecule test` | | |
| Your ports in both inventories | | |

</div>
<div>

| | Now | Fri |
|---|---|---|
| Pipeline: lint → … → deploy-staging / publish → deploy-production | | |
| Permissions, concurrency, timeouts | | |
| `docs/report.md`: all seven sections | | |
| Video: 8–12 min, private, shared, your three questions | | |
| You can explain every file | | |

</div>
</div>

---
layout: center
class: text-center
---

# Quick check

<div class="text-xl mt-4 max-w-2xl mx-auto text-left">

Your playbook deploys fine — but the second run reports `changed=1`.
What does the grader say, and where do you look?

</div>

<div v-click class="mt-8 text-lg opacity-70 text-left max-w-2xl mx-auto">

The Ansible check **fails**: run 2 must be `changed=0`. Look for the one
task that is yellow both times, usually a `command:` / `shell:` without
`creates:` or `changed_when:`, or a template that changes on every run.

</div>

---
layout: section
transition: slide-left
---

# Block 4 · autonomous
## Start now, on your own repo

---
---

# Live: the first 8 minutes, on my screen

<v-clicks>

1. **Maru** → "Capstone — Ship It End to End" → **Accept** → accept the GitHub invite
2. **Clone** the private repo under `weeebdev-edu`
3. `scripts/my-ports.sh` and `scripts/my-questions.sh` — my ports, my three questions
4. **Push** one small commit to `main`
5. **Actions** → the `classroom.yml` run → read the first `FAIL:` lines — that's the to-do list

</v-clicks>

<div v-click class="mt-8 text-sm opacity-70">
Just watch for now. You do exactly this in the next 14 minutes.
</div>

---
---

# Your turn (1/2)

```bash {1|2-3|4-6|7-8}
# 1. Maru → "Capstone — Ship It End to End" → Accept → accept the GitHub invite
git clone git@github.com:weeebdev-edu/<your-repo>.git
cd <your-repo>
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
pytest                                   # the app works before you touch anything
scripts/my-ports.sh                      # your staging and production ports
scripts/my-questions.sh                  # your three video questions
```

<v-clicks>

- Write the ports down now — the inventories need them.
- Start `docs/report.md` with the seven section headings. Fill it in as you go.

</v-clicks>

---
---

# Your turn (2/2)

```bash {1-2|3-4|5-7}
# 2. Containerfile: multi-stage, non-root, HEALTHCHECK
docker build -t notes:dev .
# 3. the stack
cp .env.example .env                     # set a password; .env stays out of git
docker compose up -d --build --wait
curl -fsS http://localhost:<port>/health && echo OK
git add . && git commit -m "Image and Compose stack" && git push
```

<v-clicks>

- `--wait` returns when the healthchecks pass — or fails if they never do.
- Push to **`main`** **now**, even with most checks red: the grader's `FAIL:` lines are your to-do list. Other branches aren't graded.
- Read them in **Actions → the `classroom.yml` run → Summary**; the score shows up in Maru.

</v-clicks>

---
layout: center
class: text-center
---

# While you work

<div class="text-2xl mt-6 max-w-2xl mx-auto">
Post your <b>first <code>FAIL:</code> line</b> in the chat.
</div>

<div v-click class="mt-8 text-lg max-w-2xl mx-auto">
I'll go through them by name — most of them have a one-line fix.
</div>

<div v-click class="mt-6 text-sm opacity-70">
Stuck before you get a FAIL line? Post where you are: accept, clone, or push.
</div>

---
---

# A plan to Monday

| Day | Do | Done when |
|---|---|---|
| **Wed 2** | clone, `pytest`, image; report headings | image checks green |
| **Thu 3** | Compose: postgres, volume, network, `.env` | a note survives a restart |
| **Fri 4** | role, templates, inventories (your ports) | 2nd run `changed=0` |
| **Sat 5** | Molecule; `ci.yml` up to deploy-staging | green on `main` |
| **Sun 6** | publish, deploy-production, `v1.0.0`; **record the video** | tag reaches production |
| **Mon 7** | report: Decisions, Security; Definition of done | all in by **23:59** |

<div v-click class="mt-3 text-sm">

**Every day:** a line in *Problems and fixes* for whatever broke.
Record on **Sunday**, not Monday night: upload and sharing take time.

</div>

---
---

# Where to get help

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

### Look back

| Part | Lectures · practices |
|---|---|
| image, hardening | 4, 6 · P03–P06 |
| Compose, volumes | 5 · P05, Lab 01 |
| role, inventories | 8, 10 · P08, P10 |
| idempotence, Molecule | 9 · P09 |
| pipeline, publish | 11, 12 · Lab 03 |

</div>
<div>

### Ask

<v-clicks>

- First, the grader's `FAIL:` line — it names what's missing.
- Reproduce locally: every CI step is a command you can run.
- Stuck **more than an hour** on one thing? Ask in the course discussion, with the error and what you tried.
- A grader message that looks wrong: ask too.

</v-clicks>

</div>
</div>

---
---

# Did we get there?

<div class="text-sm opacity-80 mb-4">Thumbs up in chat for each one you can do now.</div>

<v-clicks>

1. **Name** two common Lab 03 mistakes and their fixes <span class="opacity-60">— ruff before you push; least privilege + concurrency</span>
2. **Draw** the capstone <span class="opacity-60">— image → stack → role → pipeline, staging on `main`, production on a tag</span>
3. **State** the split <span class="opacity-60">— code 40 · report 30 · video 30</span>
4. **Run** your two scripts <span class="opacity-60">— ports and three questions written down?</span>
5. **Push** once and read the score <span class="opacity-60">— not yet? That's the first thing tonight.</span>

</v-clicks>

---
layout: default
---

# Before you leave today

- [ ] Accept the capstone on Maru and clone it
- [ ] Run `scripts/my-ports.sh` and `scripts/my-questions.sh`
- [ ] Push once, and read the grader's output
- [ ] Put the plan to Monday in your calendar

<div class="mt-8 text-sm opacity-60">
Everything is due Monday, 7 December, 23:59 (Almaty): code, docs/report.md, and the video link inside it.
</div>

---
layout: end
---

# Ship it

Commit → tested image → running deployment.
Questions now, or in the course discussion.
