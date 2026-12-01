# Capstone — Ship It End to End

**Objective:** take one small service from a commit to a running
deployment, using everything from the course: a **hardened container
image**, a **Compose stack** with a database, an **Ansible role** that
deploys it (idempotent, tested with Molecule, separate staging and
production), and a **CI/CD pipeline** that tests, scans, publishes and
deploys it. Then **write a report** on how it works and why, and
**record a video presentation**.

**Weight:** **40 %** of the course grade. This is the course **Final
Exam**, delivered as a project (see `SYLLABUS.md`).

| Part | Points | How it's graded |
|---|---|---|
| Code | 40 | Autograded on every push (`classroom.yml`), best on-time run |
| Report | 30 | `docs/report.md` in your repo, graded by the teacher |
| Video presentation | 30 | A recorded video on YouTube, graded by the teacher |

**Solo.** Discuss ideas with classmates as much as you like, but the repo
is yours and you must be able to explain every line of it. Every repo gets
its **own ports** (see *Your ports* below), and all capstone repos are
compared with each other before grading.

**Deadlines:**

- **Code, report and video:** **Monday, 7 December 2026, 23:59 (Almaty)**.
  Your best on-time run counts; the report (with the video link) is read
  as it is in your repo at the deadline.

**Timebox:** ~12–15 hours over a week and a half. Start in the week-14
session; if you're stuck for more than an hour on one thing, ask.

**Builds on:** Lab 01 / Practices 03–06 (images, Compose, hardening),
Lab 02 / Practices 07–10 (Ansible, roles, Molecule, inventories), Lab 03 /
Practices 11–12 (pipelines, scanning, publishing).

> **How to start:** on **Maru**, click **Accept** on "Capstone — Ship It
> End to End", accept the GitHub invite, clone your private repo under
> `weeebdev-edu`, and work there. Every push is graded by
> `.github/workflows/classroom.yml` in a few minutes; the score shows up
> in Maru. Don't edit `classroom.yml`: editing it voids that attempt.

## What you'll build

```
 push to main ──► lint + test ──► build + smoke + scan ──► molecule + deploy: staging
 tag v1.2.3   ──► lint + test ──► build + smoke + scan ──► publish to GHCR
                                                       ──► deploy: production (environment)
 deploy = ansible-playbook -i inventories/<env> deploy.yml
          → the notes role renders compose.yaml + .env, starts the stack,
            waits for /health, and a second run changes nothing
```

The app is **notes**, the JSON API from Lab 03, now backed by
**PostgreSQL** (it reads `DATABASE_URL`; without it, tests use SQLite).
You don't write application code. Your job is everything around it.

## Requirements

### 1. Container image (7 pts)

- `Containerfile` is **multi-stage**: dependencies are built in one stage,
  the final stage has no build tools.
- The final image runs as a **non-root** user and has a **`HEALTHCHECK`**.
- It builds, starts, and `GET /health` answers **200**.

### 2. Compose stack (8 pts)

- `compose.yaml` runs **app + postgres** on a user-defined **network**.
- Postgres data lives in a **named volume**.
- Postgres has a healthcheck, and the app waits for it
  (`depends_on: … condition: service_healthy`).
- No passwords in the file: they come from `.env` (not committed;
  `.env.example` is).
- The grader brings the stack up, creates a note, restarts **both**
  containers, and checks the note is still there.

### 3. Ansible role and playbook (12 pts)

- `roles/notes/` with `tasks/`, `handlers/`, `defaults/` and `templates/`
  (the role renders `compose.yaml` and `.env` from templates).
- `deploy.yml` applies the role.
- `inventories/staging/` and `inventories/production/` exist and **differ**
  (at least the published port and the image tag). The ports are **your
  ports** (below).
- `ansible-lint` passes.
- The grader runs `ansible-playbook -i inventories/staging deploy.yml`
  against the runner itself: the service must answer `/health` afterwards,
  and a **second run must report `changed=0`**.
- `molecule/default/` exists and `molecule test` passes.

### 4. Pipeline (11 pts)

`.github/workflows/ci.yml` with:

