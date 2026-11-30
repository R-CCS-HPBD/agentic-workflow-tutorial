# KRSO-1D v2 — the observatory's reference P-velocity model

> Tutorial material. The Kinki Regional Seismic Observatory (KRSO), its
> model, and every number in this file are **invented for the R4 + UMRS
> tutorial**. This page supplies observatory-specific facts for the RAG on/off
> comparison in Lab 1.4.

This page defines the KRSO-1D v2 layer model and rule RM-1 for selecting a
reference model.

## Layer definitions

| Layer | Top (km) | Bottom (km) | P velocity (km/s) |
|---|---|---|---|
| Upper crust | 0 | 18 | 5.9 |
| Lower crust | 18 | 28 | 6.7 |
| Uppermost mantle | 28 (Moho) | — | 7.9 |

The mid-crust boundary ("Conrad") is fixed at **18 km** and the **Moho at
28 km**. Station elevations are ignored and no station corrections are applied
in v2.

## Model selection (rule RM-1)

- Events and stations inside the KRSO network area (Kinki, Kii Channel,
  eastern Shikoku): **KRSO-1D v2**.
- Paths longer than 3° epicentral distance: the global model **ak135**.
- Never mix models within one residual report.

## Version history

- **v1 (2019)** had the Moho at 32 km and a mantle velocity of 8.0 km/s.
- **v2 (2025)** moved the Moho up to 28 km and lowered the mantle velocity to
  7.9 km/s after the review of Kii Channel events showed Pn arriving
  systematically early (see [03-event-review-notes.md](03-event-review-notes.md)).
