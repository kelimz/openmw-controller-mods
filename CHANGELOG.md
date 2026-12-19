# Changes

## Indoor Shadow Occlusion 0.3.1 experimental

- Extend the filter to exterior gates, walkways and sky interiors. Keep the original launcher entry.
- Track each actor’s feet every frame. A guard entering view or changing levels gets an immediate height limit while the next floor measurement is pending.
- Drop stale slope estimates after a missed floor check. Preserve shadows on the actor’s own walkway and keep building and terrain shadows behind a filtered actor.
- Add a separate OpenMW-DS 1.5.0 source package with a launcher switch, engine and shader patches, build instructions and tests. The Android package requires a custom build. Hardware testing is pending.
- Keep the [previous 0.2.1 Linux package](Indoor-Shadow-Occlusion-0.2.1-experimental.zip) available. Controller Comfort and Quick Menu Names are unchanged.

### SHA-256

```text
cff8c4eea14266329feafdb5b9e9b741c8d79f77319e3b2d0ab666b1fbdba39f  Indoor-Shadow-Occlusion-0.3.1-experimental.zip
011b4aec74b668969f9f2832c7b7bcd841f5873f9d33336a67a212c203d2ca0b  OpenMW-DS-Shadow-Occlusion-0.3.1-source.zip
```

## Controller Comfort 1.1.7
- Keep the cursor visible for repeated controller A clicks on barter price +/-.
- Includes 1.1.6: keep full D-pad-selected dialogue topics visible, including wrapped labels.
- Includes 1.1.5: remember Map through the native opening-page pass; remove the earlier delayed page switch that could flash Inventory.
- Existing time-based map zoom, scroll rollback and deliberate inventory selection fixes remain.

## Indoor Shadow Occlusion 0.2.1-experimental
- Keep native indoor actor shadows while filtering projections beyond intervening static surfaces.
- Supporting-floor planes exclude upper-floor shadows from lower floors, including open balconies.
- Synchronize blocker projection after OpenMW finalizes the shadow camera; fixes a nearby NPC shadow disappearing with camera movement.
- Linux x86-64 OpenMW Flatpak 0.51.0 f4bec41444 / OSG ABI 162 only; two shadow maps and outdoor object shadows required.

## Quick Menu Names 1.1.1 — unchanged
- Names for quick slots and A Use / X Assign / B Cancel controls.
- Private ABI item-name reader remains restricted to its documented executable build ID.

AI-generated and experimental. Source, build instructions and GPL-3.0-only license included in each ZIP. Limited local validation; see individual README files.
