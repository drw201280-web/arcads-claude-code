# Hero Car Finance — ad concepts

Video-ad concepts for Hero Car Finance (UK used-car finance, connected to Oakwood Motor Company), organised by placement and angle. Concepts here are production-ready briefs: each carries a hook, target segment, suggested Arcads model/format, a compliance-checked script, on-screen text, and CTA.

## Read first
1. Repo-root [`MASTER_CONTEXT.md`](../MASTER_CONTEXT.md) — brand voice, audience segments, and the **hard compliance rules**.
2. The Arcads skill: `.claude/skills/arcads-external-api/SKILL.md` — how to actually generate.

## Compliance is the first gate
Every script, caption, headline and thumbnail line must pass the pre-flight checklist in `MASTER_CONTEXT.md`. The five hard NOs:
1. No "guaranteed approval"  2. No "everyone accepted"  3. No "no credit checks"  4. Never imply acceptance is certain  5. No misleading price/affordability claims.
Always use possibility language ("we may be able to help", "finance options available", "subject to status").

## Folders
| Folder | Purpose |
|--------|---------|
| [`facebook/`](facebook/) | Facebook feed/Reels concepts (primary volume). |
| [`instagram/`](instagram/) | Instagram Reels/Stories adaptations. |
| [`retargeting/`](retargeting/) | Warm audiences — visited site / started an application. |
| [`ugc/`](ugc/) | UGC / selfie-style creator concepts (cross-placement). |
| [`reviews/`](reviews/) | Review / social-proof style concepts (illustrative, compliant). |
| [`vehicle-specific/`](vehicle-specific/) | Concepts built around a specific car type (family, work, budget). |

## Workflow
Brief (here) → confirm script + compliance → generate via Arcads (Seedance 2.0 UGC by default) → QA → deploy **paused** to Meta via `meta-ad-builder`, review, un-pause.
