# mbse-cesam-starter

> A starter kit for **Model-Based Systems Engineering (MBSE)** projects under the **CESAM** methodology, with notes on Cameo Systems Modeler / MagicDraw, SysML, Arcadia/Capella and MagicGrid.

This repository is the public, methodology-only companion of MBSE work I run for clients. The actual client models live in private repositories under NDA. Here you'll find:

- Methodology notes (CESAM, INCOSE / ISO 15288, MagicGrid)
- A reference folder layout for organizing SysML / Arcadia models
- A starter Domain-Specific Modeling Language (DSML) checklist
- Requirements engineering templates
- A reading list for teams starting their MBSE journey

---

## Who this is for

- Systems engineering teams launching an MBSE rollout
- Project managers running V-cycle programs and considering the shift to MBSE
- Architects standardizing on SysML / Cameo / Capella / MagicGrid
- ILS / RAMS engineers wanting to plug into a structured systems-engineering backbone

## CESAM in one paragraph

**CESAM** (CESAMES Systems Architecting Method) is a French-origin systems-architecting framework that structures the work into four interlocking domains: **operational**, **functional**, **constructional** and **safety / dependability**. Each domain has its own model artifacts, its own stakeholders and its own validation criteria. CESAM is methodology-agnostic on the modeling tool — it works in Cameo, in Capella, in Sparx EA, or even on a whiteboard — but the discipline it enforces is what makes industrial-scale deployments tractable.

## Reference folder layout

\`\`\`
model/
  01_operational/        # mission, operational scenarios, capabilities
  02_functional/         # functional architecture, exchanges, scenarios
  03_constructional/     # logical & physical architecture, allocations
  04_safety/             # FTA, FMEA, dependability
requirements/
  stakeholder/           # high-level needs, captured as text + ReqIF
  system/                # derived system requirements (SysML reqs)
  trace/                 # bidirectional traceability matrices
docs/
  decisions/             # architecture decision records (ADRs)
  reviews/               # review meeting minutes & action items
scripts/                  # Cameo macros, Groovy automation, import/export
\`\`\`

## DSML rollout checklist

A Domain-Specific Modeling Language (DSML) is what turns a generic SysML model into a model the whole engineering organization actually uses. Rolling one out without a checklist is how MBSE programs quietly die. A working baseline:

- [ ] Stakeholder mapping done — who validates what?
- [ ] Domain concepts identified and named (no synonyms, no overloads)
- [ ] Stereotypes, tagged values, tooling profile drafted in Cameo
- [ ] Profile reviewed by at least two pilot teams
- [ ] Migration path defined for existing models
- [ ] Training kit (slides + hands-on) shipped to all teams
- [ ] Validation rules / DSML \`OCL\` constraints in place
- [ ] CI checks on the model (e.g. via Teamwork Cloud + scripts) running
- [ ] Governance: who can change the profile, and under what process?
- [ ] Retrospective scheduled at 1 month and 3 months post-rollout

## Recommended reading

- **CESAM Reference Book** — Pascal Roques, Daniel Krob et al.
- **SysML Distilled** — Lenny Delligatti
- **INCOSE SE Handbook v5** — INCOSE
- **ISO/IEC/IEEE 15288** — Systems and software engineering — System life cycle processes
- **MagicGrid Book of Knowledge** — Dassault / No Magic

## Roadmap

- [ ] Add a sample SysML model exported as images (operational, functional, constructional, safety views)
- [ ] Add an OCL constraint pack for a typical DSML
- [ ] Add a Groovy macro starter pack for Cameo
- [ ] Add a ReqIF round-trip example between Polarion and Cameo

---

## About the maintainer

Maintained by [Esaie Tchetagni Ngassa](https://github.com/tchetagni) — MBSE Systems Architect & Project Manager. Most recent MBSE mission: worldwide DSML deployment at **Safran Seats** under CESAM methodology, using Cameo Systems Modeler 2022x. CentraleSupélec Mastère Spécialisé in Project Management & Systems Engineering. INCOSE / ISO 15288 certified.

Reach out: [tchetagni@gmail.com](mailto:tchetagni@gmail.com)
