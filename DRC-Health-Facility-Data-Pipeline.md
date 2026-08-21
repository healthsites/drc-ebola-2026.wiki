# DRC Health Facility Data Pipeline — updated wiki copy

Changes from the current live page:
- Removed the "48 hours from submission to API availability" target turnaround claim, and the "48-hour, five-phase workflow" heading and hour windows (h0–4, h2–8, etc.) — these weren't sourced from anywhere and don't reflect an actual commitment.
- Added a new "Import Review (one-time)" subsection describing the mandatory 14-day OSM community consultation from the [OSM Import Guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines), which the page didn't previously mention.
- Updated US5.1's acceptance criteria to drop the 48-hour figure.
- Updated the Appendix A diagram's API node label.
- Added a dated changelog line under the title, consistent with the page's existing convention.

---

# DRC Health Facility Data Pipeline

**Project overview, OSM import methods & priority backlog**

`healthsites.io` · `INRB/UMIE` · `University of Oxford (Pandemic Sciences)`
*August 2026 — Import Review process clarified; unsourced turnaround figures removed (see [Appendix A](#appendix-a--pipeline-process-diagram) and OSM Import Guidelines). June 2026 — validation methods expanded (imagery, OSM conflation, extrinsic comparison, ground-truthing); process diagram added.*

> - **Project board:** https://github.com/orgs/healthsites/projects/7/views/1
> - **Issues (epics & user stories):** https://github.com/healthsites/drc-ebola-2026/issues
> - **healthsites.io API:** https://github.com/healthsites/healthsites/wiki/API
> - https://healthsites.io/map?country=Democratic%20Republic%20of%20the%20Congo
> - https://data.humdata.org/organization/healthsites
> - Get in contact if you have health facility data that you'd like to share to OSM - https://healthsites.io/contact

---

## Contents

- [1. The project in brief](#1-the-project-in-brief)
- [2. OSM import methods](#2-osm-import-methods)
  * [Import approach options](#import-approach-options)
  * [Import Review (one-time)](#import-review-one-time)
  * [Five-phase workflow](#five-phase-workflow)
  * [Validation methods](#validation-methods)
  * [Tagging & attribution schema](#tagging--attribution-schema)
  * [Conflict resolution](#conflict-resolution)
  * [Quality, licensing & handover](#quality-licensing--handover)
  * [Roles](#roles)
- [3. Priority epics & user stories](#3-priority-epics--user-stories)
- [4. Priority rationale & decision gates](#4-priority-rationale--decision-gates)
- [Appendix A — Pipeline process diagram](#appendix-a--pipeline-process-diagram)

---

## 1. The project in brief

**The gap.** During the DRC Ebola Bundibugyo 2026 (**BDBV2026**) response, WHO and Health Cluster partners are identifying facilities — activated treatment centres, reactivated health posts, previously unregistered private facilities — that are not yet in OpenStreetMap. Because they are not in OSM, the healthsites.io API cannot serve them, so the BDBV2026 dashboard's facility-density layer (which feeds the SEIR model across **519 health zones**) understates real healthcare capacity in exactly the zones that matter.

https://inrb-umie.github.io/BDBV2026-Epidemic_Dashboard/

https://github.com/INRB-UMIE/BDBV2026-Data/

**What is proposed.** A managed pipeline that takes facility data from outbreak stakeholders (WHO, INSP, Health Cluster partners), publishes it to OpenStreetMap under ODbL, and makes it immediately available via the healthsites.io API for the dashboard to consume on its next build.

- **Initial focus:** Ituri Province and surrounding affected zones.
- **Process:** a one-time, 14-day OSM community Import Review precedes the first upload, per the [OSM Import Guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines). Once that window closes and concerns are addressed, the pipeline runs continuously for the duration of the response.
- **Three data categories handled:** new facilities (import), updates to existing facilities (status, services, coordinates), and conflicts/duplicates (human review).

**What it enables.** A real-time — not stale — capacity layer for the SEIR model; every responder-identified facility becomes findable in shared infrastructure (also consumed by WHO AccessMod, UNICEF GigaSpatial, IOM DTM); and a durable DRC baseline that persists in OSM after the outbreak, so the next response starts higher.

---

## 2. OSM import methods

> Per the [OSM Import Guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines), an import is a **merge** with existing OSM data — planned, documented, and consulted with the local community — not a bulk overwrite. The methods below follow that principle.

### Import approach options

| Option  | Approach                                                                                                                                                                       | Best for                                | 
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------- |
| **A**   | **MapRoulette-assisted distributed validation.** Data split into MapRoulette task sets by health zone / facility type; community mappers review, validate, and flag conflicts. | Multi-source validation, surge capacity |
| **B**   | **Direct bulk import with QA.** Centralised validation by Kartoza + INSP reviewers; single changeset per health zone.                                                          | Data that is already high quality       |
| **C** ⭐ | **Hybrid (recommended default).** MapRoulette for facilities with conflicts or updates; direct import for high-confidence new facilities.                                      | Balancing speed and quality             |

### Import Review (one-time)

Before any data is uploaded, the pipeline plan itself goes through the OSM Import Guidelines' review process:

1. A post tagged `import` and `import-proposal` is submitted to the [OSM Community Forum](https://community.openstreetmap.org/tag/import), describing the dataset, source, license, translation approach, and conflation plan, with a link to this wiki page.
2. Local and relevant OSM communities, and HOT, are notified directly given the humanitarian nature of this import.
3. Uploading may only begin once **14 days have passed** and all concerns raised have been addressed.
4. This is a one-time gate for the pipeline's documented scope. Expanding that scope later — a new facility type, for example — may require re-consultation; onboarding additional sources within the documented scope should not.

### Five-phase workflow

Once the Import Review window has closed, each batch of submitted data runs through the same five phases:

1. **Submission & consolidation** — receive from all sources, standardise to CSV, deduplicate (<100m), classify into new / updates / conflicts, emit three data files + summary.
2. **Authorisation & preparation** — ODbL authorisation letter signed by INSP (with WHO co-signature); MapRoulette tasks configured; team briefed.

> 🚦 **Decision gate:** no publication without signed ODbL authority.

3. **Validate & conflate** — community review (OSM / Missing Maps) with conflation against existing OSM data to avoid duplicates, supported by satellite/aerial imagery (Bing, Sentinel-2, Mapillary); extrinsic data comparison (GRID3 MoH master list, DHIS2, WHO GHFD); and field ground-truthing by local teams. Conflicts resolved by INSP expert review.
4. **OSM publishing** — one changeset per health zone (50–200 features), full attribution tags, final QA, submit to OSM API v0.6, verify in history.
5. **API ingestion & dashboard integration** — healthsites.io ETL detects changes via Overpass, refreshes API cache, emits change feed; BDBV2026 ingests on next build and re-runs the SEIR model.

There is no fixed turnaround target for how fast a batch moves through these five phases; cadence depends on validation and community review capacity at the time.

### Validation methods

| Method                                   | Purpose                                                                             |
| ----------------------------------------- | ------------------------------------------------------------------------------------ |
| **Satellite / aerial imagery**           | Confirm location and footprint.                                                     |
| **Conflation against existing OSM data** | Merge with what is already mapped; prevent duplicates.                              |
| **Extrinsic data comparison**            | Cross-check against the GRID3 MoH master list, DHIS2, and the WHO GHFD.             |
| **Ground-truthing**                      | Local teams verify status, services, and coordinates on site.                       |
| **Community & expert review**            | OSM / Missing Maps consultation, second-mapper sign-off, INSP review for conflicts. |

### Tagging & attribution schema

**Standard tags**

```
name
amenity / healthcare       = hospital, clinic, health_post, pharmacy, laboratory
operational_status         = operational | non_operational | reactivated | unknown
                             (never assumed)
addr:district / health_zone:name
healthcare:speciality
contact:phone              = +243, institutional only
```

**Provenance**

```
source        = WHO | INSP | INRB-UMIE | Health Cluster
created_by    = healthsites-io-import
```

**Changeset**

```
comment       = full attribution
campaign      = BDBV2026
import:uuid   = <uuid>
naming        = DRC-BDBV2026-FacilityData-[HealthZone]
```
> Reverts are **whole-changeset**.

### Conflict resolution

Triggered by coordinate divergence **>100m**, name/type mismatch, or status disagreement. INSP expert reviews against imagery and extrinsic references, makes the authoritative decision, logs it, and tags `conflict_resolved=yes`.

### Quality, licensing & handover

- ODbL compliance verified before any submission.
- PII and security-sensitive data excluded.
- ~10% aerial spot-check; MapRoulette tasks double-validated.
- **Post-import:** the OSM / Missing Maps community maintains the data, with an INSP focal point for status changes and quarterly validation against the DHIS2 baseline.

### Roles

| Function                                 | Owner              |
| ----------------------------------------- | ------------------ |
| Data coordinator                         | healthsites.io     |
| Technical lead (MapRoulette, changesets) | Kartoza            |
| QA / authoritative review                | INSP               |
| Community validation & surge             | OSM / Missing Maps |
| API testing & dashboard ingestion        | INRB/UMIE          |

---

## 3. Priority epics & user stories

Five epics, nine stories, ordered by delivery priority. Format: *As a [role], I want [capability], so that [value]* + acceptance criteria (AC). Tracked as GitHub issues on the [project board](https://github.com/orgs/healthsites/projects/7/views/1) and in the [issues list](https://github.com/healthsites/drc-ebola-2026/issues).

### Epic 1 — Data intake & ODbL authorisation

*Gating epic — owns the licensing decision gate.*

- [ ] **US1.1 — Low-friction submission.** As an outbreak responder (WHO / Health Cluster), I want to submit facility data in my existing format, so that the facilities I'm using enter the open commons without extra work.
  * **AC:** CSV, Excel, or GeoJSON accepted; fields mapped to the standard schema; receipt logged by source and time.
- [ ] **US1.2 — Open-data authority.** As the DRC MoH (INSP) data authority, I want a clear ODbL authorisation letter, so that I can confirm open release within my mandate.
  * **AC:** authorisation letter signed by INSP (WHO co-signature where applicable) before any publication; ODbL compatibility confirmed; PII and security-sensitive fields excluded.

### Epic 2 — Consolidation & conflict classification

- [ ] **US2.1 — Clean, classified data.** As the healthsites.io data coordinator, I want incoming data deduplicated and classified into new / updates / conflicts, so that each record follows the correct workflow.
  * **AC:** dedup on coordinates <100m; coordinates validated (WGS84, in-country); three output files + summary report produced.
- [ ] **US2.2 — Authoritative conflict decisions.** As an INSP expert reviewer, I want conflicts flagged with imagery and extrinsic-data context, so that I can resolve them authoritatively.
  * **AC:** conflict log maintained; each decision recorded with rationale; resolved records tagged `conflict_resolved=yes`.

### Epic 3 — OSM validation & publication

- [ ] **US3.1 — Efficient, multi-source validation.** As an OSM community mapper, I want validation tasks structured by health zone and facility type in MapRoulette, so that I can validate efficiently against multiple references.
  * **AC:** three task sets (new / updates / conflicts); each task validated against imagery, existing OSM data, extrinsic datasets, and (where available) field ground-truthing; second-mapper sign-off.
- [ ] **US3.2 — Compliant, reversible import.** As the Kartoza technical lead, I want one attributed changeset per health zone, so that the import is OSM-compliant and reversible.
  * **AC:** changeset tags present (`created_by`, `source`, `comment`, `campaign`); 50–200 features per changeset; whole-changeset revert available.

### Epic 4 — Community capacity & sustainability

*Missing Maps — confirmed lead.*

- [ ] **US4.1 — Surge and training.** As a local OSM / Missing Maps validator, I want training and surge coordination, so that I can sustain validation during and after the response.
  * **AC:** 20–30 Central Africa mappers briefed; surge capacity and timezone coverage arranged; promotion channels live.
- [ ] **US4.2 — Durable baseline.** As the DRC facility baseline owner (MoH / INSP), I want the community to maintain facilities after the response, so that the next emergency starts from a higher baseline.
  * **AC:** handover to OSM community documented; INSP focal point named for status updates; quarterly DHIS2 validation scheduled.

### Epic 5 — API delivery & dashboard integration - https://github.com/healthsites/healthsites/wiki/API

- [ ] **US5.1 — Real-time capacity layer.** As the INRB/UMIE dashboard team, I want new and updated facilities available via the healthsites.io API and via change feeds as soon as validation and publication are complete, so that the SEIR model reflects current capacity.
  * **AC:** facilities queryable via API; change feed emitted to INRB/UMIE; dashboard ingests on next build; facility-density layer and SEIR run updated.

---

## 4. Priority rationale & decision gates

- **Epic 1 is the gate.** Nothing publishes without signed ODbL authority from INSP, and without the OSM community's Import Review having run its course — together the single most important upstream dependency. Confirm which sources already carry open-data authority in their mandates before scaling.
- **Epics 2–3** are the operational core of each cycle.
- **Epic 4** is what makes it durable — Missing Maps sustainability is the difference between a one-off import and a permanent baseline.
- **Epic 5** is the proof point — live API consumption by the dashboard is the evidence base for the Standard Tier partnership and co-investment case.

> **Note:** this backlog is structured from the documented five-phase pipeline and confirmed partner roles; reconcile against the Concept Note v2.0 epic list before circulating externally.

---

## Appendix A — Pipeline process diagram

```
flowchart TD
    DS["Data sources<br/>WHO · INSP · INRB/UMIE · Health Cluster<br/><i>responder & field-collected facilities</i>"]

    subgraph REVIEW["One-time: OSM Import Review"]
        IR["Import Review post<br/>OSM Community Forum<br/>14-day consultation window"]
    end

    subgraph PIPE["healthsites.io import pipeline (per batch)"]
        P1["1 · Intake & clean<br/>any format (CSV / Excel / GeoJSON)<br/>deduplicate · classify: new / updates / conflicts"]
        GATE{"2 · Authorise (ODbL)<br/>open-data authority confirmed?"}
        HOLD["Hold — resolve licence with source"]
        P3["3 · Validate & conflate<br/>community review (OSM / Missing Maps)<br/>satellite imagery · existing OSM data<br/>extrinsic datasets · field ground-truthing"]
        CONF["Conflict resolution<br/>expert review"]
        P4["4 · Publish to OpenStreetMap<br/>one attributed changeset per health zone"]
    end

    API["healthsites.io API<br/>live after validation & publication"]
    DASH["BDBV2026 dashboard<br/>SEIR model · 519 health zones"]
    GRID3["GRID3 COD Health Facilities<br/>MoH master list"]
    RECON["Cross-validate & reconcile layers"]

    DS --> IR --> P1 --> GATE
    GATE -- "no" --> HOLD
    GATE -- "yes" --> P3
    P3 -- "conflicts" --> CONF --> P3
    P3 --> P4 --> API --> DASH
    GRID3 --> RECON
    P4 --> RECON
```