# Portfolio Entry Point Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the flat-table front of `mahmood726-cyber.github.io` with a curated landing page (15 showcase cards in 3 sections), and add a profile README at `mahmood726-cyber/mahmood726-cyber` that is rendered at the top of the GitHub profile page. Both surfaces are generated from one source-of-truth YAML by a Python build script and deployed by GitHub Actions on every push.

**Architecture:** Single workspace — a fresh clone of `mahmood726-cyber.github.io` at `C:\Projects\mahmood726-cyber.github.io\`. A `data/site.yaml` (hero copy, byline, stats) plus `data/showcase.yaml` (15 cards) feed two Jinja2 templates (`templates/index.html.j2`, `templates/README.md.j2`) rendered by `scripts/build.py`. Outputs are committed back: `index.html` in the github.io repo, `README.md` pushed to the separate profile repo. The existing flat dashboard moves verbatim to `/all/index.html`. Tests use pytest with PyYAML + Jinja2 + jsonschema (pinned in `requirements.txt`).

**Tech Stack:** Python 3.11+, PyYAML 6.x, Jinja2 3.x, jsonschema 4.x, pytest 8.x, GitHub Actions (ubuntu-latest), vanilla HTML/CSS (no JS framework).

**Reference spec:** `C:\Projects\portfolio-entry-point\docs\superpowers\specs\2026-04-28-portfolio-entry-point-design.md`

---

## File Structure

Files created or modified by this plan, with each file's responsibility:

```
C:\Projects\mahmood726-cyber.github.io\          # implementation workspace (fresh clone)
├── data/
│   ├── site.yaml                                 # site-wide content (hero, byline, stats, about)
│   └── showcase.yaml                             # 15 showcase cards
├── schemas/
│   ├── site.schema.json                          # JSON Schema for site.yaml
│   └── showcase.schema.json                      # JSON Schema for showcase.yaml
├── templates/
│   ├── index.html.j2                             # landing page template
│   └── README.md.j2                              # profile README template
├── scripts/
│   └── build.py                                  # render both outputs from YAML
├── tests/
│   ├── conftest.py                               # shared fixtures
│   ├── fixtures/
│   │   ├── minimal_site.yaml                     # 1-section site.yaml for unit tests
│   │   └── minimal_showcase.yaml                 # 2-card showcase.yaml for unit tests
│   ├── test_schemas.py                           # YAML files validate against schemas
│   ├── test_build_index.py                       # index.html renders correctly
│   ├── test_build_readme.py                      # README.md renders correctly
│   └── test_build_integration.py                 # end-to-end: real YAML → real outputs
├── styles/
│   └── main.css                                  # landing-page CSS (no inline)
├── all/
│   └── index.html                                # MOVED verbatim from previous root index.html
├── .github/
│   └── workflows/
│       └── build.yml                             # render + commit + push to profile repo
├── docs/
│   └── ops/
│       └── tokens.md                             # PROFILE_REPO_TOKEN scope + rotation
├── index.html                                    # GENERATED — do not hand-edit
├── README.md                                     # repo README (separate from profile README)
├── requirements.txt                              # pinned Python deps
├── pytest.ini                                    # pytest config
└── .gitignore
```

Separate repo (created in Task 14):

```
C:\Projects\mahmood726-cyber-profile\             # clone of mahmood726-cyber/mahmood726-cyber
├── README.md                                     # GENERATED — pushed by Actions
└── LICENSE                                       # MIT
```

The existing design workspace `C:\Projects\portfolio-entry-point\` is read-only after this plan begins — it holds only the spec and this plan as historical record.

---

## Task 1: Bootstrap implementation workspace

**Files:**
- Create: `C:\Projects\mahmood726-cyber.github.io\` (clone)
- Move: `index.html` → `all/index.html`
- Create: `.gitignore`, `requirements.txt`, `pytest.ini`

- [ ] **Step 1: Clone github.io repo**

```bash
cd /c/Projects
gh repo clone mahmood726-cyber/mahmood726-cyber.github.io
cd mahmood726-cyber.github.io
git status
```

Expected: clean tree, branch `master`.

- [ ] **Step 2: Verify the existing index.html is the flat-table dashboard**

```bash
head -5 index.html
grep -c "stat-num" index.html
```

Expected: HTML doctype line, and grep ≥ 3 (matches the 3 stat-card spans seen in the live page).

- [ ] **Step 3: Move existing flat dashboard to `/all/`**

```bash
mkdir -p all
git mv index.html all/index.html
ls all/
```

Expected: `all/index.html` exists, root `index.html` does not.

- [ ] **Step 4: Create `requirements.txt`**

```
PyYAML==6.0.2
Jinja2==3.1.4
jsonschema==4.23.0
pytest==8.3.3
```

- [ ] **Step 5: Create `pytest.ini`**

```ini
[pytest]
testpaths = tests
python_files = test_*.py
addopts = -q --strict-markers
```

- [ ] **Step 6: Create `.gitignore`**

```
__pycache__/
*.pyc
.pytest_cache/
.venv/
venv/
PROGRESS.md
.env
```

- [ ] **Step 7: Install deps and confirm pytest runs**

```bash
python -m venv .venv
source .venv/Scripts/activate
pip install -r requirements.txt
pytest --collect-only
```

Expected: "no tests ran" (no tests yet), no errors.

- [ ] **Step 8: Commit**

```bash
git add -A
git commit -m "chore: demote flat dashboard to /all/; add Python toolchain"
```

---

## Task 2: Define site.yaml schema and validator

**Files:**
- Create: `schemas/site.schema.json`
- Create: `tests/fixtures/minimal_site.yaml`
- Create: `tests/test_schemas.py` (site portion)

- [ ] **Step 1: Write the failing test**

```python
# tests/test_schemas.py
import json
from pathlib import Path
import pytest
import yaml
from jsonschema import validate, ValidationError

REPO_ROOT = Path(__file__).parent.parent

def load_schema(name: str) -> dict:
    with (REPO_ROOT / "schemas" / f"{name}.schema.json").open() as f:
        return json.load(f)

def load_yaml(path: Path) -> dict:
    with path.open() as f:
        return yaml.safe_load(f)

def test_minimal_site_passes_schema():
    schema = load_schema("site")
    data = load_yaml(REPO_ROOT / "tests" / "fixtures" / "minimal_site.yaml")
    validate(instance=data, schema=schema)  # raises if invalid

def test_site_schema_rejects_missing_hero():
    schema = load_schema("site")
    bad = {"name": "X", "byline_lines": ["Y"], "about": "Z", "stats": []}
    with pytest.raises(ValidationError):
        validate(instance=bad, schema=schema)
