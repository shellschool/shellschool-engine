# Shell School — Lab File Format Specification

**Status:** v0.1 draft
**Owner:** shellschool-engine
**Scope:** defines the on-disk format every lab in every domain repo (shellschool-web, shellschool-network, shellschool-ad, shellschool-cloud, …) must follow so the engine can load, render, grade and QC-score it without per-repo special cases.

This spec covers hosts, services, files, vulnerabilities, flags, hints, checks, lessons and quizzes — the full shape of a lab. It does not cover the renderer's UI code or the QC scoring rubric itself (see `COVERAGE.md` in each domain repo for the standards-mapping side of QC).

---

## 1. Design goals

- **One format, every domain.** A web lab and an Active Directory lab describe wildly different environments, but they're both just "hosts with services, files and vulnerabilities, wrapped in a lesson." One schema should flex to fit both instead of each repo inventing its own.
- **Declarative, not scripted.** A lab is data (YAML), not code. The engine interprets it. This is what makes QC review, diffing and machine validation possible — a reviewer can read a lab file top to bottom and know exactly what it does, without executing anything.
- **No real targets, ever.** Every host, IP, domain, company name, and CVE-flavored bug in a lab is fictional or deliberately defanged. The schema has no field for "real target" because there is no such field to fill in.
- **Browser-only.** Nothing in a lab file assumes a real OS, container, or VM exists. "Services" and "files" are simulated state the engine renders through a fake terminal/proxy/desktop — not actual processes.
- **Gradeable without a human in the loop.** Every lab must be completable and checkable by the `checks` block alone, so a learner gets an immediate, deterministic "solved" state.

---

## 2. Repository layout

Each domain repo (e.g. `shellschool-web`) holds its labs under:

```
labs/
  <module-slug>/
    <lab-slug>/
      lab.yaml          # required — the full lab definition (this spec)
      lesson.md          # required — teaching content, referenced by lab.yaml
      assets/             # optional — images, sample files shown in the simulated FS
        diagram.svg
        leaked.zip
COVERAGE.md              # required per repo — maps labs to OWASP/MITRE/NIST/vendor standards
```

- `module-slug` groups related labs into a teachable unit (e.g. `sql-injection`, `kerberoasting`). This is the unit shown in the module catalog on the hub site.
- `lab-slug` is one lab inside that module (e.g. `01-union-based`, `02-blind-boolean`).
- IDs are derived from the path: a lab's canonical ID is `<repo>/<module-slug>/<lab-slug>` (e.g. `shellschool-web/sql-injection/01-union-based`). This ID is what the engine uses for progress tracking, URLs, and certificates — it must never change once a lab ships. If a lab is renamed, keep the old slug as a redirect entry in the module's `_redirects.yaml` (engine-level file, out of scope here).

---

## 3. Top-level `lab.yaml` schema

```yaml
schema_version: 1              # required — bumped on breaking schema changes
id: 01-union-based              # required — must match the lab-slug directory name
title: "Union-Based SQL Injection"
track: core                    # core | optional  (matches Module Map tiers)
difficulty: beginner           # beginner | intermediate | advanced | expert
estimated_minutes: 25
tags: [sql-injection, web, owasp-a03]
objectives:
  - "Identify a reflected error that leaks column count"
  - "Build a UNION SELECT payload to exfiltrate data from another table"
standards:                      # optional — cross-links into COVERAGE.md; keep in sync
  owasp: ["A03:2021-Injection"]
  mitre_attack: []              # empty where not applicable (e.g. most web labs)
  nist: []
lesson: lesson.md                # required — relative path, rendered before/alongside the lab
environment:
  hosts: [ ... ]                 # see §4
flags: [ ... ]                   # see §7
hints: [ ... ]                   # see §8
checks: [ ... ]                  # see §9
quiz: [ ... ]                    # see §11
```

Every field marked **required** must be present for a lab to pass QC's "functional completeness" gate. `schema_version` exists so the engine can run multiple schema generations side by side while older labs are migrated — bump it only when you make a change that breaks backward compatibility (removing a field, changing a type), not for additive changes.

