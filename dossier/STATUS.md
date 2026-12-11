# Asset status — pelvis

Copyright (c) 2026 Timothy Charles Holborn. CC BY-NC-ND 4.0.

**Alleged state only. Do not claim more or less than this page.**

| Field | Value |
|---|---|
| id | `pelvis` |
| system | `skeletal` |
| sex | `common` |
| catalog_status | `working_cad` |
| alleged | **teaching_cut** |
| visual_gate | **FAIL** |
| master_vibe | `master/production/organs/pelvis.vibe` (15456 bytes) |
| working_dir | `working/pelvis/` |
| working_10d_bytes | 108864 |
| stills_present | true (named + cutaway) |
| teaching_cut | working/pelvis/  
  stamp `20261202-153603-034319-14440-4966e407`  
  HMC SHA-256 `63dad6b221b7bd94f12cfd87243d415543f524f21426b9b7900ea72b36e76b69` |
| named_parts | ilium, ischium, pubis, sacral interface, pelvic inlet (lumen on cut) |
| recipe | inlet torus loft; iliac alae as YZ lofts; pubic bar extrude; ischial descents; sacral XY plate; lumen on sagittal bisect fill_cap false. No hollow-shell union. compile_emf [6,6,6]. Catalog leaf only. |
| last_reviewed | 2026-12-02 |

## Welfare claim

Named iliac, ischial, pubic, sacral-interface, and inlet territories so fracture, childbirth, and SI pain have a basin a clinician can point at.

## Evidence

Independent supervisor R9, native stills only (producer alleged is not the ledger). Named front (`working/pelvis/front-view-assumed.png`): ochre iliac alae as bilateral paddles, plum sacral dome seated in the posterior of a teal inlet torus, sage pubic V inferior-anterior, terracotta ischial posts descending — not ochre/green/red stacked bowls; sacral interface and inlet are readable on this live camera. Named side (`working/pelvis/side-view-assumed.png`): ochre ala, plum sacral posterior, teal ring, green pubis anterior, red ischium inferior-posterior. Named three-quarter (`working/pelvis/three-quarter-view-assumed.png`): the same five territories around the ring. Cutaway front (`working/pelvis/preview-cutaway/front-view-assumed.png`): right-half slab; named colours remain; lumen is only a thin teal wedge on this camera. Cutaway side and three-quarter (`working/pelvis/preview-cutaway/side-view-assumed.png`, `three-quarter-view-assumed.png`): sagittal face open with a large teal true-pelvis lumen; plum sacral posterior, teal inlet remnants, ochre/green/red named parts. Schematic ring, not a wall-grown basin. Not sex-specific. Not obstetric diameters. Not pathology-grade. Not promoted. Visual gate **FAIL**. Supervisor grades from stills.

## Blockers

- Visual gate is FAIL until a clinician can teach fracture and inlet overlays from the cut.
- Do not promote to distribution.
- QualiaPortal `load_emf` remount hang is a kernel issue; do not coarsen CAD for it.

## Next delta

Wall-grown basin / obstetric diameters later. Keep the teal true-pelvis lumen on the sagittal cut.

## History

- 2026-12-02 — Independent supervisor R9 **teaching_cut**. Named front/side/3Q: ochre iliac alae, plum sacral dome, teal inlet ring, sage pubic V, terracotta ischial descents — inlet and sacral readable on live named cameras. Cutaway side/3Q: teal true-pelvis lumen on the sagittal face. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R9-PELVIS torus-inlet retry. First closed-path extrude E701. Torus loft retry EXIT=0. stamp `20261202-153603-034319-14440-4966e407`. HMC SHA-256 `63dad6b221b7bd94f12cfd87243d415543f524f21426b9b7900ea72b36e76b69`. Working `.10d` 108864 bytes.
- 2026-12-02 — Independent supervisor **downgraded** to **named_block_in**. Closed stacked hats; no iliac alae, obturator gaps, sacral triangle, or inlet brim. Visual gate **FAIL**. Not promoted.
- 2026-12-02 — WP-R5-PELVIS: outer minus cavity, named ilium/ischium/pubis/sacral-interface/inlet, lumen on sagittal cut. Alleged **teaching_cut**. Visual gate **FAIL**. EXIT=0. stamp `20261202-140801-265423-4624-c13d581a`. Working `.10d` 97664 bytes.
- 2026-12-02 — Status log created. Alleged **block_in**. Visual gate **unreviewed**. Source vibe 4631 bytes. Working `.10d` 12288 bytes.