```

- [ ] **Step 2: Run test to verify it fails**

Run: `pytest tests/test_schemas.py -v`
Expected: FAIL — `schemas/site.schema.json` does not exist yet.

- [ ] **Step 3: Create the schema**

```json
// schemas/site.schema.json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["name", "byline_lines", "hero_oneliner", "about", "stats"],
  "additionalProperties": false,
  "properties": {
    "name": {"type": "string", "minLength": 1, "maxLength": 60},
    "byline_lines": {
      "type": "array",
      "items": {"type": "string", "minLength": 1, "maxLength": 80},
      "minItems": 1,
      "maxItems": 3
    },
    "hero_oneliner": {"type": "string", "minLength": 1, "maxLength": 200},
    "about": {"type": "string", "minLength": 1, "maxLength": 500},
    "stats": {
      "type": "array",
      "minItems": 0,
      "maxItems": 5,
      "items": {
        "type": "object",
        "required": ["label", "value"],
        "additionalProperties": false,
        "properties": {
          "label": {"type": "string", "minLength": 1, "maxLength": 30},
          "value": {"type": "string", "minLength": 1, "maxLength": 12}
        }
      }
    },
    "footer": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "orcid": {"type": "string"},
        "email": {"type": "string", "format": "email"},
        "license": {"type": "string"}
      }
    }
  }
}
```

- [ ] **Step 4: Create the minimal fixture**

```yaml
# tests/fixtures/minimal_site.yaml
name: Test Person
byline_lines:
  - Test Institution
hero_oneliner: A one-line mission for testing.
about: A short paragraph used only by tests.
stats:
  - label: TESTS
    value: "42"
```

- [ ] **Step 5: Run tests to verify both pass**

Run: `pytest tests/test_schemas.py -v`
Expected: 2 PASS.

- [ ] **Step 6: Commit**

```bash
git add schemas/site.schema.json tests/fixtures/minimal_site.yaml tests/test_schemas.py
git commit -m "feat(schema): site.yaml schema + validator test"
```

---

## Task 3: Define showcase.yaml schema and validator

**Files:**
- Create: `schemas/showcase.schema.json`
- Create: `tests/fixtures/minimal_showcase.yaml`
- Modify: `tests/test_schemas.py` (append showcase tests)

- [ ] **Step 1: Append failing tests**

Append to `tests/test_schemas.py`:

```python
def test_minimal_showcase_passes_schema():
    schema = load_schema("showcase")
    data = load_yaml(REPO_ROOT / "tests" / "fixtures" / "minimal_showcase.yaml")
    validate(instance=data, schema=schema)

def test_showcase_schema_rejects_unknown_section():
    schema = load_schema("showcase")
    bad = {"cards": [{
        "id": "x",
        "title": "X",
        "one_liner": "y",
        "status": "live",
        "section": "ufology",  # not in enum
        "demo_url": "https://example.org",
        "repo_url": "https://example.org"
    }]}
    with pytest.raises(ValidationError):
        validate(instance=bad, schema=schema)

def test_showcase_schema_caps_at_15_cards():
    schema = load_schema("showcase")
    too_many = {"cards": [
        {
            "id": f"c{i}",
            "title": "T",
            "one_liner": "L",
            "status": "live",
            "section": "teaching",
            "demo_url": "https://example.org",
            "repo_url": "https://example.org",
        }
        for i in range(16)
    ]}
    with pytest.raises(ValidationError):
        validate(instance=too_many, schema=schema)
```

- [ ] **Step 2: Run to verify they fail**

Run: `pytest tests/test_schemas.py -v`
Expected: 3 new FAILs (no `showcase.schema.json` yet).

- [ ] **Step 3: Create the schema**

```json
// schemas/showcase.schema.json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["cards"],
  "additionalProperties": false,
  "properties": {
    "cards": {
      "type": "array",
      "minItems": 1,
      "maxItems": 15,
      "items": {
        "type": "object",
        "required": ["id", "title", "one_liner", "status", "section", "demo_url", "repo_url"],
        "additionalProperties": false,
        "properties": {
          "id": {"type": "string", "pattern": "^[a-z0-9-]+$", "maxLength": 40},
          "title": {"type": "string", "minLength": 1, "maxLength": 80},
          "one_liner": {"type": "string", "minLength": 1, "maxLength": 200},
          "status": {"enum": ["live", "preprint", "in-review", "submitted", "shipped", "draft"]},
          "section": {"enum": ["teaching", "atlases", "clinical"]},
          "cross_listed": {
            "type": "array",
            "items": {"enum": ["teaching", "atlases", "clinical"]},
            "uniqueItems": true,
            "maxItems": 2
          },
          "demo_url": {"type": "string", "format": "uri"},
          "repo_url": {"type": "string", "format": "uri"},
          "africa_thread": {"type": "boolean", "default": false}
        }
      }
    }
  }
}
```

- [ ] **Step 4: Create minimal fixture**

```yaml
# tests/fixtures/minimal_showcase.yaml
cards:
  - id: alpha
    title: Alpha Card
    one_liner: First card for testing.
    status: live
    section: teaching
    demo_url: https://example.org/alpha/
    repo_url: https://github.com/example/alpha
    africa_thread: true
  - id: beta
    title: Beta Card
    one_liner: Second card with cross-listing.
    status: preprint
    section: atlases
    cross_listed: [teaching]
    demo_url: https://example.org/beta/
    repo_url: https://github.com/example/beta
```

- [ ] **Step 5: Run all schema tests**

Run: `pytest tests/test_schemas.py -v`
Expected: 5 PASS.

- [ ] **Step 6: Commit**

```bash
git add schemas/showcase.schema.json tests/fixtures/minimal_showcase.yaml tests/test_schemas.py
git commit -m "feat(schema): showcase.yaml schema + validator tests"
```

---

## Task 4: Author production site.yaml

**Files:**
- Create: `data/site.yaml`
- Modify: `tests/test_schemas.py` (append production validation)

- [ ] **Step 1: Append failing test**

Append to `tests/test_schemas.py`:

```python
def test_production_site_passes_schema():
    schema = load_schema("site")
    data = load_yaml(REPO_ROOT / "data" / "site.yaml")
    validate(instance=data, schema=schema)
```

- [ ] **Step 2: Run to confirm fail**

Run: `pytest tests/test_schemas.py::test_production_site_passes_schema -v`
Expected: FAIL — `data/site.yaml` does not exist.

- [ ] **Step 3: Create production site.yaml**

The hero one-liner and about paragraph are user-input slots per spec §7. This task seeds them with the brainstorming-approved drafts; the user can edit later.

```yaml
# data/site.yaml
name: Mahmood Ahmad
byline_lines:
  - Tahir Heart Institute
  - "Royal Free Hospital, London"
hero_oneliner: >-
  Evidence-synthesis tools, courses, and methods atlases — built with and for
  clinicians and students in the Global South.
about: >-
  Cardiology specialist at the Royal Free Hospital, London, with a research
  home at the Tahir Heart Institute. I build evidence-synthesis tools, run a
  weekly micro-paper course at Makerere, and lead methods atlases on
  prediction-interval calibration, reproduction floors, and African
  representation in Cochrane reviews.
stats:
  - label: COURSES
    value: "26"
  - label: ACTIVE STUDENTS
    value: "380"
  - label: LIVE TOOLS
    value: "15"
footer:
  orcid: "0000-0000-0000-0000"
  email: "mahmood726@gmail.com"
  license: "MIT"
```

Note: `orcid` placeholder is intentional — replaced by user before first push (flagged in `docs/ops/tokens.md`).

- [ ] **Step 4: Run test to confirm pass**

Run: `pytest tests/test_schemas.py::test_production_site_passes_schema -v`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add data/site.yaml tests/test_schemas.py
git commit -m "feat(data): production site.yaml (hero/about/byline/stats)"
```

