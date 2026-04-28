# Portfolio Entry Point — Design Spec

**Date:** 2026-04-28
**Author:** Mahmood Ahmad (with Claude)
**Status:** Approved for implementation planning
**Scope:** Single design pass. No implementation in this document.

---

## 1. Problem

`github.com/mahmood726-cyber` lists 561 public repositories with no curation. The profile page itself is anonymous: no display name, no bio, no avatar metadata, no profile README, no pinned repos. An outsider — academic peer, student, clinician, journal editor — who lands on the profile sees a flat reverse-chronological feed of cryptic repo names and bounces.

A portfolio site does exist at `mahmood726-cyber.github.io` (live, served from the `mahmood726-cyber/mahmood726-cyber.github.io` repo, MIT-licensed, last pushed 2026-04-27) but is currently a flat searchable table with the heading *"Evidence Synthesis Portfolio · Mahmood Ahmad · Tahir Heart Institute · Live Project Dashboard"* and 172 "Ready" rows. The existing site mentions Tahir but omits the Royal Free clinical role and the Makerere teaching role entirely. It is a registry view, not a curated entry. It does not tell a story, does not foreground the unifying thread, and treats a 4-paper Pairwise70 atlas the same as a one-off utility.

The two surfaces — GitHub profile page and github.io site — are complementary front doors that are both under-curated.

## 2. Goal

Build a curated entry point that lets an outside reader, in under 30 seconds, understand:

- Who Mahmood is (one human sentence).
- What the unifying thread of the work is.
- Three clear thematic groupings, each with ~5 showcase items linked to live demos and source.
- Where to dig deeper if they want the full 561-repo catalog.

The unifying thread, locked during brainstorming: **building evidence-synthesis capacity in the Global South**, with students as the primary audience and Africa as the explicit thematic spine.

## 3. Audience

Locked during brainstorming as **B-leading**:

| Tier | Audience | What they need above the fold |
|------|----------|-------------------------------|
| Primary | Students (Makerere PhD cohort, SAARC E156 cohort, future learners) | Courses, worked examples, RapidMeta apps, ARAC as flagship |
| Secondary | Academic peers, methodologists, journal editors | Methods atlases earning placement just below fold |
| Secondary | Clinicians who would use the live tools | Living MAs, decision-support dashboards, transportability work — Africa angle made explicit |

Africa thread is **woven through every section**, not isolated as an "Africa" tab.

## 4. Architecture

Two complementary artifacts, generated from one source of truth.

### 4.1 Profile README (new)

A new repository `mahmood726-cyber/mahmood726-cyber` containing a `README.md`. GitHub renders this README at the top of `github.com/mahmood726-cyber` for every visitor. ~50 lines of markdown.

The README is the front door for anyone arriving via a repo URL, a search hit, or a paper citation. It must work as plain markdown — no JavaScript, no external CSS — because GitHub's profile renderer strips most styling.

### 4.2 github.io rebuild

A new curated `index.html` becomes the front of `mahmood726-cyber.github.io`. The existing flat-table dashboard moves to `/all/index.html` verbatim, kept as the deep catalog for completeness and to preserve any inbound deep-links.

### 4.3 Single source of truth

Both artifacts read from `data/showcase.yaml` (committed in the `mahmood726-cyber.github.io` repo). A small build script (`scripts/build.py`, Python, no third-party deps beyond PyYAML and Jinja2) renders:

- `index.html` (for GitHub Pages)
- `README.md` (committed to the `mahmood726-cyber/mahmood726-cyber` profile repo on the same push)

GitHub Actions on push to `master` runs the build and pushes the README to the profile repo via a fine-scoped PAT. No manual deploy.

## 5. Information architecture

```
HERO  ─ name · two-line institutional byline · 1-line mission · 3 stat-chips
       (byline:    Tahir Heart Institute  /  Royal Free Hospital, London)
       (stat-chips: # courses · # active students · # live tools)
│
├─ §A  Teaching & Capacity (B — top of page, above fold)
│      • Synthesis Courses (26 × 12 langs)
│      • Makerere PhD cohort (ARAC)
│      • SAARC E156 student cohort
│      • RapidMeta (worked examples)
│      • E156 micro-paper format
│
├─ §B  Methods Atlases (A — earned placement, just below fold)
│      • PI Atlas
│      • Reproduction-Floor Atlas
│      • Responder-Floor Atlas
│      • ARAC (also in §A — cross-listed)
│      • cochrane-modern-re
│
├─ §C  Clinical Tools (C — Africa angle explicit)
│      • CardioSynth (57 living MAs)
│      • NUR-PCE (patient-conditional posterior)
│      • ma-workbench (browser-native MA suite)
│      • Trial Transportability Atlas (African Gap)
│      • DossierGap (Turner-2008 cardiology replication)
│
└─ §D  Browse all  →  /all/  (existing flat dashboard, untouched)

FOOTER ─ ORCID · email · license · last-built timestamp
```

5 cards per curated section × 3 sections = **15 hand-curated showcase cards.** Each card schema (in `showcase.yaml`):

