---
theme: seriph
title: "INF345 — Practice 14: Capstone Start"
info: |
  INF345 — Fundamentals of DevOps
  Practice 14 of 15 (1 hour)
background: /cover-bg.svg
transition: fade
mdc: true
download: true
---

# INF 345 — Fundamentals of DevOps

## Practice 14: Capstone Start

<div class="pt-8 opacity-70">
Adil Akhmetov · Week 14 · 60 minutes
</div>

<!--
15:28. Zoom: chat open to everyone, reactions on, annotation allowed.
Maru host window ready: INF 345 → "INF 345 Practice Game" → Run live (don't start yet).
Demo repo ready (see the "On my screen first" slide notes).
-->

---
---

# Today

<div class="grid grid-cols-2 gap-8">
<div>

### You will be able to

1. **Recall** the key ideas of containers, Ansible and CI/CD
2. **Fix** four typical Lab 03 pipeline bugs, each in one line
3. **Describe** the capstone: image → stack → role → pipeline
4. **Start** your capstone repo and read the grader's first `FAIL:`

</div>
<div>

### Plan · 60 min

| | |
|---|---|
| 15:32 | **Game**: course overview |
| 15:41 | **Overview** + when DevOps goes wrong |
| 15:49 | **Challenges** from Lab 03 |
| 15:57 | **Capstone kickoff** |
| 16:05 | **Start now**, on your repo |

</div>
</div>

<div class="mt-6 text-sm opacity-70">
One deadline for the capstone: <b>Monday, 7 December, 23:59 (Almaty)</b>.
</div>

<!--
15:31 · 1 min. Guided → facilitated → autonomous (RTO item 2.1).
-->

---
layout: center
class: text-center
---

# Game time 🎮

<div class="text-2xl mt-6">
<b>maru.o0o7.com/live</b> → enter the PIN
</div>

<div class="mt-6 text-lg opacity-80">
Sign in with your university Google account, in a <b>laptop browser tab</b> — not on your phone.
</div>

<div class="mt-8 text-sm opacity-60">
10 questions · 20 seconds each · containers, Compose, Ansible, CI/CD
</div>

<!--
15:32 · ~9 min. Switch the shared screen to Maru's host window, Run live, ~60 s lobby,
read the names as they join. Say: the game counts as today's practice attendance
(answer at least half of the questions, at least one right). Start.
After each reveal: look at the biggest WRONG bar: "Some of you chose B — what makes B tempting?"
Silent → explain the trap yourself ("B is tempting because…"), keep moving.
After question 10: press END.
Maru won't load for most → backup slide at the very end.
-->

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

<div v-click class="mt-8 text-center text-lg">
<b>Which module felt hardest?</b> Type one word: containers / ansible / cicd.
</div>

<!--
15:41 · 2 min. Tie it to the game: "the questions you missed most were from …".
Silent → "My guess is Ansible: idempotence trips most people. 👍 if that's you too."
-->

---
---

# When DevOps goes wrong · 1/3

<div class="text-lg">

**Knight Capital, 2012.** New trading code is copied by hand to 8 servers.
One server is missed and runs old, forgotten code. **45 minutes later: $440 million lost.**

</div>

<div class="mt-6 text-xl"><b>What would have saved them?</b></div>

<div class="grid grid-cols-2 gap-3 mt-3 text-lg">
<div><b>A</b> faster servers</div>
<div><b>B</b> automated deploys</div>
<div><b>C</b> more RAM</div>
<div><b>D</b> a bigger team</div>
</div>

<div v-click class="mt-6 text-lg">

**B.** Same playbook, every server, every time — weeks 7–10. A missed server is exactly what Ansible prevents.

</div>

<!--
One letter in chat, 15 s. Silent → "A or B? 👍 = A, ❤️ = B."
Story tip: pause on "45 minutes" — that's shorter than this class.
-->

---
---

# When DevOps goes wrong · 2/3

<div class="text-lg">

**GitLab.com, 2017.** Tired engineer, late night: `rm -rf` on the **production** database
instead of the replica. They had 5 kinds of backups. **None of them worked.**
6 hours of user data gone; they livestreamed the recovery.

</div>

<div class="mt-6 text-xl"><b>The lesson?</b></div>

<div class="grid grid-cols-2 gap-3 mt-3 text-lg">
<div><b>A</b> never use Linux</div>
<div><b>B</b> seniors-only prod</div>
<div><b>C</b> tested restores</div>
<div><b>D</b> use Windows servers</div>
</div>

<div v-click class="mt-6 text-lg">

**C.** A backup you never restored isn't a backup. Test the restore, automatically. And make the dangerous command hard to run on the wrong host.

</div>

<!--
Expect laughs at A/D. Ask: "who has a backup of their laptop? when did you last restore from it?"
-->

---
---

# When DevOps goes wrong · 3/3

<div class="text-lg">

**CrowdStrike, July 2024.** One faulty update to a security agent goes out to **everyone at once**.
About **8.5 million** Windows machines crash: airports, banks, hospitals.

</div>

<div class="mt-6 text-xl"><b>What one pipeline step was missing?</b></div>

<div class="grid grid-cols-2 gap-3 mt-3 text-lg">
<div><b>A</b> a linter</div>
<div><b>B</b> nicer errors</div>
<div><b>C</b> a dark theme</div>
<div><b>D</b> staged rollout</div>
</div>

<div v-click class="mt-6 text-lg">

**D.** Staging, then a few machines, then everyone — and watch. That's why your pipeline has **staging before production**.

</div>

<!--
Last one: ask "which one scares you most? 1, 2 or 3" — one digit in chat. Then move on.
-->

---
---

# Challenge 1 · ruff says no

<div class="text-lg mb-2">The lint job fails. <b>Which line?</b></div>

```python {all|1}
1  import os
2  from flask import Flask, jsonify
3
4  app = Flask(__name__)
5
6  @app.get("/health")
7  def health():
8      return jsonify(status="ok")
```

<div v-click class="mt-4 text-lg">

Line 1: `os` is imported but never used (`F401`). Run `ruff check .` **before** you push.
The #1 Lab 03 mistake: 10 of 68 pipelines.

</div>

<!--
15:49 · 2 min. Easy warm-up: expect answers.
Format for all four: 20 s countdown out loud, students type the LINE NUMBER (or one word).
Silent → "line 1 or line 3? 👍 = 1, ❤️ = 3." Still silent → waterfall ("don't press Enter… 3, 2, 1").
Still silent → think aloud, including a wrong first guess. Short on time → cut challenge 4.
-->

---
---

# Challenge 2 · the missing report

<div class="text-lg mb-2">Tests fail. You open the run: <b>no test report</b> to download. <b>What's missing?</b></div>

```yaml {all|2-3}
1  - run: pytest --cov --junitxml=report.xml
2  - uses: actions/upload-artifact@v4
3    with:
4      name: test-report
5      path: report.xml
```

<div v-click class="mt-4 text-lg">

`if: always()` on the upload step (line 2). Without it, a failed step skips every step after it —
including the one that would show you **why** it failed.

</div>

<!--
15:51 · 2 min. Ask: "When do you need the report most?" (when tests fail).
-->

---
---

# Challenge 3 · the tag that did nothing

<div class="text-lg mb-2"><code>git push origin v1.0.0</code> — and nothing runs. <b>What do you add?</b></div>

```yaml {all|2-3}
1  on:
2    push:
3      branches: [main]
```

<div v-click class="mt-4 text-lg">

`tags: ["v*"]` under `push:`. In the capstone, a `v*` tag is what publishes and deploys to production.

</div>

<!--
15:53 · 2 min. Follow-up if they're engaged: "and if the trigger is there but nothing ran?"
(you pushed the commit, not the tag).
-->

---
---

# Challenge 4 · no guardrails

<div class="text-lg mb-2">This workflow works. Lab 03 still took points off. <b>Name one missing guardrail.</b></div>

```yaml
1  name: CI
2  on: [push]
3  jobs:
4    test:
5      runs-on: ubuntu-latest
6      steps:
7        - uses: actions/checkout@v4
8        - run: pytest
```

<div v-click class="mt-4 text-base">

- `permissions: { contents: read }` — least privilege by default
- `concurrency:` with `cancel-in-progress: true` — a new push cancels the old run
- `timeout-minutes:` on every job — a hung job doesn't burn the course's minutes

</div>

<!--
15:55 · 2 min. Collect answers until all three appear in chat; name who found each.
-->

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

**Annotate:** put a stamp on the box you think will be **hardest** for you.

</div>

<!--
15:57 · 3 min. Walk the diagram once (1 min): image, stack, role, pipeline. Then the stamp.
Comment on where stamps cluster. No stamps → "For me it'd be the role, because… 👍 if you agree."
-->

---
---

# How it's graded: 100 points

<div class="grid grid-cols-2 gap-6 text-sm">
<div>

| Part | Points | Graded by |
|---|---|---|
| **Code** | 40 | autograder, every push |
| **Report** `docs/report.md` | 30 | teacher |
| **Video** on YouTube | 30 | teacher |

- Final Exam: **40 %** of the course grade
- **Solo** · ~12–15 hours

</div>
<div>

| Code area | Points |
|---|---|
| Container image | 7 |
| Compose stack | 8 |
| Ansible role + Molecule | 12 |
| Pipeline | 11 |
| Report structure | 2 |

</div>
</div>

<div v-click class="mt-4 text-sm">

**Video:** 8–12 min · walk-through · a release from tag to `curl` · your three questions from `scripts/my-questions.sh`.
Upload **Private** and **share privately** with adil.akhmetov@sdu.edu.kz — otherwise 0.

</div>

<!--
16:00 · 2 min. Don't read the tables. Point at 40/30/30 and the video-sharing trap.
-->

---
---

# Discuss: push or pull?

<div class="text-lg mb-4">
Your pipeline <b>pushes</b> to production: the CI runner runs Ansible against the server.
The other way: the server <b>pulls</b> — it watches the registry and updates itself.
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

- production holds its own credentials
- the server keeps fixing drift by itself
- but who sees a failed update?

</div>
</div>

<div v-click class="mt-6 text-lg">
<b>A bank: push or pull?</b> Type one word. Don't press Enter yet… 3, 2, 1, send.
</div>

<!--
16:02 · 2 min. Waterfall. Read two different answers aloud, let both stand (RTO 3.1).
Silent → "I'd say pull for a bank: CI never holds production credentials. Who disagrees? ❤️"
-->

---
---

# Your work, explained by you

<v-clicks>

- **Solo.** Discuss ideas freely; the repo, the report and the voice in the video are yours.
- **Explain every line.** A part you can't explain doesn't count.
- **Your own ports** in every repo, and all capstone repos are **compared with each other**.
- **AI tools:** fine to use, but you must explain anything you submit. Your three video questions test exactly that.

</v-clicks>

<!--
16:04 · 1 min. Academic integrity (RTO 5.2).
-->

---
---

# On my screen first

<v-clicks>

1. **Maru** → "Capstone — Ship It End to End" → **Accept** → accept the GitHub invite
2. **Clone** the private repo under `weeebdev-edu`
3. `scripts/my-ports.sh` and `scripts/my-questions.sh`
4. **Push** one small commit to `main`
5. **Actions** → the `classroom.yml` run → the first `FAIL:` lines = your to-do list

</v-clicks>

<div v-click class="mt-8 text-lg">
Before I open the result: <b>what will the first <code>FAIL:</code> line be?</b> Guess in chat.
</div>

<!--
16:05 · 5 min. DEMO ACCOUNT: 252107005@sdu.edu.kz (GitHub projects-kz-astana), private window. No capstone repo yet → Accept creates one live.
Accept → accept the invite (as the testing GitHub) → clone → scripts → push. Before opening Actions, ask for the guess.
If Accept misbehaves: show the template weeebdev-edu/inf345-capstone ("Use this template") instead.
Silent → "My guess: the image check, the Containerfile is still the starter. Let's see."
-->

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
- Start `docs/report.md` with the seven section headings.

</v-clicks>

<!--
16:10. Leave this slide (or the next) up while they work.
-->

---
---

# Your turn (2/2)

```bash {1-2|3-4|5-7}
# 2. Containerfile: multi-stage, non-root, HEALTHCHECK
docker build -f Containerfile -t notes:dev .
# 3. the stack
cp .env.example .env                     # set a password; .env stays out of git
docker compose up -d --build --wait
curl -fsS http://localhost:<port>/health && echo OK
git add . && git commit -m "Image and Compose stack" && git push
```

<v-clicks>

- Push to **`main`** **now**, even with most checks red: the `FAIL:` lines are your to-do list.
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

<div class="mt-8 text-lg max-w-2xl mx-auto">
I'll go through them by name — most have a one-line fix.
</div>

<!--
16:10–16:26 · 16 min. Answer FAIL lines by name; share your screen for the common ones.
After 5 min with no FAIL lines → next slide (A/B/C).
One student stuck → "Can you share your screen? It helps everyone." Never insist.
Everyone silent but working → fine; comment on results in Maru as pushes arrive.
GitHub/Maru down → jump to "A plan to Monday", let them plan in chat; mention it in the reflection.
-->

---
layout: center
class: text-center
---

# Where are you?

<div class="text-3xl mt-8 leading-loose">
<b>A</b> haven't accepted yet<br/>
<b>B</b> cloned<br/>
<b>C</b> pushed, I have a <code>FAIL:</code> line
</div>

<div class="mt-8 text-lg opacity-70">One letter in chat.</div>

<!--
Backup for the work block. Many A's → do the accept step together on your screen, 👍 after each step.
-->

---
---

# A plan to Monday

| Day | Do | Done when |
|---|---|---|
| **Wed 2** | clone, `pytest`, image; report headings | image checks green |
| **Thu 3** | Compose: postgres, volume, network, `.env` | a note survives a restart |
| **Fri 4** | role, templates, inventories (your ports) | Ansible checks green |
| **Sat 5** | Molecule; `ci.yml` up to deploy-staging | green on `main` |
| **Sun 6** | publish, deploy-production, `v1.0.0`; **record the video** | tag reaches production |
| **Mon 7** | report: Decisions, Security | all in by **23:59** |

<div class="mt-3 text-sm">

**Every day:** a line in *Problems and fixes*. Stuck **more than an hour**? Ask in the course discussion with the error and what you tried.

</div>

<!--
16:26 · 3 min. Last prompt: "One thing still unclear — one line in chat."
Nobody answers → "I'll post fixes for the three most common FAIL lines tonight."
-->

---
layout: end
---

# Ship it

Commit → tested image → running deployment.
Questions now, or in the course discussion.

<!--
16:29. After class: reflection email to Shakhnazar-Sultan by Thu 3 Dec 16:30 (a paragraph of reflection, not a summary).
Post-observation meeting by Sat 5 Dec — you talk ~70%.
-->

---
layout: center
class: text-center
---

# Backup · if the game won't load

<div class="text-left text-base max-w-3xl mx-auto mt-4">

1. A container shares with its host… **A** the kernel · **B** the BIOS · **C** the disk · **D** nothing
2. Why install requirements before copying the code? **A** pip needs it · **B** the deps layer stays cached · **C** smaller image · **D** Docker's rule
3. The app reaches Postgres in Compose at… **A** `localhost:5432` · **B** `127.0.0.1:5432` · **C** the host IP · **D** `db:5432`
4. `docker compose down`, then `up`: a named volume's data… **A** survives · **B** is deleted · **C** moves into the image · **D** turns read-only

</div>

<div class="mt-6 text-lg opacity-70">One letter per question in chat: e.g. <code>A B C D</code></div>

<!--
Answers: A B D A. Use only if Maru live fails. No game = no automatic attendance today;
take it from FAIL lines / pushes instead.
-->