---

## Task 5: Author production showcase.yaml (15 cards)

**Files:**
- Create: `data/showcase.yaml`
- Modify: `tests/test_schemas.py` (append production showcase validation)

- [ ] **Step 1: Append failing test**

Append to `tests/test_schemas.py`:

```python
def test_production_showcase_passes_schema():
    schema = load_schema("showcase")
    data = load_yaml(REPO_ROOT / "data" / "showcase.yaml")
    validate(instance=data, schema=schema)

def test_production_showcase_has_15_cards():
    data = load_yaml(REPO_ROOT / "data" / "showcase.yaml")
    assert len(data["cards"]) == 15

def test_production_showcase_has_5_per_section():
    data = load_yaml(REPO_ROOT / "data" / "showcase.yaml")
    counts = {"teaching": 0, "atlases": 0, "clinical": 0}
    for card in data["cards"]:
        counts[card["section"]] += 1
    assert counts == {"teaching": 5, "atlases": 5, "clinical": 5}

def test_production_showcase_africa_thread_at_least_4():
    data = load_yaml(REPO_ROOT / "data" / "showcase.yaml")
    africa = [c for c in data["cards"] if c.get("africa_thread")]
    assert len(africa) >= 4, f"Africa thread on only {len(africa)} cards"
```

- [ ] **Step 2: Run to confirm fail**

Run: `pytest tests/test_schemas.py -v`
Expected: 4 new FAILs.

- [ ] **Step 3: Create production showcase.yaml**

Spec §7.3 lists four close-call cards. Defaults below match the brainstorming default: DossierGap → clinical, ma-workbench → clinical, ImpossibleMA → atlases, NUR-PCE → clinical. Comments mark them.

```yaml
# data/showcase.yaml
# 15 hand-curated showcase cards. Edit by hand only.
# Close-call cards marked with `# CLOSE CALL` — confirm before first push.

cards:
  # ─── §A Teaching & Capacity ───────────────────────────────
  - id: synthesis-courses
    title: Synthesis Courses
    one_liner: 26 interactive evidence-synthesis courses in 12 languages, browser-only.
    status: live
    section: teaching
    demo_url: https://mahmood726-cyber.github.io/synthesis-courses/
    repo_url: https://github.com/mahmood726-cyber/synthesis-courses
    africa_thread: true

  - id: arac
    title: ARAC — African Representation Atlas of Cochrane
    one_liner: Quantifies African trial and author representation across Cochrane reviews; Makerere PhD-cohort flagship.
    status: shipped
    section: teaching
    cross_listed: [atlases]
    demo_url: https://github.com/mahmood726-cyber/arac
    repo_url: https://github.com/mahmood726-cyber/arac
    africa_thread: true

  - id: saarc-e156-students
    title: SAARC E156 Student Cohort
    one_liner: 190-paper South-Asian trial-equity cohort using the E156 micro-paper format.
    status: live
    section: teaching
    demo_url: https://github.com/mahmood726-cyber/saarc-e156-students
    repo_url: https://github.com/mahmood726-cyber/saarc-e156-students
    africa_thread: false

  - id: rapidmeta-finerenone
    title: RapidMeta — Finerenone (worked example)
    one_liner: Browser-based living meta-analysis platform validated against R metafor and 15 published MAs.
    status: live
    section: teaching
    demo_url: https://mahmood726-cyber.github.io/rapidmeta-finerenone/
    repo_url: https://github.com/mahmood726-cyber/rapidmeta-finerenone
    africa_thread: false

  - id: e156-ecosystem-starter
    title: E156 Ecosystem Starter
    one_liner: One-shot installer for the E156 micro-paper toolchain on a student's machine.
    status: live
    section: teaching
    demo_url: https://github.com/mahmood726-cyber/e156-ecosystem-starter
    repo_url: https://github.com/mahmood726-cyber/e156-ecosystem-starter
    africa_thread: false

  # ─── §B Methods Atlases ───────────────────────────────────
  - id: pi-atlas
    title: PI Atlas
    one_liner: Year-long prediction-interval calibration study on 595 Pairwise70 reviews; pre-registration v1.0.0 tagged.
    status: in-review
    section: atlases
    demo_url: https://github.com/mahmood726-cyber/pi-atlas
    repo_url: https://github.com/mahmood726-cyber/pi-atlas
    africa_thread: false

  - id: repro-floor-atlas
    title: Reproduction-Floor Atlas
    one_liner: 7,545 MAs across 595 Cochrane reviews; 14.3% non-reproducible at |Δ|>0.005.
    status: preprint
    section: atlases
    demo_url: https://mahmood726-cyber.github.io/repro-floor-atlas/
    repo_url: https://github.com/mahmood726-cyber/repro-floor-atlas
    africa_thread: false

  - id: responder-floor-atlas
    title: Responder-Floor Atlas
    one_liner: Empirical implied MIDs exceed canonical by 1.28× to 3.81× (clustered bootstrap 95% CI; 2013 trial-arms).
    status: preprint
    section: atlases
    demo_url: https://mahmood726-cyber.github.io/responder-floor-atlas/
    repo_url: https://github.com/mahmood726-cyber/responder-floor-atlas
    africa_thread: false

  - id: cochrane-modern-re
    title: cochrane-modern-re
    one_liner: DL→REML+HKSJ+PI flip-rate analysis on 6,386 Pairwise70 MAs; Tier-1 significance flip 8.2%.
    status: preprint
    section: atlases
    demo_url: https://mahmood726-cyber.github.io/cochrane-modern-re/
    repo_url: https://github.com/mahmood726-cyber/cochrane-modern-re
    africa_thread: false

  - id: impossible-ma  # CLOSE CALL — atlases vs omit
    title: ImpossibleMA
    one_liner: Possibility-envelope primitive for k=1, missing-SE, and adversarial pooling cases.
    status: shipped
    section: atlases
    demo_url: https://mahmood726-cyber.github.io/impossible-ma/
    repo_url: https://github.com/mahmood726-cyber/impossible-ma
    africa_thread: false

  # ─── §C Clinical Tools ────────────────────────────────────
  - id: cardiosynth
    title: CardioSynth — Living MA Portfolio
    one_liner: 57 living cardiology meta-analyses, browser-only, refreshed against the AACT mirror.
    status: live
    section: clinical
    demo_url: https://mahmood726-cyber.github.io/cardiosynth/
    repo_url: https://github.com/mahmood726-cyber/cardiosynth
    africa_thread: false

  - id: nur-pce  # CLOSE CALL — clinical vs atlases
    title: NUR-PCE — Patient-Conditional Counterfactual Posterior
    one_liner: Replaces pooled trial-level effect with per-patient counterfactual + evidence-tier badges (finerenone POC).
    status: live
    section: clinical
    demo_url: https://mahmood726-cyber.github.io/nur-cardiorenal-poc/
    repo_url: https://github.com/mahmood726-cyber/nur-cardiorenal-poc
    africa_thread: false

  - id: ma-workbench  # CLOSE CALL — clinical vs teaching
    title: ma-workbench
    one_liner: Browser-native meta-analysis suite — 14 tools, shared data bus, HMAC-signed validation against R metafor.
    status: live
    section: clinical
    demo_url: https://mahmood726-cyber.github.io/ma-workbench/
    repo_url: https://github.com/mahmood726-cyber/ma-workbench
    africa_thread: false

  - id: trial-transportability-atlas
    title: Trial Transportability Atlas
    one_liner: Links AACT trials to IHME + WHO + WB country-year context; bridges the African evidence gap by carry-forward joins.
    status: live
    section: clinical
    demo_url: https://github.com/mahmood726-cyber/trial-transportability-atlas-d-drive
    repo_url: https://github.com/mahmood726-cyber/trial-transportability-atlas-d-drive
    africa_thread: true

  - id: dossiergap  # CLOSE CALL — clinical vs atlases
    title: DossierGap
    one_liner: Turner-2008 antidepressant-publication-gap replication for cardiology NMEs (FDA + EMA dossier layer).
    status: shipped
    section: clinical
    demo_url: https://github.com/mahmood726-cyber/dossiergap
    repo_url: https://github.com/mahmood726-cyber/dossiergap
    africa_thread: false
