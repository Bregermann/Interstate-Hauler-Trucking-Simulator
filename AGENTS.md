# Interstate Hauler Codex Rules

## Truck Sports active requirements

For Truck Sports work, read `TRUCK_SPORTS_ACCEPTANCE_LEDGER.md` first. It is the permanent authority for the currently authorized sprint. Add new requests under permanent IDs, record implementation, automated evidence and human verification separately, and retain superseded requirements. Historical backlogs are archived in `Documentation/TruckSports/Archive/2026-10-20-LegacyBacklog`; do not automatically reopen them or import their reminders into active work.

## Vendor Asset First

Before writing custom functionality, audit relevant installed commercial assets and use the vendor solution wherever it provides the requested capability or a strong foundation.

Start from `Documentation/InterstateHauler/000_Vendor_Asset_First_Rule.md`.

Do not reinvent NWH vehicle physics, Unity-DirectInput/imDanoush wheel input, EasyRoads road authoring, UTS traffic, Compass Navigator Pro GPS presentation, Weather Maker weather visuals, Weatherade road accumulation visuals, Scene Streamer streaming, Pixel Crushers Save/Dialogue, Heat production UI, Vista terrain tooling, Spline Spawner roadside distribution, or DOTween presentation animation.

LWS owns Interstate-specific semantics, adapters, coordination, state, and genuinely missing behavior. Maintain one authority per responsibility and keep vendor dependencies behind LWS adapters.

Do not modify vendor source by default. Prefer public APIs, prefab variants, configuration, wrappers, adapters, and project-owned tooling.

Every major prompt final report must include:

- `VENDOR ASSETS AUDITED`
- `VENDOR ASSETS USED`
- `RELEVANT ASSETS NOT USED`
- `CUSTOM SYSTEMS CREATED`
- `VENDOR SOURCE MODIFIED`
- `DUPLICATE VENDOR FUNCTIONALITY CREATED`

## Luna Wolf Studios shared owned-asset intelligence (2026-11-19)

Before purchasing, planning, or importing vendor assets, consult `Docs/OwnedAssets/ConfirmedOwnership_2026-11-16.md` (confirmed additions and free Demonic Village) and `Docs/OwnedAssets/2026-11-19_Undergrounds_Acquisition_and_Sonity_Evaluation.md` (Undergrounds bundle and all seven individually claimed modules **confirmed owned**; Sonity Audio Middleware **confirmed purchased/owned**). The previously discussed Ultimate Cyber November Humble Bundle was **not purchased**. These documents are inventory/planning references, not instructions to change project priority or import packages; actual installations and compatibility require validation. Retain existing project-specific requirements and authoritative vendor systems.

**Ownership update 2026-11-19:** Sonity Audio Middleware (229857), Undergrounds 7-in-1 (320220), and all seven individually redeemed packages (311075, 317175, 318615, 317481, 143712, 175045, 304609) are **confirmed owned**. Refer to `Docs/OwnedAssets/2026-11-19_Undergrounds_Acquisition_and_Sonity_Evaluation.md` and `Docs/OwnedAssets/Confirmed_2026-11-19.json` for IDs, parent-child relationships and project fit. None is verified installed/imported. The Humble Ultimate Cyber November bundle remains **not purchased**. Ownership update does not change current development priorities.

**Timeflow ownership update (2026-11-20):** **Timeflow Animation System** (Axon Genesis, Unity Asset Store ID **247895**) is **confirmed purchased and owned**. Before authoring cutscenes, cinematic paths, trailer renders or custom animation-sequencing systems, consult `Docs/OwnedAssets/2026-11-20_Timeflow_Confirmed.md` and the updated `Docs/OwnedAssets/Confirmed_2026-11-19.json`. Evaluate selectively under existing priorities; **ownership does not mean imported, installed or tested**. Do not replace working Unity Timeline/Cinemachine/DOTween, actor animation, audio or project-specific systems without comparative validation.