```yaml
- id: arac
  title: ARAC — African Representation Atlas of Cochrane
  one_liner: Quantifies African trial and author representation across Cochrane reviews; Makerere PhD-cohort flagship.
  status: live              # live | preprint | in-review | submitted | shipped
  section: teaching         # teaching | atlases | clinical
  cross_listed: [atlases]   # optional
  demo_url: https://mahmood726-cyber.github.io/arac/
  repo_url: https://github.com/mahmood726-cyber/arac
  africa_thread: true       # surfaces Africa-thread badge
```

ARAC is the only card cross-listed (teaching + atlases) — it is genuinely both.

## 6. Voice

- **Identity:** *Mahmood Ahmad — Tahir Heart Institute (research / methods home) · Royal Free Hospital, London (cardiology specialist)*, used openly. Tahir is on the existing site already; Royal Free is new on this build. Makerere is a *teaching* affiliation, not employer — referred to in the About paragraph and in card copy ("Makerere PhD cohort"), not in the institutional byline.
- **Hero tone:** warm-pedagogical, one human sentence. Not "platform" or "ecosystem".
- **Card tone:** clinical-precise, one sentence each, no marketing words. AGENTS.md `No-Marketing Rule` applies: no "Global / Full / Complete / Integrated / Quantum / Grand Unified" without implementation that supports the claim *now*.
- **No emojis** anywhere.
- **No shields.io badge clutter.** Status is a flat text-on-color label, defined inline in CSS.

## 7. Three user-input slots

Three slots in the spec are placeholders. The user fills these — they shape voice and selection in ways the assistant cannot.

### 7.1 Hero one-liner (≤ 18 words)

Placeholder draft: *"Evidence-synthesis tools, courses, and methods atlases — built with and for clinicians and students in the Global South."*

Knobs to consider:
- Lead with people vs. lead with methods.
- Name "Africa" explicitly vs. "Global South".
- Name Tahir Heart Institute / Makerere vs. keep affiliations abstract.

### 7.2 About paragraph (≤ 60 words)

Sits below the hero. The only block where the user speaks in first person — every other word on the page is a card title or a status badge.

Trade-off: how much personal narrative (Makerere insider, cardiology + methodology dual track) is public vs. implicit.

### 7.3 Showcase close-call decisions

Default selection in §5 above. Four cards are flagged in `showcase.yaml` as `// CLOSE CALL — confirm`:

- **DossierGap** — clinical-tools (§C) or atlases (§B)?
- **ma-workbench** — clinical-tools (§C) or teaching (§A)?
- **ImpossibleMA** — atlases (§B) or omit from the curated 15 entirely?
- **NUR-PCE** — clinical-tools (§C) or atlases (§B)?

User decides at spec-review time.

## 8. Maintenance model

- **Curated showcase:** `data/showcase.yaml`, ≤ 15 entries. Hand-edited. Source-controlled. Slow-changing (months between edits).
- **`/all/` deep catalog:** continues to be auto-generated from the existing registry pipeline (whatever populates the current 172-row table). Untouched by this work.
- **Build trigger:** GitHub Actions on push to `master` of `mahmood726-cyber.github.io`.
  - Step 1 — render `index.html` from `data/showcase.yaml` + `templates/index.html.j2`. Commit back to `master` if changed.
  - Step 2 — render `README.md` from the same YAML + `templates/README.md.j2`. Check out `mahmood726-cyber/mahmood726-cyber` profile repo into a workflow tempdir, overwrite its `README.md`, commit if changed, push to `master`.
  - Authentication: a fine-scoped Personal Access Token stored as the `PROFILE_REPO_TOKEN` Actions secret. Scope: `contents:write` on the single profile repo only — not org-wide, not all-repos. Token lifecycle and rotation are tracked in `docs/ops/tokens.md` (out of scope here, opens with first build).
  - The profile repo contains only `README.md` and a `LICENSE` — no separate-branch dance is needed.

## 9. Non-goals

- **Will not** touch the existing 172-row dashboard's data pipeline.
- **Will not** add new repos or migrate any existing repo's contents.
- **Will not** pin repos via the GitHub UI. Pinning has a 6-repo cap and is brittle; the README does this job better.
- **Will not** add SEO/Open Graph beyond a single OG card per surface.
- **Will not** build a CMS, search-as-you-type, or analytics integration.
- **Will not** replace `mahmood726-cyber.github.io/all/` with any visual redesign — it ships as-is, just demoted from `/` to `/all/`.

## 10. Success criteria

- A first-time visitor to `github.com/mahmood726-cyber` sees a profile README that names who Mahmood is, what the work is, and links to ≤ 5 showcase items grouped into the three sections.
- A first-time visitor to `mahmood726-cyber.github.io` sees a hero, an about paragraph, and 15 showcase cards in 3 sections, with `/all/` reachable from the footer.
- Both surfaces build from one push to `master` with zero manual steps.
- Africa thread is visible (badge or thread-tag) on at least 4 of the 15 cards.
- Existing `/all/` flat dashboard works unchanged at its new URL.

## 11. Out of scope for this design

Decomposed into separate future specs (do not scope-creep into this one):

- A redesign of the `/all/` flat catalog.
- A separate Africa-only landing page or microsite.
- Per-project ORCID + Crossref DOI badges (waiting on DOI assignment for several atlases).
- A "what's new" / changelog band on the landing page.

## 12. Open questions

None. All open questions resolved in brainstorming.