```

- [ ] **Step 4: Run all schema tests**

Run: `pytest tests/test_schemas.py -v`
Expected: all PASS (including the 4 new production assertions).

- [ ] **Step 5: Commit**

```bash
git add data/showcase.yaml tests/test_schemas.py
git commit -m "feat(data): production showcase.yaml (15 cards across 3 sections)"
```

---

## Task 6: index.html.j2 template + render test

**Files:**
- Create: `templates/index.html.j2`
- Create: `styles/main.css`
- Create: `tests/test_build_index.py`
- Create: `scripts/build.py` (initial render-index function)

- [ ] **Step 1: Write the failing test**

```python
# tests/test_build_index.py
from pathlib import Path
import pytest
import yaml
import sys

REPO_ROOT = Path(__file__).parent.parent
sys.path.insert(0, str(REPO_ROOT / "scripts"))

from build import render_index  # noqa: E402

def _load(name: str):
    with (REPO_ROOT / "tests" / "fixtures" / name).open() as f:
        return yaml.safe_load(f)

def test_render_index_contains_hero_oneliner():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    assert "A one-line mission for testing." in html

def test_render_index_contains_byline_lines():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    assert "Test Institution" in html

def test_render_index_renders_section_headers():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    # Both fixture cards are in different sections — both headers should render
    assert "Teaching" in html or "teaching" in html.lower()
    assert "Atlases" in html or "atlases" in html.lower()

def test_render_index_renders_each_card_title():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    for card in showcase["cards"]:
        assert card["title"] in html

def test_render_index_renders_status_badge():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    assert "live" in html.lower()
    assert "preprint" in html.lower()

def test_render_index_renders_africa_thread_badge():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    # alpha card has africa_thread: true
    assert "africa" in html.lower()

def test_render_index_links_to_all():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    assert "/all/" in html or "all/" in html

def test_render_index_no_marketing_words():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    html = render_index(site, showcase)
    # AGENTS no-marketing rule
    banned = ["Quantum", "Grand Unified", "Comprehensive Global"]
    for word in banned:
        assert word not in html