**Perfect Culling ownership update (2026-11-21):** **Perfect Culling - Occlusion Culling System** (Unity Asset Store ID **193611**, by Koenigz) is **confirmed owned**. For culling/performance changes, consult `Docs/OwnedAssets/2026-11-21_PerfectCulling_Confirmed.md` and `Docs/OwnedAssets/Confirmed_2026-11-19.json` alongside Super Level Optimizer 2 and Unity-native URP GPU occlusion. Evaluate editor-baked visibility in suitable enclosed/static areas after profiling and in a safe duplicate scene; do not assume Unity 6 compatibility, installed status or FPS gains. Preserve streaming, dynamic objects, road/traffic/weather and project priorities. The Ultimate Cyber November Humble Bundle remains **not purchased**.

## Shared asset ownership — 2026-11-24

Read `Docs/OwnedAssets/Confirmed_2026-11-24.json` before purchasing assets, planning vendor-dependent systems or importing content. It records 48 additional owner-confirmed Unity Store listings from November 22–23. The persistent Luna Wolf Studios Library supplement `LunaWolf_ConfirmedOwned_2026-11-16_ADDENDUM.xlsx` now contains 121 records; the reported Unity account total is 2,178. These are cumulative ownership records, not proof of package installation, compatibility or approved implementation. Use exact name + publisher where package IDs are not verified. Preserve older manifests and all current project-specific priorities. Evaluate new collider, GOAP, cloud, pooling, controller and tweening tools against existing systems; prefer selective tested integration. Verify free/trial/community/lite edition contents, dependencies and licenses, and protect API credentials. The unpurchased Ultimate Cyber November Humble Bundle remains excluded.

## Polyquest Worlds ownership — 2026-11-26

**Polyquest Worlds Full Pack Vol.1** (POLYBOX, Unity Asset Store ID **74631**) is confirmed owned by Luna Wolf Studios. Consult `Docs/OwnedAssets/Confirmed_2026-11-26_Polyquest.json` and the shared owned-asset inventory before recommending or building replacement landscape assets. Strongest fit: Rowan of Bramblebrook's planned desert, mountains, coastal cliffs, floating islands and ruins; also Haberdashery ReBAHHstered and future stylized platformers. Evaluate selectively for other projects. Inspect the package and its listed dependency, test Unity/URP compatibility, collisions, materials and performance before integration. Preserve project-specific art direction, existing systems, storage restrictions and approved milestones. Ownership does not establish download/import status, runtime validation or authorization to implement new regions.

## Sand VFX ownership — 2026-12-03

**Sand VFX - URP** (Vefects, Unity Asset Store ID **265902**) is confirmed owned. Read `Docs/OwnedAssets/Confirmed_2026-12-03_SandVFX.json` before planning or purchasing desert, sand, footprint, impact or dust effects. Highest priority: Rowan's desert regions; selectively evaluate for Interstate, Truck Sports and other suitable Unity projects. Preserve existing weather, movement, rendering, optimization and project-specific requirements. Ownership is not proof of download, import, runtime validation or authorization to implement new work. ACP should record the exact ID in the owned baseline; do not treat this as a free acquisition or initiate downloads/imports without a separate task.

## VFX Ultra Bundle ownership — 2026-12-04

**VFX Ultra Bundle** (Vefects, Asset Store ID **257148**) is confirmed owned. Consult `Docs/OwnedAssets/Confirmed_2026-12-04_VFXUltraBundle.json` before purchasing or planning magic, fire, smoke, pickup, level-up or other stylized VFX. Important: 257148 is Built-in Render Pipeline only. The publisher offers the required render-pipeline version upon receipt of the purchase invoice at info@vefects.com. The corresponding URP listing (257146) is not yet confirmed owned; request the URP edition through the publisher before use. Do not repurchase, migrate project render pipelines, or import Built-in shaders into URP without appropriate conversion and testing. The eight included VFX groups are bundle content, not separate claimed product entitlements. ACP should reconcile 257148 and yesterday's separately owned Sand VFX - URP (265902) in the shared catalog. Ownership does not authorize new implementation, downloads or imports. Preserve existing priorities and visual styles.