- **Triggers:** pushes to `main` with `paths-ignore: ['docs/**', '**.md']`
  (editing the report doesn't run it), and `v*` tags. No `pull_request`
  needed: it's a solo project.
- **lint + test** (one job is fine): `ruff check`, and pytest with
  coverage ≥ 80 % on one Python version.
- **build** + smoke test + **scan** (one job is fine), after the tests:
  Trivy fails on **CRITICAL** and **HIGH**.
- **molecule**: runs `molecule test` for the role, on pushes to `main`
  only (it can be a step of deploy-staging).
- **publish** to GHCR on `v*` tags only, after the scan.
- **deploy-staging** on pushes to `main`, after the scan: runs the
  playbook with the staging inventory, then smoke-tests the result.
- **deploy-production** on `v*` tags, after publish, in a GitHub
  **`environment: production`**: runs the playbook with the production
  inventory and the tag's image.
- Guardrails: read-only `permissions` by default (write only where
  needed), `concurrency`, `timeout-minutes` on every job.

GitHub bills every job separately, rounded up to a whole minute, from one
budget for the whole course: prefer a few bigger jobs to many small ones.
The grader runs on pushes to `main` only; other branches aren't graded.

### Traps worth knowing

- `docker build` and Compose's `build: .` look for a `Dockerfile`, not a
  `Containerfile`: use `docker build -f Containerfile .` and
  `dockerfile: Containerfile` under `build:`.
- The `python:3.12-slim` base image currently has a fixed HIGH
  vulnerability, so Trivy fails until your final stage runs
  `apt-get update && apt-get upgrade -y` (and cleans the apt lists).
- "Production" here is the CI runner of the deploy job: the playbook
  deploys there, the smoke test checks it, and the runner is thrown away
  afterwards. In a real job it would be a server reached over SSH; the
  playbook would be the same.

### 5. Report structure (2 pts)

The autograder only checks that `docs/report.md` has the seven sections
below, none is empty, and **Video** contains a YouTube link. The content is graded by the teacher (next
section).

### Your ports

Your staging and production ports are derived from your repository's
name, so no two students have the same ones. Run `scripts/my-ports.sh` to
see yours. The grader checks your inventories use them; if they don't, its
message tells you which ports it expected.

## Report (30 pts)

`docs/report.md`, in English, about 1,500–2,500 words. Write it for a
colleague who has to take over your service tomorrow.

| Section | What it covers | Points |
|---|---|---|
| **Architecture** | A diagram (Mermaid is fine) of the image, the stack and the pipeline, and a short explanation of each part | 6 |
| **Run locally** | The exact commands to bring the stack up and check it works | 3 |
| **Release and deploy** | How a commit reaches staging and a tag reaches production, step by step | 3 |
| **Decisions** | At least three choices you made and why (base image, scan exceptions, variable layout, …), with the alternative you rejected | 8 |
| **Problems and fixes** | At least two things that broke while you built it: how you found the cause and how you fixed it | 6 |
| **Security** | What the pipeline and the image do to stay safe (permissions, non-root, secrets, scanning), and what's still missing | 4 |
| **Video** | The YouTube link to your video presentation (next section) | — |

## Video presentation (30 pts)

Record your screen with your voice explaining, and upload it to YouTube.

**Length: 8–12 minutes.** Anything after 12:00 isn't watched.

**Upload:**

1. Upload the video to YouTube with visibility **Private**.
2. In YouTube Studio, open the video → **Visibility** → **Share privately**
   and add **adil.akhmetov@sdu.edu.kz**. A private video that isn't shared
   with this address can't be watched, and gets 0.
3. Put the link in the **Video** section of `docs/report.md`.

**What the video must show, in this order:**

1. **Walk-through (about 4 minutes).** Your repo on screen: the image, the
   Compose stack, the role and the pipeline. What runs when, and why in
   that order.
2. **Release (about 4 minutes).** Make a small change, push a `v*` tag,
   and show the pipeline test, scan, publish and deploy it to production,
   then `curl` the new version. Cut the waiting if you like, but don't cut
   between the tag and the result.
3. **Your three questions (about 3 minutes).** `scripts/my-questions.sh`
   prints the three questions picked for your repo. Read each one aloud,
   then answer it, pointing to the files in your repo.

Your GitHub account and repository name must be visible at least once.
Talk over the screen yourself; no generated voice.

**Grading:**

| Criterion | What earns full points | Points |
|---|---|---|
| **Walk-through** | Every part (image, stack, role, pipeline) explained correctly, with the reason for the order, in your own words | 8 |
| **Release** | The tag goes all the way to production in the video and the change is visible with `curl` | 8 |
| **Your three questions** | Each answer is correct, specific to your repo, and points to the file and line it's about (4 + 3 + 3) | 10 |
| **Clarity and time** | 8–12 minutes, easy to follow, sound and screen readable | 4 |

### The question pool

`scripts/my-questions.sh` picks three of these for your repo (from its
name, like your ports). Everyone's set is different.

1. Your Containerfile has more than one stage. What ends up in the final image, what stays behind in the build stage, and why does that matter?
2. Your container runs as a non-root user. Where is that set, and what could an attacker do if it ran as root?
3. What does your `HEALTHCHECK` actually test, and what happens when it fails?
4. Your app waits for Postgres with `condition: service_healthy`. What goes wrong on first start without it, and how did you check that the wait works?
5. Where does Postgres keep its data in your stack, and what happens to the notes after `docker compose down` compared with `docker compose down -v`?
6. How does the database password get into the containers, locally and in the pipeline, and why isn't it in git?
7. Your second playbook run reports `changed=0`. Pick one task in your role and explain what makes it idempotent.
8. What is different between your staging and production inventories, and where in the role are those variables used?
9. What does your Molecule scenario create, converge and verify, and what would it catch that `ansible-lint` doesn't?
10. Walk through the `needs:` in your `ci.yml`: why can't publish run before the scan, and what happens to deploy-production if the scan fails?
11. Your pipeline's default permissions are read-only. Which job needs to write, what does it write, and how is that granted?
12. Trivy fails on HIGH and CRITICAL. What would you do if a HIGH vulnerability had no fix yet, and where would you record that decision?

If you can't explain a part of your repo, that part doesn't count, for the
video or the code, whatever the autograder said.

## Definition of done

- [ ] Image: multi-stage, non-root, `HEALTHCHECK`, `/health` = 200
- [ ] Compose: app + postgres, named volume, network, healthy-wait, no secrets in git; data survives a restart
- [ ] Role renders compose + env from templates; `deploy.yml`; staging ≠ production
- [ ] Second playbook run: `changed=0`; `ansible-lint` clean; `molecule test` green
- [ ] Pipeline: lint → test → build → scan → (main) deploy-staging / (tag) publish → deploy-production
- [ ] Permissions, concurrency, timeouts
- [ ] Your ports in both inventories (`scripts/my-ports.sh`)
- [ ] `docs/report.md`: Architecture, Run locally, Release and deploy, Decisions, Problems and fixes, Security, Video
- [ ] Video: 8–12 min, private on YouTube, shared with adil.akhmetov@sdu.edu.kz, answers your three questions (`scripts/my-questions.sh`)
- [ ] You can explain every file