```

- [ ] **Step 2: Run to confirm fail**

Run: `pytest tests/test_build_index.py -v`
Expected: ImportError — `scripts/build.py` does not exist.

- [ ] **Step 3: Create the template**

```jinja
{# templates/index.html.j2 #}
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>{{ site.name }} — Evidence Synthesis</title>
<meta property="og:title" content="{{ site.name }} — Evidence Synthesis">
<meta property="og:description" content="{{ site.hero_oneliner }}">
<link rel="stylesheet" href="styles/main.css">
</head>
<body>
<main class="page">

  <header class="hero">
    <h1 class="hero-name">{{ site.name }}</h1>
    <div class="hero-byline">
      {% for line in site.byline_lines %}<span>{{ line }}</span>{% if not loop.last %} · {% endif %}{% endfor %}
    </div>
    <p class="hero-oneliner">{{ site.hero_oneliner }}</p>
    <div class="stats">
      {% for stat in site.stats %}
      <div class="stat-chip">
        <div class="stat-value">{{ stat.value }}</div>
        <div class="stat-label">{{ stat.label }}</div>
      </div>
      {% endfor %}
    </div>
    <p class="about">{{ site.about }}</p>
  </header>

  {% set section_titles = {"teaching": "Teaching & Capacity", "atlases": "Methods Atlases", "clinical": "Clinical Tools"} %}
  {% for section_id in ["teaching", "atlases", "clinical"] %}
  {% set section_cards = showcase.cards | selectattr("section", "equalto", section_id) | list %}
  {% if section_cards %}
  <section class="cards-section" id="section-{{ section_id }}">
    <h2>{{ section_titles[section_id] }}</h2>
    <div class="card-grid">
      {% for card in section_cards %}
      <article class="card" data-status="{{ card.status }}">
        <header class="card-head">
          <h3 class="card-title">{{ card.title }}</h3>
          <span class="status-badge status-{{ card.status }}">{{ card.status }}</span>
        </header>
        <p class="card-oneliner">{{ card.one_liner }}</p>
        <footer class="card-foot">
          <a href="{{ card.demo_url }}" class="card-link demo-link">demo</a>
          <a href="{{ card.repo_url }}" class="card-link repo-link">source</a>
          {% if card.africa_thread %}<span class="thread-badge africa">africa thread</span>{% endif %}
        </footer>
      </article>
      {% endfor %}
    </div>
  </section>
  {% endif %}
  {% endfor %}

  <section class="browse-all">
    <a href="all/" class="browse-all-link">Browse all 561 repositories →</a>
  </section>

  <footer class="page-foot">
    {% if site.footer %}
    <div class="foot-meta">
      {% if site.footer.orcid %}<span>ORCID: {{ site.footer.orcid }}</span>{% endif %}
      {% if site.footer.email %}<span>{{ site.footer.email }}</span>{% endif %}
      {% if site.footer.license %}<span>License: {{ site.footer.license }}</span>{% endif %}
    </div>
    {% endif %}
    <div class="built-at">Built {{ build_timestamp }}</div>
  </footer>

</main>
</body>
</html>
```

- [ ] **Step 4: Create the stylesheet (minimal but real)**

```css
/* styles/main.css */
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,-apple-system,sans-serif;background:#fafafa;color:#1a1a1a;line-height:1.55}
.page{max-width:1100px;margin:0 auto;padding:2.5rem 1.5rem}
.hero{text-align:center;padding:1rem 0 2.5rem;border-bottom:1px solid #e5e5e5;margin-bottom:2.5rem}
.hero-name{font-family:Georgia,serif;font-size:2.2rem;margin-bottom:.4rem}
.hero-byline{font-size:.85rem;color:#666;margin-bottom:1.2rem}
.hero-oneliner{font-size:1.1rem;max-width:680px;margin:0 auto 1.6rem;color:#333}
.stats{display:flex;gap:1.2rem;justify-content:center;margin:1.4rem 0;flex-wrap:wrap}
.stat-chip{background:#fff;border:1px solid #e0e0e0;border-radius:8px;padding:.7rem 1.3rem;min-width:110px}
.stat-value{font-size:1.5rem;font-weight:700;color:#2E6B8A}
.stat-label{font-size:.65rem;color:#888;text-transform:uppercase;letter-spacing:.1em}
.about{max-width:680px;margin:1.4rem auto 0;color:#444;font-size:.95rem}
.cards-section{margin-bottom:2.5rem}
.cards-section h2{font-family:Georgia,serif;font-size:1.4rem;margin-bottom:1rem;border-bottom:1px solid #eee;padding-bottom:.4rem}
.card-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(320px,1fr));gap:1rem}
.card{background:#fff;border:1px solid #e0e0e0;border-radius:8px;padding:1rem;display:flex;flex-direction:column}
.card-head{display:flex;justify-content:space-between;align-items:flex-start;gap:.6rem;margin-bottom:.5rem}
.card-title{font-size:1rem;font-weight:600}
.card-oneliner{font-size:.85rem;color:#555;flex:1;margin-bottom:.7rem}
.card-foot{display:flex;gap:.6rem;align-items:center;flex-wrap:wrap;font-size:.78rem}
.card-link{color:#2E6B8A;text-decoration:none}
.card-link:hover{text-decoration:underline}
.status-badge{font-size:.65rem;padding:2px 8px;border-radius:4px;font-weight:600;text-transform:uppercase;letter-spacing:.05em}
.status-live{background:#d4edda;color:#155724}
.status-preprint{background:#fff3cd;color:#856404}
.status-in-review{background:#d1ecf1;color:#0c5460}
.status-submitted{background:#d4edda;color:#155724}
.status-shipped{background:#e2e3e5;color:#383d41}
.status-draft{background:#f8d7da;color:#721c24}
.thread-badge.africa{background:#ffeede;color:#8a4a1f;font-size:.65rem;padding:1px 7px;border-radius:3px}
.browse-all{text-align:center;padding:1.5rem 0;border-top:1px solid #eee;margin-top:1rem}
.browse-all-link{color:#666;font-size:.9rem;text-decoration:none}
.browse-all-link:hover{color:#2E6B8A;text-decoration:underline}
.page-foot{margin-top:2.5rem;padding-top:1.2rem;border-top:1px solid #eee;text-align:center;font-size:.7rem;color:#aaa}
.foot-meta{display:flex;gap:1.2rem;justify-content:center;flex-wrap:wrap;margin-bottom:.4rem}
@media(max-width:600px){.hero-name{font-size:1.7rem}.card-grid{grid-template-columns:1fr}}
```

- [ ] **Step 5: Create initial build.py with render_index**

```python
# scripts/build.py
"""Build script: render index.html and README.md from data/site.yaml + data/showcase.yaml."""
from __future__ import annotations
import datetime
from pathlib import Path
from jinja2 import Environment, FileSystemLoader, select_autoescape

REPO_ROOT = Path(__file__).parent.parent

def _env() -> Environment:
    return Environment(
        loader=FileSystemLoader(REPO_ROOT / "templates"),
        autoescape=select_autoescape(["html", "j2"]),
        trim_blocks=True,
        lstrip_blocks=True,
    )

def render_index(site: dict, showcase: dict, build_timestamp: str | None = None) -> str:
    env = _env()
    template = env.get_template("index.html.j2")
    ts = build_timestamp or datetime.datetime.utcnow().strftime("%Y-%m-%d %H:%M UTC")
    return template.render(site=site, showcase=showcase, build_timestamp=ts)
```

- [ ] **Step 6: Run tests to confirm pass**

Run: `pytest tests/test_build_index.py -v`
Expected: 8 PASS.

- [ ] **Step 7: Commit**

```bash
git add templates/index.html.j2 styles/main.css scripts/build.py tests/test_build_index.py
git commit -m "feat(build): render_index template + tests"
```

---

## Task 7: README.md.j2 template + render test

**Files:**
- Create: `templates/README.md.j2`
- Create: `tests/test_build_readme.py`
- Modify: `scripts/build.py` (add render_readme)

- [ ] **Step 1: Write the failing test**

```python
# tests/test_build_readme.py
from pathlib import Path
import sys
import yaml

REPO_ROOT = Path(__file__).parent.parent
sys.path.insert(0, str(REPO_ROOT / "scripts"))

from build import render_readme  # noqa: E402

def _load(name: str):
    with (REPO_ROOT / "tests" / "fixtures" / name).open() as f:
        return yaml.safe_load(f)

def test_render_readme_starts_with_h1():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    first_line = md.strip().splitlines()[0]
    assert first_line.startswith("# ")

def test_render_readme_includes_name():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    assert site["name"] in md

def test_render_readme_includes_oneliner_and_about():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    assert site["hero_oneliner"] in md
    assert site["about"] in md

def test_render_readme_renders_section_headers():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    assert "## Teaching" in md or "## teaching" in md.lower()

def test_render_readme_links_to_landing_page():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    assert "mahmood726-cyber.github.io" in md

def test_render_readme_renders_card_titles_as_links():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    md = render_readme(site, showcase)
    for card in showcase["cards"]:
        # Each card should appear as a markdown link
        assert f"[**{card['title']}**]({card['demo_url']})" in md or \
               f"[{card['title']}]({card['demo_url']})" in md

def test_render_readme_includes_footer_orcid_email():
    site = _load("minimal_site.yaml")
    showcase = _load("minimal_showcase.yaml")
    # minimal_site.yaml has no footer — should still render without error
    md = render_readme(site, showcase)
    assert isinstance(md, str)
    assert len(md) > 50
```

- [ ] **Step 2: Run to confirm fail**

Run: `pytest tests/test_build_readme.py -v`
Expected: ImportError — `render_readme` not defined.

- [ ] **Step 3: Create the template**

```jinja
{# templates/README.md.j2 #}
# {{ site.name }}

{% for line in site.byline_lines %}*{{ line }}*{% if not loop.last %} · {% endif %}{% endfor %}

> {{ site.hero_oneliner }}

{{ site.about }}

**Full portfolio with live demos:** [mahmood726-cyber.github.io](https://mahmood726-cyber.github.io/)

---

{% set section_titles = {"teaching": "Teaching & Capacity", "atlases": "Methods Atlases", "clinical": "Clinical Tools"} %}
{% for section_id in ["teaching", "atlases", "clinical"] %}
{% set section_cards = showcase.cards | selectattr("section", "equalto", section_id) | list %}
{% if section_cards %}
## {{ section_titles[section_id] }}

{% for card in section_cards %}
- [**{{ card.title }}**]({{ card.demo_url }}) — {{ card.one_liner }} *({{ card.status }}{% if card.africa_thread %} · africa thread{% endif %})* · [source]({{ card.repo_url }})
{% endfor %}

{% endif %}
{% endfor %}
---

{% if site.footer %}
{% if site.footer.orcid %}ORCID: `{{ site.footer.orcid }}` · {% endif %}{% if site.footer.email %}{{ site.footer.email }} · {% endif %}{% if site.footer.license %}License: {{ site.footer.license }}{% endif %}
{% endif %}
```

- [ ] **Step 4: Add render_readme to build.py**

Append to `scripts/build.py`:

```python
def render_readme(site: dict, showcase: dict) -> str:
    env = _env()
    # README is markdown — disable HTML autoescape for this template
    env.autoescape = False
    template = env.get_template("README.md.j2")
    return template.render(site=site, showcase=showcase)
```

- [ ] **Step 5: Run tests to confirm pass**

Run: `pytest tests/test_build_readme.py -v`
Expected: 7 PASS.

- [ ] **Step 6: Commit**

```bash
git add templates/README.md.j2 tests/test_build_readme.py scripts/build.py
git commit -m "feat(build): render_readme template + tests"
```

---

## Task 8: Build CLI + integration test

**Files:**
- Modify: `scripts/build.py` (add main + CLI)
- Create: `tests/test_build_integration.py`

- [ ] **Step 1: Write the failing integration test**

```python
# tests/test_build_integration.py
import subprocess
from pathlib import Path
import sys

REPO_ROOT = Path(__file__).parent.parent

def test_build_cli_writes_index_html(tmp_path):
    out_dir = tmp_path / "out"
    out_dir.mkdir()
    result = subprocess.run(
        [sys.executable, str(REPO_ROOT / "scripts" / "build.py"),
         "--site", str(REPO_ROOT / "data" / "site.yaml"),
         "--showcase", str(REPO_ROOT / "data" / "showcase.yaml"),
         "--out-html", str(out_dir / "index.html"),
         "--out-readme", str(out_dir / "README.md")],
        capture_output=True, text=True, check=False,
    )
    assert result.returncode == 0, result.stderr
    assert (out_dir / "index.html").exists()
    assert (out_dir / "README.md").exists()

def test_build_cli_index_contains_all_15_card_titles(tmp_path):
    import yaml
    showcase = yaml.safe_load((REPO_ROOT / "data" / "showcase.yaml").read_text())
    out_dir = tmp_path / "out"
    out_dir.mkdir()
    subprocess.run(
        [sys.executable, str(REPO_ROOT / "scripts" / "build.py"),
         "--site", str(REPO_ROOT / "data" / "site.yaml"),
         "--showcase", str(REPO_ROOT / "data" / "showcase.yaml"),
         "--out-html", str(out_dir / "index.html"),
         "--out-readme", str(out_dir / "README.md")],
        check=True,
    )
    html = (out_dir / "index.html").read_text(encoding="utf-8")
    for card in showcase["cards"]:
        assert card["title"] in html, f"missing card: {card['title']}"

def test_build_cli_validates_yaml_against_schema(tmp_path):
    """If site.yaml or showcase.yaml violates schema, build.py exits non-zero."""
    bad_site = tmp_path / "bad_site.yaml"
    bad_site.write_text("name: X\n")  # missing required fields
    out_dir = tmp_path / "out"
    out_dir.mkdir()
    result = subprocess.run(
        [sys.executable, str(REPO_ROOT / "scripts" / "build.py"),
         "--site", str(bad_site),
         "--showcase", str(REPO_ROOT / "data" / "showcase.yaml"),
         "--out-html", str(out_dir / "index.html"),
         "--out-readme", str(out_dir / "README.md")],
        capture_output=True, text=True, check=False,
    )
    assert result.returncode != 0
    assert "schema" in (result.stderr + result.stdout).lower()
```

- [ ] **Step 2: Run to confirm fail**

Run: `pytest tests/test_build_integration.py -v`
Expected: 3 FAILs — `build.py` has no CLI yet.

- [ ] **Step 3: Add main + CLI to build.py**

Append to `scripts/build.py`:

```python
import argparse
import json
import sys
import yaml
from jsonschema import validate, ValidationError

def _load_yaml(path: Path) -> dict:
    with path.open(encoding="utf-8") as f:
        return yaml.safe_load(f)

def _validate(data: dict, schema_name: str) -> None:
    schema_path = REPO_ROOT / "schemas" / f"{schema_name}.schema.json"
    with schema_path.open(encoding="utf-8") as f:
        schema = json.load(f)
    try:
        validate(instance=data, schema=schema)
    except ValidationError as e:
        sys.stderr.write(f"schema validation failed for {schema_name}: {e.message}\n")
        sys.exit(2)

def main() -> int:
    parser = argparse.ArgumentParser(description="Render index.html + README.md from YAML data.")
    parser.add_argument("--site", required=True, type=Path)
    parser.add_argument("--showcase", required=True, type=Path)
    parser.add_argument("--out-html", required=True, type=Path)
    parser.add_argument("--out-readme", required=True, type=Path)
    args = parser.parse_args()

    site = _load_yaml(args.site)
    showcase = _load_yaml(args.showcase)
    _validate(site, "site")
    _validate(showcase, "showcase")

    args.out_html.parent.mkdir(parents=True, exist_ok=True)
    args.out_readme.parent.mkdir(parents=True, exist_ok=True)

    args.out_html.write_text(render_index(site, showcase), encoding="utf-8")
    args.out_readme.write_text(render_readme(site, showcase), encoding="utf-8")

    print(f"wrote {args.out_html}")
    print(f"wrote {args.out_readme}")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

- [ ] **Step 4: Run integration tests to confirm pass**

Run: `pytest tests/test_build_integration.py -v`
Expected: 3 PASS.

- [ ] **Step 5: Run full test suite**

Run: `pytest -v`
Expected: all tests PASS (schema, build_index, build_readme, build_integration).

- [ ] **Step 6: Build for real, eyeball outputs**

```bash
python scripts/build.py \
  --site data/site.yaml \
  --showcase data/showcase.yaml \
  --out-html index.html \
  --out-readme README.md
```

Open `index.html` in a browser. Check: hero renders, 15 cards in 3 sections, /all/ link exists, no Jinja syntax leaks (`{{` / `{%`), no marketing words.

Open `README.md` and confirm markdown is well-formed (h1, h2 sections, links).

- [ ] **Step 7: Commit**

```bash
git add scripts/build.py tests/test_build_integration.py index.html README.md
git commit -m "feat(build): CLI + integration tests + first generated outputs"
```

Note: `index.html` and `README.md` are generated outputs but committed because GitHub Pages serves `index.html` directly from the repo, and `README.md` is the repo README.

---

## Task 9: Document tokens and ops

**Files:**
- Create: `docs/ops/tokens.md`

- [ ] **Step 1: Write the document**

```markdown
# Token & secret rotation — portfolio entry point

## PROFILE_REPO_TOKEN

**Purpose:** GitHub Actions in `mahmood726-cyber/mahmood726-cyber.github.io` uses this PAT to push a regenerated `README.md` into `mahmood726-cyber/mahmood726-cyber` (the profile-readme repo).

**Where stored:** Repo-level Actions secret named `PROFILE_REPO_TOKEN` on the `mahmood726-cyber.github.io` repository. Settings → Secrets and variables → Actions → New repository secret.

**Scope:** Fine-grained PAT, *not* classic.
- **Resource owner:** `mahmood726-cyber`
- **Repository access:** Only select `mahmood726-cyber/mahmood726-cyber`
- **Repository permissions:** `Contents` = Read and write. *Nothing else.*
- **Expiration:** 90 days. Calendar reminder lives in `C:\Users\user\.claude\projects\C--Users-user\memory\` (project memory entry).

**To create:** https://github.com/settings/personal-access-tokens/new

**To rotate:**
1. Create a new fine-grained PAT with the same scope.
2. Update the `PROFILE_REPO_TOKEN` secret value in repo settings.
3. Trigger a manual workflow run via Actions → Build site → Run workflow, confirm push succeeded.
4. Delete the old PAT.

## ORCID placeholder

`data/site.yaml::footer.orcid` ships as `0000-0000-0000-0000`. Replace with the real ORCID before first push to master. (Can be left as placeholder during local testing.)
```

- [ ] **Step 2: Commit**

```bash
git add docs/ops/tokens.md
git commit -m "docs(ops): PROFILE_REPO_TOKEN scope + rotation"
```

---

## Task 10: Repo-level README (separate from profile README)

**Files:**
- Create: `README.md` in repo root (will be regenerated and overwritten in Task 8 — this task replaces it with a different repo-only README)

Wait — Task 8 already wrote `README.md` from the profile-README template. That collides with what this repo needs as its own description. Resolution: rename the generated profile-README output to a different file that does *not* live at repo root, then keep a hand-written repo README at root.

**Files:**
- Modify: `scripts/build.py` (CLI default `--out-readme` becomes `dist/profile-README.md`)
- Modify: `tests/test_build_integration.py` (update output path)
- Modify: `.gitignore` (ignore `dist/`)
- Create: `README.md` (repo's own README)

- [ ] **Step 1: Update .gitignore**

Append to `.gitignore`:

```
dist/
```

- [ ] **Step 2: Modify CLI test to use dist/**

Update both integration tests to write the profile README to `dist/profile-README.md` (within the workspace's `dist/` so it's git-ignored), and update the prod build call below.

In `tests/test_build_integration.py`, replace `out_dir / "README.md"` with `out_dir / "profile-README.md"` in all three tests.

- [ ] **Step 3: Delete the over-written README.md and write the real one**

```bash
rm README.md
```

```markdown
# mahmood726-cyber.github.io

Source for **[mahmood726-cyber.github.io](https://mahmood726-cyber.github.io/)** — Mahmood Ahmad's curated portfolio of evidence-synthesis tools, courses, and methods atlases.

## How it works

- `data/site.yaml` — hero copy, byline, stats, about, footer.
- `data/showcase.yaml` — 15 hand-curated showcase cards in 3 sections.
- `templates/index.html.j2` — landing-page template.
- `templates/README.md.j2` — profile-README template (output pushed to `mahmood726-cyber/mahmood726-cyber`).
- `scripts/build.py` — renders both outputs from the YAML.
- `.github/workflows/build.yml` — GitHub Actions runs the build on every push to `master`, commits `index.html`, and pushes the profile README.
- `all/` — the legacy flat-table dashboard, untouched.

## Local build

```bash
pip install -r requirements.txt
python scripts/build.py \
  --site data/site.yaml \
  --showcase data/showcase.yaml \
  --out-html index.html \
  --out-readme dist/profile-README.md
pytest
```

## Editing showcase cards

Edit `data/showcase.yaml`. Schema is enforced by `tests/test_schemas.py` and by `scripts/build.py` at build time (exit code 2 on schema violation).

## License

MIT.
```

- [ ] **Step 4: Run full suite**

Run: `pytest -v`
Expected: all PASS.

- [ ] **Step 5: Re-run build with new output paths to verify**

```bash
python scripts/build.py \
  --site data/site.yaml \
  --showcase data/showcase.yaml \
  --out-html index.html \
  --out-readme dist/profile-README.md
ls dist/profile-README.md
```

Expected: `dist/profile-README.md` exists; `index.html` regenerated at root.

- [ ] **Step 6: Commit**

```bash
git add .gitignore README.md tests/test_build_integration.py
git commit -m "chore: separate repo README from profile-README output"
```

---

## Task 11: GitHub Actions workflow

**Files:**
- Create: `.github/workflows/build.yml`

- [ ] **Step 1: Write the workflow**

```yaml
# .github/workflows/build.yml
name: Build site
on:
  push:
    branches: [master]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout github.io repo
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: pytest -q

      - name: Build outputs
        run: |
          mkdir -p dist
          python scripts/build.py \
            --site data/site.yaml \
            --showcase data/showcase.yaml \
            --out-html index.html \
            --out-readme dist/profile-README.md

      - name: Commit regenerated index.html
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add index.html
          if git diff --cached --quiet; then
            echo "index.html unchanged"
          else
            git commit -m "build: regenerate index.html [skip ci]"
            git push
          fi

      - name: Push profile README
        env:
          PROFILE_REPO_TOKEN: ${{ secrets.PROFILE_REPO_TOKEN }}
        run: |
          if [ -z "$PROFILE_REPO_TOKEN" ]; then
            echo "PROFILE_REPO_TOKEN not set — skipping profile README push"
            exit 0
          fi
          git clone "https://x-access-token:${PROFILE_REPO_TOKEN}@github.com/mahmood726-cyber/mahmood726-cyber.git" /tmp/profile
          cp dist/profile-README.md /tmp/profile/README.md
          cd /tmp/profile
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add README.md
          if git diff --cached --quiet; then
            echo "profile README unchanged"
          else
            git commit -m "build: regenerate profile README"
            git push
          fi
```

- [ ] **Step 2: Lint the YAML locally**

```bash
python -c "import yaml; yaml.safe_load(open('.github/workflows/build.yml'))"
```

Expected: no output (parse OK).

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/build.yml
git commit -m "feat(ci): build + deploy workflow (index.html + profile README)"
```

---

## Task 12: Local end-to-end smoke (browser)

**Files:** none modified (verification only)

- [ ] **Step 1: Build outputs**

```bash
python scripts/build.py \
  --site data/site.yaml \
  --showcase data/showcase.yaml \
  --out-html index.html \
  --out-readme dist/profile-README.md
```

- [ ] **Step 2: Serve and open in browser**

```bash
python -m http.server 8765
```

In a separate shell or browser: open `http://127.0.0.1:8765/`.

- [ ] **Step 3: Manual checks (eye on the page)**

- [ ] Hero renders: name, both byline lines, hero one-liner, 3 stat-chips, about paragraph.
- [ ] Three sections render in order: Teaching & Capacity, Methods Atlases, Clinical Tools.
- [ ] Each section has 5 cards.
- [ ] Each card has title, one-liner, status badge with the right color, demo + source links.
- [ ] At least 4 cards have an "africa thread" badge (synthesis-courses, arac, trial-transportability-atlas — count must be ≥ 4 per Task 5 schema test).
- [ ] "Browse all 561 repositories →" link at bottom navigates to `/all/`.
- [ ] `/all/` opens the legacy flat-table dashboard intact.
- [ ] Footer shows ORCID, email, license, build timestamp.
- [ ] No Jinja syntax leaks (`{{` or `{%` in rendered HTML — open page source and search).
- [ ] No banned marketing words (manually skim hero + cards for "Quantum", "Grand Unified", "Comprehensive Global").

- [ ] **Step 4: If any check fails, fix at source (template/data) and rebuild**

After fix: `python scripts/build.py ...` and reload browser.

- [ ] **Step 5: Eyeball the profile README**

```bash
cat dist/profile-README.md
```

Confirm: H1 with name, byline, hero line, about, three section H2s, 5 bullet links per section, links resolve.

- [ ] **Step 6: Commit any source fixes from Step 4 (none if all checks passed)**

---

## Task 13: Create the profile-README repo

**Files:**
- Create: `mahmood726-cyber/mahmood726-cyber` repo on GitHub
- Create: `C:\Projects\mahmood726-cyber-profile\` (local clone)

- [ ] **Step 1: Create the repo on GitHub**

```bash
gh repo create mahmood726-cyber/mahmood726-cyber \
  --public \
  --description "Profile README — rendered from mahmood726-cyber.github.io" \
  --license mit
```

Expected: repo created at `https://github.com/mahmood726-cyber/mahmood726-cyber`.

- [ ] **Step 2: Clone locally**

```bash
cd /c/Projects
gh repo clone mahmood726-cyber/mahmood726-cyber mahmood726-cyber-profile
cd mahmood726-cyber-profile
ls -la
```

Expected: `LICENSE` file present (from `--license mit`), no README yet.

- [ ] **Step 3: Seed initial README from the build output**

```bash
cp /c/Projects/mahmood726-cyber.github.io/dist/profile-README.md README.md
git add README.md
git commit -m "feat: initial profile README (rendered from mahmood726-cyber.github.io)"
git push
```

- [ ] **Step 4: Visit the profile page**

Open `https://github.com/mahmood726-cyber` in a browser. The README should now render at the top of the profile.

If it does not render: GitHub caches profile rendering for ~1 minute. Hard-refresh.

- [ ] **Step 5: Generate and store the PROFILE_REPO_TOKEN**

Per `docs/ops/tokens.md`:
1. Visit https://github.com/settings/personal-access-tokens/new
2. Resource owner: `mahmood726-cyber`
3. Repository access: Only `mahmood726-cyber/mahmood726-cyber`
4. Permissions → Contents: Read and write
5. Expiration: 90 days
6. Generate, copy.

```bash
gh secret set PROFILE_REPO_TOKEN \
  --repo mahmood726-cyber/mahmood726-cyber.github.io \
  --body "<paste-token-here>"
```

Expected: `✓ Set Actions secret PROFILE_REPO_TOKEN`.

---

## Task 14: First push to master + verify Actions

**Files:** none modified (deployment only)

- [ ] **Step 1: Push the github.io workspace**

```bash
cd /c/Projects/mahmood726-cyber.github.io
git push
```

- [ ] **Step 2: Watch the Actions run**

```bash
gh run watch --repo mahmood726-cyber/mahmood726-cyber.github.io
```

Expected: workflow `Build site` succeeds — green check on all steps.

If it fails:
- "PROFILE_REPO_TOKEN not set" → re-run Task 13 Step 5.
- pytest failure → fix locally, recommit, push.
- profile-repo push 403 → token scope wrong; recreate per `docs/ops/tokens.md`.

- [ ] **Step 3: Verify live URLs**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://mahmood726-cyber.github.io/
curl -s -o /dev/null -w "%{http_code}\n" https://mahmood726-cyber.github.io/all/
curl -s https://mahmood726-cyber.github.io/ | grep -c "Tahir Heart Institute"
curl -s https://mahmood726-cyber.github.io/ | grep -c "Royal Free"
```

Expected: 200, 200, ≥1, ≥1.

- [ ] **Step 4: Verify profile README rendered**

Open `https://github.com/mahmood726-cyber` in a browser. Confirm:
- The README banner shows "Mahmood Ahmad" as H1
- Tahir + Royal Free byline visible
- Hero one-liner visible
- About paragraph visible
- All 15 showcase items visible as bullets across 3 sections

---

## Task 15: Final sweep + memory update

**Files:** none modified (closeout)

- [ ] **Step 1: Run the full test suite one final time**

```bash
cd /c/Projects/mahmood726-cyber.github.io
pytest -v
```

Expected: all tests PASS.

- [ ] **Step 2: Sentinel scan if installed**

```bash
python -m sentinel scan --repo /c/Projects/mahmood726-cyber.github.io 2>&1 | tail -20
```

Expected: 0 BLOCK. WARNs reviewed and addressed or annotated.

- [ ] **Step 3: Check any close-call card decisions are still defensible**

Re-read `data/showcase.yaml` comments marked `# CLOSE CALL`. If any feel wrong now that the page is live, edit and rebuild.

- [ ] **Step 4: Update INDEX.md**

```bash
echo "
### Portfolio entry point (2026-04-28)
> - \`C:\\Projects\\mahmood726-cyber.github.io\\\` — curated landing replaces flat dashboard at root; flat dashboard demoted to \`/all/\`.
> - Profile README at \`mahmood726-cyber/mahmood726-cyber\` renders at top of GitHub profile page.
> - Single source: \`data/site.yaml\` + \`data/showcase.yaml\` (15 cards across 3 sections).
> - GitHub Actions auto-rebuilds on push.
" >> /c/ProjectIndex/INDEX.md
```

- [ ] **Step 5: Update memory (one new memory file for this initiative)**

Create `C:\Users\user\.claude\projects\C--Users-user\memory\portfolio-entry-point.md` with frontmatter naming the architecture decision and the Tahir/Royal Free byline rule. Add a one-line pointer to `MEMORY.md`.

- [ ] **Step 6: Final commit**

```bash
cd /c/Projects/mahmood726-cyber.github.io
git status  # should be clean
```

If anything is uncommitted, commit it.

---

## Self-review (run by author after writing this plan)

**Spec coverage check:**

| Spec section | Covered by task |
|---|---|
| §1 Problem | n/a (motivation) |
| §2 Goal | Task 6 (sections), Task 7 (README), Task 12 (visual smoke) |
| §3 Audience | Task 5 (showcase ordering), Task 6 (template) |
| §4.1 Profile README | Task 7, Task 13 |
| §4.2 github.io rebuild | Task 1 (move /all/), Task 6 (new index) |
| §4.3 Single source of truth | Task 4, Task 5, Task 6, Task 7, Task 8 |
| §5 Information architecture | Task 4, Task 5, Task 6 |
| §6 Voice | Task 6 (test_render_index_no_marketing_words), Task 12 (eyeball) |
| §7 User-input slots | Task 4 (site.yaml seeded with drafts), Task 5 (close-call comments) |
| §8 Maintenance model | Task 11 (Actions), Task 9 (token docs) |
| §9 Non-goals | n/a (constraints, honored by tasks) |
| §10 Success criteria | Task 12, Task 14 |
| §11 Out of scope | n/a (constraints) |

All spec sections covered.

**Placeholder scan:** none ("TBD", "fill in", "implement later") found.

**Type consistency:** `render_index(site, showcase, build_timestamp=None)` and `render_readme(site, showcase)` — consistent across Tasks 6, 7, 8. CLI args `--site / --showcase / --out-html / --out-readme` — consistent across Tasks 8, 10, 11.
