---
theme: seriph
title: "INF345 — Lecture 15: Course Wrap-up"
info: |
  INF345 — Fundamentals of DevOps
  Lecture 15 of 15
background: /cover-bg.svg
transition: fade
mdc: true
download: true
---

# INF 345 — Fundamentals of DevOps

## Lecture 15: Course Wrap-up

<div class="pt-8 opacity-70">
Adil Akhmetov · Lesson 15 · the last one
</div>

---
layout: default
---

# Recap — the capstone you just shipped

<v-clicks>

- A push to `main` and a `v1.0.0` tag: which one reaches production? <span v-click class="opacity-60">(only the tag — `main` goes to staging)</span>
- Your second playbook run says `changed=3`. What does that tell you? <span v-click class="opacity-60">(three tasks aren't idempotent — they change something every run)</span>
- The autograder gave you 40/40 but you can't explain your `HEALTHCHECK`. Does that part count? <span v-click class="opacity-60">(no — a part you can't explain doesn't count, whatever the grader said)</span>

</v-clicks>

---
---

# Today's agenda

<v-clicks>

- [ ] **Recap** and today's outcomes · *3 min*
- [ ] **Your grade from here:** what's final, what's still being read, what to check · *8 min*
- [ ] **A blameless postmortem** · *facilitated* — of your own capstone · *15 min*
- [ ] **Game:** the whole course in 10 questions · *10 min*
- [ ] **Where to go next:** what DevOps looks like after this course · *15 min*
- [ ] **Did we get there?** your feedback, and goodbye · *7 min*

</v-clicks>

<div v-click class="mt-10 text-sm opacity-70">
Nothing new to submit after today. This hour is for looking back, and for choosing your next step.
</div>

---
---

# By the end of this lesson, you will be able to

<v-clicks>

1. **Read** your gradebook in Maru: what each line means and what is still to come
2. **Write** a blameless postmortem of one thing that broke in your capstone
3. **Explain** how containers, Ansible and CI/CD fit together, in one sentence each
4. **Pick** one concrete next step: a tool, a certification, or a project

</v-clicks>

---
layout: center
---

# Why this matters

<div class="text-xl max-w-3xl mx-auto mt-6">

A course ends on a date. The skills don't: they fade unless you use them.

</div>

<div v-click class="mt-8 text-lg opacity-80 max-w-3xl mx-auto">

The best DevOps teams don't just ship. After every outage they ask
*what happened, why, and what we change* — and they keep learning.
Today we do both: look back honestly, then plan what's next.

</div>

---
layout: section
transition: slide-left
---

# Block 1
## Your grade from here

---
---

# What's in Maru, and what's still coming

| Part | % | Status |
|---|---|---|
| Lab 01 — Containers (RHA DO188) | 15 | final |
| Lab 02 — Automation (RHA RH294) | 15 | final |
| Lab 03 — CI/CD | 15 | final |
| Weekly practices (best 10) | 10 | final |
| Attendance | 5 | final after today |
| **Capstone — code** (40 of its 100) | 16 | **in Maru:** your best on-time run |
| **Capstone — report** (30) | 12 | being read |
| **Capstone — video** (30) | 12 | being watched |

<div v-click class="mt-4 text-sm opacity-80">
Report and video scores land in the same gradebook, with a comment on each.
</div>

---
---

# Check three things tonight

<v-clicks>

1. **Attendance at least 70 %.** It's a university rule, not only 5 points. Below it? Email me now, not in January.
2. **Your capstone video is shared** with `adil.akhmetov@sdu.edu.kz`. A private video I can't open is a video I can't grade.
3. **The link in `docs/report.md` → Video** opens that video, and is not a link to YouTube Studio.

</v-clicks>

<div v-click class="mt-8 p-4 rounded bg-gray-500/10 text-sm">

**A score looks wrong?** Open the item in Maru → **Appeal**, while its window is open.
Say *what* you think is wrong and *where* (the file, the line, the minute of the video).
"Please check again" isn't an appeal.

</div>

---
layout: section
transition: slide-left
---

# Block 2 · facilitated
## A blameless postmortem

---
---

# Something broke. Now what?

<div class="grid grid-cols-2 gap-8 text-sm">
<div>

### Blame

<v-clicks>

- "Who pushed this?"
- People hide mistakes next time
- The same failure happens again

</v-clicks>

</div>
<div>

### Blameless

<v-clicks>

- "What made this easy to get wrong?"
- People report mistakes early
- The **system** gets a fix: a check, a test, a default

</v-clicks>

</div>
</div>

<div v-click class="mt-8 text-center">
The question is never <i>who</i>. It's <i>what let it happen</i>, and <i>what stops it next time</i>.
</div>

---
---

# A postmortem has five parts

| Part | Answers |
|---|---|
| **Impact** | What was broken, for whom, for how long? |
| **Timeline** | What happened, in order — with times |
| **Root cause** | Why it happened — keep asking *why* until you hit something you can change |
| **What went well** | What helped you find or fix it fast |
| **Action items** | Changes to the *system* — each one small, owned, checkable |

<div v-click class="mt-6 text-sm opacity-80">
Your capstone report already has one: <b>Problems and fixes</b>. Today we make one of those lines a real postmortem.
</div>

---
---

# Example: "Trivy fails, the release is stuck"

<div class="text-sm">

<v-clicks>

- **Impact:** `v1.0.0` never reached production; the release was 6 hours late.
- **Timeline:** 18:10 tag pushed · 18:14 `scan` red · 18:15 retried, red again · 00:20 fixed
- **Root cause:** *why* red? A HIGH CVE in the base image. *Why* there? `python:3.12-slim` ships a fixable one. *Why* not upgraded? The final stage never ran `apt-get upgrade`.
- **What went well:** `needs:` stopped publish — the vulnerable image never reached GHCR.
- **Action items:** upgrade packages in the final stage · run Trivy locally before tagging · read the scan log before retrying.

</v-clicks>

</div>

<div v-click class="mt-6 text-sm opacity-70">
Notice: "I was careless" appears nowhere. "Retried without reading the log" is a process, and processes can change.
</div>

---
---

# Find the root cause

<div class="text-sm opacity-80 mb-4">Pick the deepest cause you can still change. One letter in chat.</div>

<div class="grid grid-cols-2 gap-8 text-sm">
<div>

**The symptom:** after `docker compose down` and `up`, all the notes are gone.

</div>
<div>

<v-clicks>

- **A** Postgres is unreliable
- **B** I forgot to back up
- **C** the data lived inside the container, not in a named volume
- **D** I ran the wrong command

</v-clicks>

</div>
</div>

<div v-click class="mt-8 text-sm">

**C.** A and D are blame on a tool or a person. B is a fix for *after* the loss.
C is the system: add the volume — and a check that a note survives a restart.

</div>

<!--
Silent → "C is the one you can put in a file. That's how to spot a root cause."
-->

---
---

# Your turn — 8 minutes

<div class="text-sm">

Pick **one** thing that broke in your capstone. Write in chat (or a file, then paste):

```text
Impact:       what was broken, for how long
Root cause:   why → why → why
Went well:    one thing that helped
Action item:  one change to the system, not to you
```

</div>

<div v-click class="mt-6 text-sm opacity-80">
Nothing broke? Then pick the thing that took longest. That was a failure too — of time.
</div>

<!--
8 min. After ~6 min read two or three out loud (ask first). Praise action items that are checks, tests or defaults.
"Be more careful" as an action item → ask: what would make it impossible to get wrong?
Silent → read the Trivy example again and ask for a 👍 if it happened to them.
-->

---
layout: section
transition: slide-left
---

# Block 3
## The whole course in 10 questions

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
10 questions · 20 seconds each · Git, containers, Ansible, CI/CD
</div>

<!--
~10 min. Maru host window: INF 345 → the game → Run live, ~60 s lobby. Counts as today's attendance.
After each reveal: the biggest WRONG bar → "what makes it tempting?" Silent → explain the trap, move on.
After question 10: END. Maru won't load → backup slide at the very end.
-->

---
---

# The course in one picture — done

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

<div class="opacity-60 mt-2">Lab 01 ✓</div>

</div>
<div class="p-3 rounded bg-gray-500/10">

### Weeks 7–10
**Automation**

7 · Ansible basics<br/>
8 · playbooks, roles<br/>
9 · idempotence, Molecule<br/>
10 · Ansible in production

<div class="opacity-60 mt-2">Lab 02 ✓</div>

</div>
<div class="p-3 rounded bg-gray-500/10">

### Weeks 11–13
**CI/CD**

11 · GitHub Actions<br/>
12 · build, test, publish<br/>
13 · security scanning

<div class="opacity-60 mt-2">Lab 03 ✓</div>

</div>
<div class="p-3 rounded border-2 border-amber-400">

### Weeks 14–15
**Capstone**

14 · kickoff ✓<br/>
**15 · wrap-up ← you are here**

<div class="opacity-60 mt-2">Final Exam ✓ shipped</div>

</div>
</div>

---
---

# One sentence each

<div class="text-sm opacity-80 mb-4">Say it in chat before you click.</div>

<v-clicks>

- **Containers** <span v-click class="opacity-70">— package the app and everything it needs, so it runs the same on my laptop, in CI and in production.</span>
- **Ansible** <span v-click class="opacity-70">— describe the state a server should be in, and get there safely, again and again (`changed=0`).</span>
- **CI/CD** <span v-click class="opacity-70">— every change is built, tested and scanned automatically; only a checked change reaches production.</span>
- **DevOps** <span v-click class="opacity-70">— the people who build it also run it, and automate the path in between.</span>

</v-clicks>

---
layout: section
transition: slide-left
---

# Block 4
## Where to go next

---
---

# What you built is the middle of the map

```mermaid {scale: 0.7}
flowchart LR
  subgraph Done["You can do this now"]
    C["Containers"] --> A["Ansible"] --> P["CI/CD"]
  end
  P --> K["Kubernetes<br/>run many containers"]
  P --> T["Terraform / OpenTofu<br/>create the servers"]
  P --> O["Observability<br/>metrics, logs, alerts"]
  K --> G["GitOps<br/>Argo CD · Flux"]
  T --> CL["Cloud<br/>AWS · GCP · Azure"]
```

<v-clicks>

- Your capstone deployed to **one** runner. Kubernetes runs it on many machines and restarts it when it dies.
- Ansible configured servers that existed. **Terraform** creates them first.
- Your smoke test checked once. **Observability** checks all the time, and wakes someone up.

</v-clicks>

---
---

# Four next steps — pick one

<div class="grid grid-cols-2 gap-6 text-sm">
<div class="p-4 rounded bg-gray-500/10">

### 🧱 Run it for real

A small VM or an old laptop. Deploy your capstone there with your own playbook — over SSH this time, not on a CI runner.

</div>
<div class="p-4 rounded bg-gray-500/10">

### ☸️ Kubernetes

`kind` or `k3s` on your laptop. Take your image, write a Deployment and a Service. Then: Helm.

</div>
<div class="p-4 rounded bg-gray-500/10">

### 🎓 A certification

Red Hat **EX188** (containers) and **EX294** (Ansible, RHCE) follow the DO188 and RH294 courses you used in Labs 01–02. Kubernetes: **CKAD**.

</div>
<div class="p-4 rounded bg-gray-500/10">

### 📁 A portfolio

Your capstone is one: an image, a stack, a role, a pipeline, a report. Clean the README, and keep a copy in your own GitHub once grades are final.

</div>
</div>

<div v-click class="mt-6 text-center">
One line in chat: <b>which one, and the first thing you'll do this week.</b>
</div>

---
---

# In an interview, say it like this

<div class="text-sm opacity-80 mb-4">Not "I know Docker". What you built, why, and how you know it works.</div>

<v-clicks>

- "I built a **multi-stage image** that runs as non-root, with a health check — the build tools stay behind in the build stage."
- "My **Ansible role** deploys the same stack to staging and production from templates; the second run reports `changed=0`."
- "My **pipeline** lints, tests, scans with Trivy and only publishes on a tag — a HIGH CVE blocks the release."
- "When it broke, I wrote down **why**, and added a check so it can't break that way again."

</v-clicks>

<div v-click class="mt-6 text-sm opacity-70">
Every sentence is a claim you can show in your repo. That's the point of the video you recorded.
</div>

---
layout: section
transition: slide-left
---

# Wrap-up

---
---

# Did we get there?

<div class="text-sm opacity-80 mb-4">Thumbs up in chat for each one you can do now.</div>

<v-clicks>

1. **Read** your gradebook <span class="opacity-60">— what's final, what's being read, attendance ≥ 70 %</span>
2. **Write** a blameless postmortem <span class="opacity-60">— impact, root cause, went well, an action item for the system</span>
3. **Explain** the three modules <span class="opacity-60">— one sentence each</span>
4. **Pick** a next step <span class="opacity-60">— and the first thing you'll do this week</span>

</v-clicks>

---
---

# Your feedback on the course

<div class="grid grid-cols-3 gap-6 text-sm mt-4">
<div class="p-4 rounded bg-gray-500/10">

### ▶️ Start

What should next year's course do that this one didn't?

</div>
<div class="p-4 rounded bg-gray-500/10">

### ⏹ Stop

What wasted your time?

</div>
<div class="p-4 rounded bg-gray-500/10">

### 🔁 Continue

What should stay exactly as it is?

</div>
</div>

<div v-click class="mt-8 text-sm opacity-80">
One line each, in chat — or by email if you'd rather not say it in front of everyone.
This is a postmortem too: of the course. It's blameless both ways.
</div>

---
layout: default
---

# Before you leave today

- [ ] Attendance in Maru: at least 70 %?
- [ ] Capstone video shared with `adil.akhmetov@sdu.edu.kz`, link in `docs/report.md`
- [ ] Your postmortem: one thing that broke, and its root cause
- [ ] One next step, in your calendar for this week

<div class="mt-8 text-sm opacity-60">
Questions about grades: email from your <code>@stu.sdu.edu.kz</code> account, or an Appeal in Maru while its window is open.
</div>

---
layout: end
---

# Thank you

Keep shipping: commit → tested image → running deployment.
It was a pleasure to teach you.

---
layout: center
class: text-center
---

# Backup · if the game won't load

<div class="text-left text-base max-w-3xl mx-auto mt-4">

1. A branch in Git is… **A** a copy of the repo · **B** a pointer to a commit · **C** a folder · **D** a pull request
2. In a multi-stage build, the final image contains… **A** every stage · **B** only what you `COPY --from` · **C** the compiler · **D** the build cache
3. A second Ansible run reports `changed=0`. That shows… **A** nothing ran · **B** it failed · **C** it's idempotent · **D** the host is down
4. Publish runs only after the scan because of… **A** `needs:` · **B** `on:` · **C** `permissions:` · **D** job order in the file
5. Where do production database passwords belong? **A** `.env` in git · **B** the Containerfile · **C** CI secrets · **D** the README

</div>

<div class="mt-6 text-lg opacity-70">One letter per question in chat: e.g. <code>A B C D A</code></div>

<!--
Answers: B B C A C. Use only if Maru live fails. No game = no automatic attendance today;
take it from the chat answers instead.
-->
