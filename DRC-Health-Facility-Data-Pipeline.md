# DRC Health Facility Data Pipeline

**Project overview, OSM import methods & priority backlog**

`healthsites.io` · `Kartoza`

> - **Project board:** <https://github.com/orgs/healthsites/projects/7/views/1>
> - **Issues (epics & user stories):** <https://github.com/healthsites/drc-ebola-2026/issues>
> - **healthsites.io API:** <https://github.com/healthsites/healthsites/wiki/API>
> - <https://healthsites.io/map?country=Democratic%20Republic%20of%20the%20Congo>
> - <https://data.humdata.org/organization/healthsites>
> - Get in contact if you have health facility data that you'd like to share to OSM - <https://healthsites.io/contact>

---

## Contents

- [1. The project in brief](#1-the-project-in-brief)
- [2. OSM import methods](#2-osm-import-methods)
  * [Import approach options](#import-approach-options)
  * [48-hour, five-phase workflow](#48-hour-five-phase-workflow)
  * [Validation methods](#validation-methods)
  * [Tagging & attribution schema](#tagging--attribution-schema)
  * [Conflict resolution](#conflict-resolution)
  * [Quality, licensing & handover](#quality-licensing--handover)
  * [Roles](#roles)
- [3. Priority epics](#3-priority-epics)
- [4. Priority rationale & decision gates](#4-priority-rationale--decision-gates)
- [Appendix A: Pipeline process diagram](#appendix-a--pipeline-process-diagram)

---

## 1. The project in brief

**The gap.** During the DRC Ebola Bundibugyo 2026 (**BDBV2026**) response, WHO and Health Cluster partners are identifying facilities (activated treatment centres, reactivated health posts, previously unregistered private facilities) that are not yet in OpenStreetMap. Because they are not in OSM, the healthsites.io API cannot serve them, so the BDBV2026 dashboard's facility-density layer (which feeds the SEIR model across **519 health zones**) understates real healthcare capacity in exactly the zones that matter.

<https://inrb-umie.github.io/BDBV2026-Epidemic_Dashboard/>

<https://github.com/INRB-UMIE/BDBV2026-Data/>

**What is proposed.** A managed pipeline that takes facility data from outbreak stakeholders (WHO, INSP, Health Cluster partners), publishes it to OpenStreetMap under ODbL, and makes it immediately available via the healthsites.io API for the dashboard to consume on its next build.

- **Initial focus:** Ituri Province and surrounding affected zones.
- **Target turnaround:** 48 hours from submission to API availability once the pipeline is running, an internal target, not an OSM Import Guidelines requirement; run continuously for the duration of the response.
- **Three data categories handled:** new facilities (import), updates to existing facilities (status, services, coordinates), and conflicts/duplicates (human review).
- **Sources and timing:** number and timing of data sources is not fixed: they may arrive concurrently or in sequence.

**What it enables.** A real-time, not stale, capacity layer for the SEIR model; every responder-identified facility becomes findable in shared infrastructure (also consumed by WHO AccessMod, UNICEF GigaSpatial, IOM DTM); and a durable DRC baseline that persists in OSM after the outbreak, so the next response starts higher.

**Reusability.** This pipeline is a general-purpose healthsites.io service, applicable to any African country deployment. This page documents its first deployment, for DRC.

---

## 2. OSM import methods

> Per the [OSM Import Guidelines](https://wiki.openstreetmap.org/wiki/Import/Guidelines), an import is a **merge** with existing OSM data: planned, documented, and consulted with the local community, not a bulk overwrite. The methods below follow that process only.

### Import approach options

| Option  | Approach                                                                                                                                                                       | Best for                                | Turnaround |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------- | ---------- |
| **A**   | **MapRoulette-assisted distributed validation.** Data split into MapRoulette task sets by health zone / facility type; the OSM community reviews, validates, and flags conflicts. | Multi-source validation | ~48–72h    |
| **B**   | **Direct bulk import with QA.** Centralised validation by the Technical lead and OSM Import Expert; single changeset per health zone.                                          | Data that is already high quality       | ~24–36h    |
| **C** ⭐ | **Hybrid (recommended default).** MapRoulette for facilities with conflicts or updates; direct import for high-confidence new facilities.                                      | Balancing speed and quality             | Mixed      |

### 48-hour, five-phase workflow

1. **Submission & consolidation** *(h0–4)*: receive from all sources (healthsites.io uploader template where possible), standardise to CSV, deduplicate (<100m), classify into new / updates / conflicts. *Owner: Data coordinator.*
2. **Authorisation & preparation** *(h2–8)*: ODbL authorisation letter signed by the source organisation providing that batch; MapRoulette tasks configured; team briefed. *Owner: Data coordinator.*

> 🚦 **Decision gate:** no publication without signed ODbL authority from the organisation sharing that data. Applies every time a new source joins.

3. **Validate & conflate** *(h8–36/40)*: OSM community review via MapRoulette, conflation against existing OSM data to avoid duplicates, supported by satellite/aerial imagery (Bing, Sentinel-2, Mapillary); extrinsic comparison where available (e.g. GRID3, WHO GHFD). Conflicts resolved by the OSM Import Expert. *Owner: OSM Import Expert.*
4. **OSM publishing** *(h36–46)*: one changeset per health zone (50–200 features), full attribution tags, final QA, submit to OSM API v0.6, verify in history. *Owner: Technical lead.*
5. **API ingestion & dashboard integration** *(h44–48)*: healthsites.io ETL detects changes via Overpass, refreshes API cache, emits change feed; downstream consumers (e.g. the BDBV2026 dashboard) ingest on next build. *Owner: Data coordinator.*

### Validation methods

| Method                                   | Purpose                                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------------------- |
| **Satellite / aerial imagery**           | Confirm location and footprint.                                                     |
| **Conflation against existing OSM data** | Merge with what is already mapped; prevent duplicates.                              |
| **Extrinsic data comparison**            | Cross-check against sources such as GRID3 and the WHO GHFD, where available.        |
| **Ground-truthing**                      | Local teams verify status, services, and coordinates on site, where available.      |
| **Community & expert review**            | OSM community consultation via MapRoulette, second-mapper sign-off, OSM Import Expert review for conflicts. |

### Tagging & attribution schema

Sources submit via the healthsites.io uploader template (HXL-tagged CSV/XLSX); full field list and OSM tag mapping is in the companion import template document. Core tags:

```
name
amenity / healthcare       = hospital, clinic, health_post, pharmacy, laboratory
operational_status         = operational | non_operational | reactivated | unknown
                             (never assumed)
addr:*, is_in_health_zone, is_in_health_area
healthcare:speciality
contact:phone               (institutional only)
```

**Provenance**

```
source        = [contributing organisations for this deployment]
created_by    = healthsites-io-import
```

**Changeset**

```
comment       = full attribution
campaign      = [programme/response code, if applicable]
import:uuid   = <uuid>
naming        = [COUNTRY]-[PROGRAMME]-FacilityData-[HealthZone]
```
> Reverts are **whole-changeset**.

### Conflict resolution

Triggered by coordinate divergence **>100m**, name/type mismatch, or status disagreement. The OSM Import Expert reviews against imagery and existing OSM data, makes the authoritative decision, logs it, and tags `conflict_resolved=yes`.

### Quality, licensing & handover

- ODbL compliance verified before any submission; authorisation from the organisation sharing the data, not a single blanket signer.
- PII and security-sensitive data excluded.
- ~10% aerial spot-check; MapRoulette tasks double-validated.
- **Post-import:** the OSM community maintains the data. Handover plan agreed with the OSM Import Expert at project close.

### Roles

| Role | Owner |
| --- | --- |
| Data coordinator | healthsites.io |
| Technical lead (MapRoulette, changesets) | Kartoza |
| OSM Import Expert (oversight, validation, conflict sign-off) | External specialist, to be confirmed |

*No other roles. Community review happens via public MapRoulette tasks and the Import Guidelines' own consultation step, not a coordinated volunteer partnership.*

---

## 3. Priority epics

Four epics, ordered by delivery priority. User stories for each are tracked as GitHub issues on the [project board](https://github.com/orgs/healthsites/projects/7/views/1) and in the [issues list](https://github.com/healthsites/drc-ebola-2026/issues), not duplicated here.

### Epic 1: Data intake & ODbL authorisation

*Gating epic, owns the licensing decision gate.* Low-friction submission from any source format, mapped to the standard schema; signed ODbL authorisation from the source organisation before any publication.

### Epic 2: Consolidation & conflict classification

Deduplication and classification of incoming data into new / updates / conflicts; authoritative conflict decisions by the OSM Import Expert, logged with rationale.

### Epic 3: OSM validation & publication

MapRoulette task sets structured by health zone and facility type for OSM community validation; one attributed, reversible changeset per health zone.

### Epic 4: API delivery & dashboard integration

New and updated facilities available via the healthsites.io API within 48 hours of publication, and via change feed, so downstream consumers (e.g. the BDBV2026 dashboard) reflect current capacity.

---

## 4. Priority rationale & decision gates

- **Epic 1 is the gate.** Nothing publishes without signed ODbL authority from the organisation sharing that data, the single most important upstream dependency, and it recurs every time a new source joins, not only at kick-off.
- **Epics 2–3** are the operational core of each cycle.
- **Epic 4** is the proof point: live API consumption by downstream consumers is the evidence base for the Standard Tier partnership and co-investment case.

---

## Appendix A: Pipeline process diagram

```
flowchart TD
    DS["Data sources<br/>WHO · INSP · INRB/UMIE · Health Cluster<br/><i>responder & field-collected facilities</i>"]

    subgraph PIPE["healthsites.io import pipeline"]
        P1["1 · Intake & clean<br/>any format (CSV / Excel / GeoJSON)<br/>deduplicate · classify: new / updates / conflicts"]
        GATE{"2 · Authorise (ODbL)<br/>open-data authority confirmed?"}
        HOLD["Hold: resolve licence with source"]
        P3["3 · Validate & conflate<br/>OSM community review (MapRoulette)<br/>satellite imagery · existing OSM data<br/>extrinsic comparison · field ground-truthing where available"]
        CONF["Conflict resolution<br/>OSM Import Expert review"]
        P4["4 · Publish to OpenStreetMap<br/>one attributed changeset per health zone"]
    end

    API["healthsites.io API<br/>live ~48h after submission"]
    DASH["Downstream consumers<br/>e.g. BDBV2026 dashboard · SEIR model"]

    DS --> P1 --> GATE
    GATE -- "no" --> HOLD
    GATE -- "yes" --> P3
    P3 -- "conflicts" --> CONF --> P3
    P3 --> P4 --> API --> DASH
```