# Seed notes (from the max workspace, 2026-10-10)

- Spec: `SPEC.md` in this folder. Start there.
- Site: Wharfside marina, Monmouth Beach NJ. 25 ft aluminum/composite ramps (Meeco Sullivan), run east-west, pile-guided floats.
- NOAA 8531942 Long Branch Reach is a subordinate station: predicted hi/lo only, no observed water level. Range ~0.8-1.0 m. Ocean ref 8531991, Sandy Hook 8531680 (river lags ~2h18m).
- Prior art: US11371841B2 (ramp tilt tide gauge), lapsed for unpaid fees 2026-08-03; verify on USPTO before anything commercial.
- Decisions so far: tilt method (most robust); concealed install with a small solar panel on the south-facing aluminum side face; battery + solar, no dock power; no LoRa gear exists at the marina, so a gateway is needed; Tempest hub cannot be used as a LoRa receiver.
- Open: gateway/transport (raw LoRa vs LoRaWAN vs MeshCore), data sink (Home Assistant, signboard), mounting permission.
