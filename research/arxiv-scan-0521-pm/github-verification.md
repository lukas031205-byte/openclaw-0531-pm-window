# GitHub Verification Results — 0520-AM Conditional Papers (UPDATED)
**Domain direct + Kernel subagent verification**
**Date:** 2026-05-21 16:15 GMT+8

---

## SUMMARY TABLE

| Paper | arXiv ID | GitHub | Stars | Verdict |
|-------|---------|--------|-------|---------|
| DMPO | 2605.19461 | OliverLeeXZ/DMPO | 0 | ✅ **CONFIRMED** — ICML 2026 Spotlight, code confirmed via paper HTML |
| SceneCode | 2605.19587 | wangpuyi/SceneCode | 7 | ✅ **CONFIRMED** — real code with structure |
| SphericalDreamer | ICML 2026 | sphericaldreamer/sphericaldreamer.github.io | 0 | ℹ️ **PROJECT ONLY** — "Code (coming soon)" from project page |
| CogOmniControl | 2605.19995 (not 2605.20140!) | um-lab/CogOmniControl | 0 | ℹ️ **PROJECT ONLY** — only README/index.html, no code yet |
| POW3R | 2605.20164 | ❌ **WRONG REPO** naver/pow3r = CVPR 2025 3D reconstruction | — | ❌ **NO CODE** — Policy-Aware Rubric Rewards paper not published |
| PTRM | 2605.19943 | ❌ **WRONG REPO** SamsungSAILMontreal/TinyRecursiveModels = base TRM (6509⭐, archived) | — | ❌ **NO CODE** — PTRM-specific code not found |
| GeoX | 2605.20006 | ❌ Ireliya/TerraLogic (21⭐) = unrelated GeoX | — | ❌ **NO CODE** |
| StableGrad | 2605.19856 | ❌ Not found | — | ❌ **NO CODE** |
| PStar | 2605.19663 | ❌ Not found | — | ❌ **NO CODE** |

---

## KEY CORRECTIONS from Kernel subagent

### CogOmniControl arXiv ID fix
- ❌ 2605.20140 was a cancer invasion paper ("A prognostic model for cancer invasion")
- ✅ Correct ID: **2605.19995** — CogOmniControl: Reasoning-Driven Controllable Video Generation
- GitHub: um-lab/CogOmniControl — 0 stars, project page only, no code files

### POW3R — Wrong repo
- naver/pow3r (227⭐) = "Pow3R: Empowering Unconstrained 3D Reconstruction" (CVPR 2025, arXiv 2503.17316)
- The Policy-Aware Rubric Rewards paper (2605.20164) has NO GitHub

### PTRM — Wrong repo
- SamsungSAILMontreal/TinyRecursiveModels (6509⭐) = base TRM ("Less is More", arXiv 2510.04871)
- PTRM paper (2605.19943, Probabilistic TRM) has NO separate GitHub
- Base TRM repo is archived (maintainers cite "limited capacity")

### DMPO — Confirmed from paper HTML
- Paper footer explicitly states: "Code is at: https://github.com/OliverLeeXZ/DMPO"
- OliverLeeXZ/DMPO exists with README confirmed, code released

---

## Final Standout List Update (0521-PM window)

### ✅ New Confirmed (this window)
- **DMPO** (2605.19461, ICML 2026 Spotlight, 0⭐ but confirmed code) — mode collapse prevention via forward KL
- **SceneCode** (2605.19587, 7⭐) — program indoor scenes from natural language

### ℹ️ Project Pages Only (not countable as confirmed GitHub)
- SphericalDreamer (ICML 2026) — "Code (coming soon)"
- CogOmniControl (2605.19995) — only project page

### ❌ No GitHub (excluded from standout list)
- POW3R, PTRM, GeoX, StableGrad, PStar

---

## Total 60-day Standout Count
- **Confirmed GitHub (code released):** ~28 papers
- **Conditional (project page no code):** 2 papers (SphericalDreamer, CogOmniControl)
- **Note:** DMPO at 0⭐ but confirmed code from paper itself — included as confirmed