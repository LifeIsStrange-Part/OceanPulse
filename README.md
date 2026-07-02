# OceanPulse — Marine Plastic Digital Twin (Pearl River Estuary / Greater Bay Area)

A self-contained, fully offline web demo of the **OceanPulse** platform: a digital
twin that traces land-based plastic pollution from source to sea and reconstructs
its life-cycle carbon footprint. Built for the China International College Students'
Innovation Competition roadshow (team ETH Zürich × Empa × Tsinghua).

**Live demo:** https://lifeisstrange-part.github.io/OceanPulse/

## What's inside

A single HTML file (`index.html`, ~1.2 MB, no network dependencies — ECharts and
fonts are inlined) with four coupled views driven by one shared model state:

- **Dashboard** — the land-source *input* side: WWTP outfalls, industrial ports,
  monitoring stations and fishing grounds across the Greater Bay Area, with
  regional plastic-input trends and an environmental risk assessment.
- **Ocean Model** — a mass-conserving **2-D advection–diffusion–fate solver** over
  the real Pearl River Estuary coastline (river jets + M2 tide + monsoon windage),
  with a live governance-priority ranking and a closing mass balance.
- **Carbon** — life-cycle GHG reconstruction (DMFA release → end-of-life split →
  emissions) surfacing the non-trivial plastic-vs-carbon trade-off across scenarios.
- **Method** — the governing equations, numerical scheme and parameter provenance.

## Science notes

- Conservative flux-form upwind advection (CFL-substepped) + explicit substepped
  diffusion + analytic reaction (settling / fragmentation / resuspension).
- Macro/micro plastic coupling via a mass-conserving fragmentation transfer term.
- Three scenarios (Baseline / Wet season / Control policy) drive every panel
  coherently — the ocean solver seed and the carbon inventory share one source term.

## Usage

Open `index.html` in any modern browser — no build step, no server, works offline.

---
*Coastline derived from public Guangdong / Hong Kong / Macau administrative
boundaries. Idealised but recognisable estuary geometry for demonstration.*