---

## 4. `environment.hosts[]`

A lab's environment is a list of simulated hosts. Most web labs have exactly one; network/AD labs commonly have several.

```yaml
hosts:
  - id: web01                      # required — unique within this lab, used by services/files to anchor
    hostname: shop.fictionalco.lab # required — must end in a reserved fake TLD: .lab, .internal, or .test
    ip: 10.20.30.40                 # required — must be RFC 1918 / RFC 5737 (private or documentation-only) space
    os: linux                       # linux | windows | network-device | unknown
    role: "Public web server"       # short human description, shown in the simulated network map
    services: [ ... ]               # see §5, scoped to this host
    files: [ ... ]                  # see §6, scoped to this host's simulated filesystem
```

**Validation rules (enforced by the engine's lint step, not just QC review):**
- `hostname` must end in `.lab`, `.internal`, or `.test` — never a real-looking public TLD. This is a hard lint failure, not a warning.
- `ip` must fall inside `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, or `192.0.2.0/24` / `198.51.100.0/24` / `203.0.113.0/24` (the RFC 5737 documentation ranges, useful when a lab wants to look like a public IP without being a real one).
- Company/brand names referenced anywhere in a lab (`fictionalco`, `megacorp`, etc.) must appear in the engine's reserved fictional-names list (`shellschool-engine/fictional-names.yaml`) so two labs don't accidentally collide on the same fake brand with different backstories, and so none of them shadow a real company name.

---

## 5. `services[]` (per host)

```yaml
services:
  - id: http-main                 # required — unique within the host
    port: 80
    protocol: http                # http | https | ssh | smb | ldap | kerberos | ftp | dns | custom
    banner: "nginx/1.18.0 (Ubuntu)"   # what a port scan / banner grab shows the learner
    simulated_app: webapp-shop       # required — key into `assets/` or an engine-provided app template
    notes: "Front-end to the vulnerable search endpoint"
```

- `simulated_app` points at either a bundled engine template (e.g. the engine ships a generic "vulnerable PHP shop" template that labs can configure) or a lab-local app defined inline under `inline_app:` (for bespoke cases). Exactly one of `simulated_app` or `inline_app` must be set.
- Services are what populate the simulated terminal's `nmap`-equivalent output. A service the learner is never meant to find (e.g. a decoy) is marked `discoverable: false` and is omitted from default scan output, appearing only if the learner takes a more thorough enumeration action defined elsewhere in the lesson.

---

## 6. `files[]` (per host — simulated filesystem)

```yaml
files:
  - path: /var/www/html/search.php
    kind: source                   # source | config | credential | binary | document | log
    content_ref: assets/search.php  # relative path to the real file content shown to the learner
    readable_by: [www-data]        # which simulated users/contexts can read this file; empty = world-readable
    contains_flag: false           # true if a flag (see §7) is embedded in this file's content
```

- `content_ref` files live in the lab's `assets/` folder and are plain text/binary — the engine streams them into the simulated FS verbatim. Nothing here is executed; "running" a script in a lab is itself simulated via `checks` logic (§9), not real code execution.
- `readable_by` drives the access-control simulation: a learner who hasn't yet escalated to a given simulated user/context gets a permission-denied response when trying to read the file, which is itself part of the puzzle in privilege-escalation labs.

---

## 7. `vulns[]`

Vulnerabilities are described separately from services/files so the same underlying bug class can be documented once and QC-reviewed for accuracy independent of the specific lab dressing.

```yaml
vulns:
  - id: sqli-search
    type: sql-injection             # controlled vocabulary — see engine's vuln-types.yaml
    cwe: CWE-89
    location:
      host: web01
      service: http-main
      entry_point: "GET /search.php?q="
    mechanic: >
      The `q` parameter is concatenated directly into a SQL query without
      parameterization. An attacker-controlled UNION SELECT can append
      arbitrary result columns to the rendered search results.
    exploit_summary: >
      Determine column count via ORDER BY, then UNION SELECT known-type
      literals until output renders in the visible response, then substitute
      a query against the `users` table to exfiltrate credentials.
    realism_notes: >
      Based on the general class of classic reflected UNION-based SQLi;
      not modeled on any specific disclosed CVE or real product.
```

- `type` is drawn from a controlled vocabulary maintained in the engine repo so QC and the module catalog can group/filter labs by vulnerability class consistently across all domain repos.
- `realism_notes` exists specifically for the QC "technical accuracy" gate — it's where the lab author states what real-world class of bug this mirrors and confirms it isn't tied to a specific real disclosed vulnerability, a real product's actual code, or a real incident.

---

## 8. `flags[]`

```yaml
flags:
  - id: flag-1
    value: "SHELLSCHOOL{uni0n_s3l3ct_f0r_th3_w1n}"   # required — must match engine's flag format regex
    points: 100
    awarded_for: "Successfully exfiltrating the admin password hash via UNION SELECT"
```

- Flag values must match `^SHELLSCHOOL\{[a-zA-Z0-9_]{6,64}\}$` — this is what lets the engine validate a submission instantly client-side without a server round trip, and what keeps flags visually consistent across every domain.
- A lab may have multiple flags (partial-credit labs, multi-stage chains); `points` across all flags in a lab should sum to a round number (100, 200…) to keep scoring/leaderboards consistent.

---

## 9. `hints[]`

```yaml
hints:
  - id: hint-1
    unlocks_after_seconds: 120       # hint is hidden until this much time has elapsed in-lab
    cost_points: 10                  # optional — deducted from the lab's score if revealed
    text: "Try changing the number of columns requested — how would you find out how many there are without triggering an error?"
```

- Hints are ordered and progressive: `hint-1` is the vaguest nudge, later hints get increasingly concrete, and the final hint in a lab's list may restate the exploit mechanic almost directly. This mirrors the `mechanic` field in `vulns[]` but is written for the learner's voice/pacing rather than the reviewer's.
- `unlocks_after_seconds` prevents a learner from skipping straight to the answer the moment they open the lab; it's a soft gate the engine enforces client-side.

---

## 10. `checks[]`

Checks define how the engine knows the lab is solved, independent of flag submission (useful for labs where the "proof" is a state change rather than a flag string — e.g. "you successfully added yourself to Domain Admins" in an AD lab).

```yaml
checks:
  - id: check-exfil
    type: flag_submitted             # flag_submitted | simulated_state | file_read | service_response
    flag_id: flag-1                   # required when type == flag_submitted
  - id: check-state
    type: simulated_state
    condition: "host.web01.simulated_db.users_table.leaked == true"
```

- `type: flag_submitted` is the common case and just checks the learner pasted a valid flag into the submission box.
- `type: simulated_state` lets the engine's simulated backend flip an internal boolean/variable when a learner's sequence of actions (commands typed, requests sent) matches the exploit path, and the check reads that state — this is what supports labs with no discrete "flag" moment (privilege escalation chains, lateral movement labs).
- A lab's overall "solved" status is `true` once every check in `checks[]` with `required: true` (default) evaluates true; checks marked `required: false` are optional bonus objectives shown with a star in the UI.

---

## 11. Lesson content (`lesson.md`)

`lesson.md` is plain Markdown, rendered in a side panel alongside the simulated environment. It is not part of the YAML schema itself but follows a loose convention so modules read consistently:

```markdown
# <Lab title>

## What you'll learn
...

## Background
<!-- the concept, explained plainly, before the learner touches anything -->

## Walkthrough (optional, collapsed by default)
<!-- step-by-step solve path, hidden behind a "Show walkthrough" toggle in the UI
     so learners who want to struggle first aren't spoiled -->

## Further reading
- Link to OWASP/MITRE/NIST reference material (real, external, authoritative sources —
  this is the one place a lab legitimately points outward)
```

The "Walkthrough" section is what QC checks for completeness against the `vulns[].exploit_summary` and `hints[]` — the three should tell a consistent story at three levels of granularity (terse/mechanic, guided/hints, full/walkthrough).

---

## 12. `quiz[]`

A short knowledge check shown after the lab is solved, reinforcing the underlying concept rather than re-testing the specific exploit steps.

```yaml
quiz:
  - id: q1
    prompt: "Why does parameterized querying (prepared statements) prevent this class of attack?"
    options:
      - id: a
        text: "It encrypts the database connection"
      - id: b
        text: "It separates query structure from user-supplied data, so input can never be interpreted as SQL syntax"
      - id: c
        text: "It blocks all requests containing the word SELECT"
    correct_option_id: b
    explanation: >
      Parameterized queries send the query structure and the user's data to the
      database as separate channels, so the database never parses user input as
      part of the SQL grammar — the vulnerability class is structurally closed,
      not just filtered.
```

- 2–4 options per question, exactly one correct, written so a wrong option is plausible rather than a joke answer (QC's "learning design" gate checks this).
- Quizzes test the *concept*, not lab trivia — a learner who understood the underlying bug class but forgot the exact flag format should still pass the quiz.

---

## 13. Minimal complete example

```yaml
schema_version: 1
id: 01-union-based
title: "Union-Based SQL Injection"
track: core
difficulty: beginner
estimated_minutes: 25
tags: [sql-injection, web, owasp-a03]
objectives:
  - "Determine column count via ORDER BY"
  - "Exfiltrate data from another table via UNION SELECT"
standards:
  owasp: ["A03:2021-Injection"]
lesson: lesson.md

environment:
  hosts:
    - id: web01
      hostname: shop.fictionalco.lab
      ip: 10.20.30.40
      os: linux
      role: "Public web server"
      services:
        - id: http-main
          port: 80
          protocol: http
          banner: "nginx/1.18.0 (Ubuntu)"
          simulated_app: webapp-shop
      files:
        - path: /var/www/html/search.php
          kind: source
          content_ref: assets/search.php
          readable_by: []
          contains_flag: false

vulns:
  - id: sqli-search
    type: sql-injection
    cwe: CWE-89
    location:
      host: web01
      service: http-main
      entry_point: "GET /search.php?q="
    mechanic: "The q parameter is concatenated directly into a SQL query without parameterization."
    exploit_summary: "Find column count via ORDER BY, then UNION SELECT against the users table."
    realism_notes: "Generic class of classic reflected UNION-based SQLi; not tied to a real disclosed CVE."

flags:
  - id: flag-1
    value: "SHELLSCHOOL{uni0n_s3l3ct_f0r_th3_w1n}"
    points: 100
    awarded_for: "Exfiltrating the admin password hash via UNION SELECT"

hints:
  - id: hint-1
    unlocks_after_seconds: 120
    cost_points: 10
    text: "How would you find out how many columns the query returns, without triggering a visible error?"

checks:
  - id: check-exfil
    type: flag_submitted
    flag_id: flag-1

quiz:
  - id: q1
    prompt: "Why does parameterized querying prevent this class of attack?"
    options:
      - id: a
        text: "It encrypts the database connection"
      - id: b
        text: "It separates query structure from user-supplied data"
      - id: c
        text: "It blocks requests containing the word SELECT"
    correct_option_id: b
    explanation: "Parameterized queries never let user input be parsed as SQL syntax."
```

---

## 14. Open questions / future versions

- **Multi-stage labs** (several linked `lab.yaml` files sharing one environment) aren't covered in v0.1 — likely a `chain.yaml` manifest referencing an ordered list of lab IDs, deferred until the first chain-style module is actually built.
- **Timed/competitive modes** (CTF-style scoreboards) would need a `scoring.time_decay` block — not needed for the initial self-paced launch.
- **AD-specific primitives** (domain objects, group memberships, GPOs) will likely need a richer `environment.directory:` block beyond plain hosts/services once the AD/red-team tracks are built out; this spec's `simulated_state` check type is intentionally generic enough to support that without a breaking change.

Feedback and schema changes go through the usual module-authoring review — update this file and bump `schema_version` for any breaking change, and call it out in the PR description so every domain repo's lint step can be updated together.
