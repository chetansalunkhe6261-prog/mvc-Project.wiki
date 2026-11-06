

## Purpose and scope

`UtilChngShpmtLeg04` is the primary **MODIFY Non-SSM** engine. It owns `CHNG_LOGIC_PARM` values `2`, `3` and `4` — the three reasons WebMethods (`chngActionRoutineLegacyMSG` → `utilChngShpmtLeg04`) distinguished a shipment change: shipping-mode flip, shipment taken off the load, and a normal field update. For every `CHNG_LOGIC_PARM`/`LOAD_STAT` combination it owns, it decides which BYDM REST operations to call and in what order, then almost always ends by delegating the actual "re-rate / re-plan / re-appointment" work to the shared utility `UtilShpmtChngLoadRateAsync` (the Azure equivalent of `utilShpmtChngLoadRate` → `utilShpmtOrdUpdateSetAptTSP` → `processShipmentOrderUpdate`).

`UtilChngShpmtLeg04` is one of five sibling Azure Functions generated out of the same original WebMethods `utilChngShpmtLeg04` flow-split: **Leg05** (dedicated/default carrier split, `CHNG_LOGIC_PARM` 5/6/8/9), **Leg06** (equipment/commodity-driven PARM 6/9 variants), **Leg10** (PARM 10, rate‑fail‑then‑tender‑cancel‑then‑rate‑again), and **LegTrip** (TRIP_FLG=Y, PARM T1–T5). All five share this same `UtilChngShpmtLegDependencies` class for every SQL read and every BYDM/SOAP call — the SQL query matrix and BY REST API matrix below are therefore the shared backbone for all of MODIFY Non-SSM, not just Leg04, but the branch logic and tables in this page describe **Leg04 only**, per scope. Leg05/06/10/Trip are not expanded here.

This page documents the supplied `BYChangesWithProdFixes` snapshot (the repo with the three 2026-10-09 production fixes already applied). Source was reviewed statically; deployment configuration and live SQL/BYDM behavior were not verified against a running environment. This page covers the **Function App only** — routing/orchestration upstream of the HTTP trigger (Logic App or message flow) is out of scope and is documented separately by that team.

## Entry point and call flow

```mermaid
flowchart TD
    A["POST legacy/UtilChngShpmtLeg04"] --> B["Read body, parse JSON<br/>CommonUtils.ConvertUtilChngShpmtLegJsonToUtilChngShpmtLegInput"]
    B --> C{"CHNG_LOGIC_PARM blank<br/>after normalization?"}
    C -- yes --> D["LogWarning INPUT_INVALID<br/>(continues anyway)"]
    C -- no --> E["_service.ExecuteAsync<br/>UtilChngShpmtLeg04Service"]
    D --> E
    E --> F["ExecuteCoreAsync"]
    F --> G{"LOAD_STAT ==<br/>'NONE-BLANK' sentinel?"}
    G -- yes --> H["UtilShpmtChngLoadRateAsync<br/>(skip PARM/LOAD_STAT branching)"]
    G -- no --> I{"CHNG_LOGIC_PARM"}
    I -- "2" --> J["HandleChangeLogic2Async<br/>(mode-change gate first)"]
    I -- "3" --> K["HandleChangeLogic3Async"]
    I -- "4" --> L["HandleChangeLogic4Async"]
    I -- other --> M["Fail: Unsupported CHNG_LOGIC_PARM"]
    J --> N["LOAD_STAT switch<br/>300 / 305 / 310 / 315 / 320"]
    K --> O["LOAD_STAT switch<br/>300 / 305 / 310 / 315 / 320"]
    L --> P["LOAD_STAT switch<br/>300 / 305 / 310 / 315 / 320"]
    N --> Q["UtilChngShpmtLegDependencies<br/>BYDM REST + SOAP-bridge + SQL"]
    O --> Q
    P --> Q
    H --> Q
    Q --> R["UtilChngShpmtLegResponse<br/>COMPLETESTAT_FLAG true/false"]
    R --> S["HTTP 200 (almost always)"]
    M --> R
```

| Layer | File / responsibility |
|---|---|
| HTTP facade | `UtilChngShpmtLeg04.cs:36` (`RunAsync`) — body read, JSON parse, input normalization call, diagnostic logging, response shaping. |
| Input normalization | `UtilChngShpmtLegModels.cs:217` (`CommonUtils.ConvertUtilChngShpmtLegJsonToUtilChngShpmtLegInput`) — maps the raw JSON into the typed `UtilChngShpmtLegInput`, builds the `ExtensionData` "backpack" via `BuildUtilChngShpmtLegExtensionData` (`:492`). |
| Business engine | `UtilChngShpmtLeg04Service.cs:48` (`ExecuteAsync`) wrapping `:90` (`ExecuteCoreAsync`) — NONE-BLANK shortcut, `CHNG_LOGIC_PARM` dispatch, nested `LOAD_STAT` branches. |
| Shared SQL + BYDM/SOAP bridge | `UtilChngShpmtLegDependencies.cs:26` — every SQL read, every BYDM REST POST, and every still-SOAP call used by Leg04 (and by its four siblings) lives here. |
| Dependency injection | `Program.cs:327` (`AddScoped<IUtilChngShpmtLeg04Service, UtilChngShpmtLeg04Service>`) and `Program.cs:333` (`AddHttpClient<IUtilChngShpmtLegDependencies, UtilChngShpmtLegDependencies>`) — same pattern as the ADD engine: router scoped, engine/bridge given its own `HttpClient`. |

The facade is thin. It reads the whole body, parses it as a JSON object, and hands the **entire root object** to `CommonUtils.ConvertUtilChngShpmtLegJsonToUtilChngShpmtLegInput` (`:53-54`) — there is no `addActionRoutineLegacyMSGInput`-style wrapper detection beyond `HasUtilChngShpmtLegInputWrapper` (`:402` in the models file), which is only used for a diagnostic log field, not for branching. `CHNG_LOGIC_PARM`, `CHNG_LOGIC_TSP_PARM`, `POOL_CHNG_LOGIC_PARM` and `HubFlg` are read directly off the root (`UtilChngShpmtLegModels.cs:233-236`); `CHNG_FIELD_FLGS`, `CHNG_OLDNEW_FLDS` and `ShpmtChckOutput_Results` are read from their own nested objects on the root (`:222-224`).

## Conditions controlling the flow

| Condition | Meaning / behavior |
|---|---|
| `CHNG_LOGIC_PARM` blank after normalization (`Leg04.cs:85-91`) | Logs a warning (`INPUT_INVALID`) listing the root JSON keys, but does **not** stop the request — it still reaches `ExecuteAsync` and will fail later inside `ExecuteCoreAsync`'s `switch` default arm. |
| `LOAD_STAT` == `"NONE-BLANK"` (`Leg04Service.cs:98`, sentinel check `:477-478`) | Skips all `CHNG_LOGIC_PARM`/`LOAD_STAT` branching entirely and calls `UtilShpmtChngLoadRateAsync` directly. This is a literal string sentinel (`"NONE-BLANK"`), not a general blank/empty check — a genuinely blank `LOAD_STAT` does **not** trigger this path. |
| `CHNG_LOGIC_PARM` switch (`Leg04Service.cs:103-109`) | `"2"` → `HandleChangeLogic2Async`; `"3"` → `HandleChangeLogic3Async`; `"4"` → `HandleChangeLogic4Async`; anything else → `Fail("Unsupported CHNG_LOGIC_PARM '...'")`. |
| PARM=2 shipping-mode gate (`:124-134`) | Only proceeds past this gate when the mode actually flipped between blank (`" "`) and `"P"` in either direction (`OLD=" " / NEW="P"` or `OLD="P" / NEW=" "`). Any other OLD/NEW combination returns success immediately with no further action — this is the one PARM value that can be a complete no-op by design. |
| PARM=2 `LOAD_STAT` switch (`:139-147`) | `300` → `HandleLogic2Load300Async`; `305`/`315` → `UtilRmLegsChngModReatachAsync` directly, gated through `RequireCompleteAsync`; `310` → `HandleLogic2Load310Async`; `320` → `HandleLogic2Load320Async`; any other value → plain success, no action. |
| LOAD_STAT=300, `SYSTEM_PLAN_ID` == `"NONE-BLANK"` (`:154-159`) | Takes the "Path B" shortcut straight into `UtilShipModChngOpnPlan300Async` and skips the leg-by-leg remove/retrieve/rate/recreate/reassign sequence below it entirely. |
| PARM=3 `LOAD_STAT` switch (`:232-290`) | `300`: `processLoadCancel` when `SYSTEM_PLAN_ID` is `NONE-BLANK`, otherwise `processShipmentRemove`, then rate. `305`/`315`: `processLoadCancel` then rate (same code path for both). `310`: `utilShpmtUpdLoadSuspendTndrCancel` → `processLoadCancel` → rate. `320`: appointment-back → `processTenderCancel` → `processLoadCancel` (rate only runs if the cancel succeeds). |
| PARM=4 `LOAD_STAT` switch (`:299-356`) | `300`: rate only. `305`: rate if `CHNG_FIELD_FLGS.DEST_WSLR_YN` is `Y`, otherwise `utilChngRetToOpnRateLogic`. `310`: `utilChngShpmtLogic01`, **result now gated** (see fix below). `315`: `utilChngRetToOpnRateLogic`. `320`: `processLoadUpdate` → appointment-back → `processTenderCancel` → `processLoadReturnToOpen` → rate with a temporary `LOGIC_PARAM="7"`. |
| `[LOGIC01_GATE_20261009]` fix (`:317-327`) | Before the fix, the `ServiceResult` returned by `UtilChngShpmtLogic01Async` was discarded, so a failure anywhere inside it (`processLoadReturnToOpen`, `utilShpmtChngLoadRate`, `utilShpmtOrdUpdateSetAptTSP`) still reported `Result=SUCCESS` at the Leg04 END log line. Observed 2026-10-09 08:45 on shipments **115344838 / 23764952**. The fix gates on `IsSuccess` like every other branch in the file. |
| `LOGIC_PARAM` resolution inside `UtilShpmtChngLoadRateAsync` (`Dependencies.cs:816`) | Defaults to `"1"` via `ResolveLogicParam`, but every caller above temporarily overrides it with `WithTemporaryLogicParamAsync` before calling in (e.g. PARM=4/LOAD_STAT=320 sets `"7"` at `:349`). The override is restored (or removed) in a `finally` block (`:421-431`) so it never leaks into a sibling call. |
| `POOL_CHNG_LOGIC_PARM` = `Y` (`Dependencies.cs:797-811`) | Before the normal appointment/rate tail, loops every pooled shipment leg on the load (`GetPoolShpmtLegs4UpdLoopAsync`) and runs `processShipmentOrderRetrieve` + the shipment-order-update/appointment-TSP step for each one. |
| v9 appointment no-op short-circuit (`Dependencies.cs:818-832`) | When the temporary `LOGIC_PARAM` is `"7"` **and** `utilShpmtOrdUpdateSetAptTSP` reported an appointment no-op (BY error 47272, dock-managed appointment, converted to a no-op success), the LOGIC_PARAM=7 tail (`processLoadUnSuspend` / `processLoadRate` / `processLoadUpdate`) is skipped entirely and the no-op result is returned as-is. |

## SQL query call matrix

Every query below is implemented directly against **SQL Server**, not Oracle — the hybrid repository's Oracle fallback (`_fallback`) is not used by any query Leg04 reaches. All reads go through either `IShpmtCreateAssignLoadRateRepository` (`_repo`, backed by `HybridShpmtCreateAssignLoadRateRepository.cs`) or `IModifyShpmtLegacyDbRepository` (`_modifyRepo`, backed by `SqlServerModifyShpmtLegacyDbRepository.cs`). These are call sites, not query declarations.

| Query | Service call line(s) | Trigger / enclosing business condition | Query implementation |
|---|---|---|---|
| `getAllI2ShpmtLegsforaLoadID` | `Leg04Service.cs:161`, `Dependencies.cs:120-121` | PARM=2/LOAD_STAT=300, SYSTEM_PLAN_ID not NONE-BLANK ("Path A"). | `HybridShpmtCreateAssignLoadRateRepository.cs:424` |
| `getloaddescmakeupfldshipid` | `Leg04Service.cs:181`, `Dependencies.cs:175-176` | Same branch, after the leg loop, to pull `URGT_FLD`/`SDB_FLG` for the load description. | `HybridShpmtCreateAssignLoadRateRepository.cs:381` |
| `getI2LoadRateStatusGood_Bad` | `Dependencies.cs:384,397` (dead under current callers — see caveats), `Dependencies.cs:1019,1034,1116,1199` | Reached from `utilChngRetToOpnRateLogic` (PARM=4/305‑non‑DEST‑WSLR and /315), from `utilChngShpmtLogic01` (PARM=4/310), and from the PARM=6 recovery helper inside the shared rate utility. | `SqlServerModifyShpmtLegacyDbRepository.cs:54` |
| `getStopID` | `Dependencies.cs:544` | `processStopAppointment`, reached only through the shared rate utility's PARM 1-10/T1-T5 switch when a caller needs a stop appointment. | `HybridShpmtCreateAssignLoadRateRepository.cs:213` |
| `getLoadApt4OverRideBusHrs` | `Dependencies.cs:547` | Same call, immediately after `getStopID`, to resolve `DEST_APT_FRM_DTT`/`DEST_APT_TO_DTT`/`DEST_APT_ATHY_NUM`. | `SqlServerModifyShpmtLegacyDbRepository.cs:134` |
| `getTimestampReferenceNbrs` | `Dependencies.cs:607-608` | Exposed on the interface; not reached by any Leg04 branch directly (see caveats — table swap note). | `HybridShpmtCreateAssignLoadRateRepository.cs:342` |
| `getEqmtType4Load` | `Dependencies.cs:626-627`, also via `ResolveNoCarrierEquipmentTypeAsync` (`:1212`) | LOGIC_PARAM=3 inside the shared rate utility (no-carrier path): resolves the equipment type to send when carrier is blanked. | `HybridShpmtCreateAssignLoadRateRepository.cs:459` |
| `getAptNumber` | `Dependencies.cs:635-636` | Exposed on the interface for the appointment-hour-override utility; not reached by any Leg04 branch directly. | `HybridShpmtCreateAssignLoadRateRepository.cs:442` |
| `getChkYNTSPBetweenMinMax` | `Dependencies.cs:641-651` | Change-log support query; not called from any Leg04 branch described above (available to the shared insert-log utility). | `SqlServerModifyShpmtLegacyDbRepository.cs:94` |
| `getPoolShpmtLegs4UpdLoop` | `Dependencies.cs:799` | `POOL_CHNG_LOGIC_PARM = Y` branch inside `ExecuteNonSsmShpmtChngLoadRateAsync`. | `HybridShpmtCreateAssignLoadRateRepository.cs:362` |
| `getI2TripRateStatusGood_Bad` | `Dependencies.cs:702-703, 925` | LOGIC_PARAM=T3/T4/T5 only — Trip-flagged shipments, out of Leg04's own `CHNG_LOGIC_PARM` scope but reachable through the shared rate utility if a Leg04 caller ever sets a `T*` LOGIC_PARAM (none currently do). | `HybridShpmtCreateAssignLoadRateRepository.cs:408` |

### Database execution example: `getLoadApt4OverRideBusHrs`

```csharp
// UtilChngShpmtLegDependencies.cs:547
var aptRows = await _modifyRepo.GetLoadApt4OverRideBusHrsRowsAsync(loadId, cancellationToken);
var apt = aptRows.FirstOrDefault();

var fromDtt = FormatBydmAppointmentTimestamp(apt?["DEST_APT_FRM_DTT"]?.ToString());
var toDtt = FormatBydmAppointmentTimestamp(apt?["DEST_APT_TO_DTT"]?.ToString());
```

`SqlServerModifyShpmtLegacyDbRepository.cs:134` runs this query natively against SQL Server — no Oracle fallback. Oracle's comma-joins became explicit `JOIN`s and `TO_CHAR` became `FORMAT`, but the join shape, column order and the `ORDER BY B.MRGE_CSLD_SEQ_NUM` are preserved exactly, because the caller reads the result positionally by column name (`SHPMT_ID`, `ORIG_*` ×4, `DEST_*` ×4).

### What the SQL returns and why

| Query | Main tables | Result / business use |
|---|---|---|
| `getAllI2ShpmtLegsforaLoadID` | `LD_LEG_DETL_T` | `LD_LEG_DETL_ID`, `SHPM_ID`, `SHPM_NUM`, `SHPM_DESC` per leg on the load, ordered by `MRGE_CSLD_SEQ_NUM DESC`; drives the remove/retrieve/rate loop and the later reassign loop in `HandleLogic2Load300Async`. |
| `getloaddescmakeupfldshipid` | `LD_LEG_DETL_T` + `SHPM_RFRC_NUM_T` | `URGT_YN`, `SAME_DAY_BUD`, `Draught` reference flags for the load-description rebuild. |
| `getI2LoadRateStatusGood_Bad` | `LD_LEG_T` | `RATG_VLID_YN` (`ISSUE_NOT_FOUND` when null) → `LOAD_RATE_GOODBAD_FLG`; the single "is the current rate good?" gate that decides rate-retry vs. set-plan across almost every PARM/LOGIC_PARAM branch. |
| `getStopID` + `getLoadApt4OverRideBusHrs` | `STOP_T` / `LD_LEG_DETL_T` + `APT_T` ×2 | Stop id plus origin/destination appointment window and authority number — supplies the mandatory `appointmentFromDateTime`/`appointmentToDateTime` fields `processStopAppointment` needs (see BYDM caveats in the ADD-side equivalent: this mapping is **mandatory**, not optional). |
| `getEqmtType4Load` | `LD_LEG_T` | Current `EQMT_TYP` for the load; combined with `CDTY_CD` to pick `DTCC`/`RTCC` when the carrier is blanked (LOGIC_PARAM=3). |
| `getPoolShpmtLegs4UpdLoop` | `LD_LEG_DETL_T` | Every leg id/shipment id/description/number on the load, ordered by `SHPM_ID`, for the pooled-shipment update loop. |

All of the queries above are native SQL Server implementations (no Oracle involved for Leg04's reachable set); the Hybrid repository's Oracle `_fallback` is reserved for members Leg04 does not call (e.g. `GetEdiSlipSeatFlagAsync`, `TestProfitAsync`, `GetDateDiffAsync`).

## BY REST API call matrix

Most Leg04 branches never call BYDM directly — they call into the shared `UtilShpmtChngLoadRateAsync` (`UtilShpmtChngLoadRateAsync` → `ExecuteNonSsmShpmtChngLoadRateAsync`, `Dependencies.cs:790`), which is where almost every BYDM/SOAP call in this table actually fires. The matrix below lists every operation Leg04 can reach, whether directly or through that shared utility.

| Business/API operation | Trigger / condition | Business call / dispatcher | Actual helper / HTTP location | URL setting |
|---|---|---|---|---|
| `processShipmentLegRemove` | PARM=2/LOAD_STAT=300 Path A leg loop; also inside `UtilRmLegsChngModReatachAsync`. | `Leg04Service.cs:167` | `Dependencies.cs:131-149`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` (default route) |
| `processShipmentOrderRetrieve` | Same leg loop, immediately after remove; also the pooled-shipment loop. | `Leg04Service.cs:172` | `Dependencies.cs:155-173`; `PostBydmAsync` | `TMS_ADVANCED_QUERY_URL` |
| `processLoadCreate` | PARM=2/LOAD_STAT=300 Path A, after the leg loop. | `Leg04Service.cs:189` | `Dependencies.cs:193-229`; `PostBydmAsync` | `TMS_PREBUILT_LOADS_URL` |
| `processAssignToLoad` | Same branch, reassign loop after `processLoadCreate`. | `Leg04Service.cs:196` | `Dependencies.cs:237-259`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` |
| `utilShpmtUpdLoadSuspendTndrCancel` | PARM=2/LOAD_STAT=310; PARM=3/LOAD_STAT=310; `utilChngShpmtLogic01`'s tender-cancel-before-return-open step. | `Leg04Service.cs:206`, `:264` | `Dependencies.cs:264-268` → `IShpmtUpdLoadSuspendTndrCancelService`; internally via `II2SoapAdapter` | `TMS_TRANSPORT_LOAD_UPDATES_URL` family (inside the service) |
| `utilSetShpmtAptBackLegacy` | PARM=2/LOAD_STAT=320; PARM=3/LOAD_STAT=320; PARM=4/LOAD_STAT=320. | `Leg04Service.cs:219`, `:278`, `:335` | `Dependencies.cs:270-274` → `ISetShpmtAptBackLegacyService` | via that service |
| `processTenderCancel` | PARM=2/LOAD_STAT=320; PARM=3/LOAD_STAT=320; PARM=4/LOAD_STAT=320. | `Leg04Service.cs:220`, `:279`, `:336` | `Dependencies.cs:278-284`; `II2SoapAdapter.ProcessTenderCancelAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` (`I2SoapAdapter.cs:340`) |
| `processLoadCancel` | PARM=3/LOAD_STAT 300 (SYSTEM_PLAN_ID NONE-BLANK)/305/315/310/320. | `Leg04Service.cs:240`, `:255`, `:269`, `:284` | `Dependencies.cs:289-304`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` |
| `processShipmentRemove` (→ `RemoveFromPlannedLoad`) | PARM=3/LOAD_STAT=300, SYSTEM_PLAN_ID not NONE-BLANK. | `Leg04Service.cs:245` | `Dependencies.cs:315-352`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` |
| `processLoadUpdate` | PARM=4/LOAD_STAT=320 (first step); also inside `UtilRmLegsChngModReatachAsync` and `utilChngShpmtLogic01`. | `Leg04Service.cs:334` | `Dependencies.cs:364-368`; `II2SoapAdapter.ProcessLoadUpdateAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` (`I2SoapAdapter.cs:288`) |
| `processLoadReturnToOpen` | PARM=4/LOAD_STAT=320 (after tender cancel); also inside `utilChngRetToOpnRateLogic` and `utilChngShpmtLogic01`. | `Leg04Service.cs:341` | `Dependencies.cs:378-399`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` |
| `processLoadRate` | LOGIC_PARAM 2/4/5/6/8/9/10, and the no-carrier/LOGIC_PARAM=3/7 variants, inside the shared rate utility. | `Dependencies.cs:847,863,871,886,893,900,908` | `Dependencies.cs:449-463` (plain), `:1242-1274` (no-carrier/with-carrier/logic-7 variants); `II2SoapAdapter.ProcessLoadRateAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` (`I2SoapAdapter.cs:265`) |
| `processStopAppointment` | Reached only if a caller routes into it through the shared utility's stop-appointment path (`ProcessStopAppointmentAsync`). | `Dependencies.cs:540` | `Dependencies.cs:540-592`; `PostBydmAsync` | `TMS_TRANSPORT_LOAD_STOP_UPDATES_URL` |
| `processLoadUnSuspend` | First step of LOGIC_PARAM 2/3/4/5/6/7/8/9/10 inside the shared rate utility. | `Dependencies.cs:846,856,862,870,878,892` | `Dependencies.cs:510-514`; `II2SoapAdapter.ProcessLoadUnSuspendAsync` | `TMS_TRANSPORT_LOAD_UPDATES_URL` (`I2SoapAdapter.cs:363`) |
| `utilLoadUpdateSetPlan` | After a good rate under LOGIC_PARAM 2/5 (via the APT-override recovery helper) and after the LOGIC_PARAM 1-10 "good/bad" checks; also `utilChngRetToOpnRateLogic`'s set-plan step. | `Dependencies.cs:388,401` (dead — see caveats), `:1024,1040,1118` | `Dependencies.cs:417-429` → `ILoadUpdateSetPlanService` | via that service |
| `processShipmentOrderUpdate` | Every call into `UtilShpmtChngLoadRateAsync` starts with this (via `ExecuteShipmentOrderUpdateSetAptTspAsync` → `UtilShpmtOrdUpdateSetAptTSPService`), unless the caller set `SkipProcessShipmentOrderUpdateBecauseParentAlreadyExecuted`. | `Dependencies.cs:813` | `UtilShpmtOrdUpdateSetAptTSPService.cs:90`; `II2SoapAdapter.ProcessShipmentOrderUpdateAsync` → `PostShipmentFieldsBydmAsync` | `TMS_SHIPMENT_ORDER_CREATE_URL` / `TMS_ORDER_RELEASES_CREATE_URL` / `TMS_ORDER_RELEASES_URL` (first one set wins) |
| `utilSetShpmtAppointment` | Inside `UtilShpmtOrdUpdateSetAptTSPService`, only when `APT_PARAM_YN` resolves to `Y` or `YDESTONLY` after the slip-seat check. | `UtilShpmtOrdUpdateSetAptTSPService.cs:122` | that service, `:237` onward | via that service |
| `processTenderUpdate` | Same service, immediately after a non-no-op appointment update. | `UtilShpmtOrdUpdateSetAptTSPService.cs:161` | `II2SoapAdapter.ProcessTenderUpdateAsync` | via adapter |

`BydmUrlFor` (`Dependencies.cs:1516-1523`) is the per-operation router used by every `PostBydmAsync` call: it hard-codes `processShipmentOrderRetrieve` → `TMS_ADVANCED_QUERY_URL`, `processTripRate` → `TMS_TRIP_UPDATES_URL`, `processLoadCreate` → `TMS_PREBUILT_LOADS_URL`, `processStopAppointment` → `TMS_TRANSPORT_LOAD_STOP_UPDATES_URL`, and defaults everything else to `_transportLoadUpdatesUrl`.

## Important payload and response contracts

- **Always-200 success detection**: `PostBydmAsync` (`Dependencies.cs:1562-1596`) treats a call as failed only when the HTTP status is not a success code **or** the response body contains the literal substring `"detailedResponseStatusCode":"ERROR"` (checked with and without a space after the colon, `:1583-1584`). BYDM can and does return business errors inside an HTTP 200 body; this substring check is the only thing standing between that and a false "success".
- **`processShipmentLegRemove` id choice**: the mapping sheet's sample reuses the same value for both `transportLoadUpdateId` and `shipmentLegId`, and the call site only has the leg id (`LD_LEG_DETL_ID`) available — no load id is passed. Followed as documented (`Dependencies.cs:126-130`).
- **`processLoadCreate` against an existing load**: `prebuiltLoads/v1` with `documentActionCode: "ADD"` has no field for an existing load id, so any `SystemLoadID` is dropped — the endpoint always creates a new load and returns its id as `entityId`. Flagged in-code as worth confirming with the BY team that re-using `ADD` for a MODIFY leg-rebuild won't create an unwanted duplicate load (`Dependencies.cs:184-192`).
- **Carrier sentinel**: the WebMethods `" "` (quote-space-quote) "no carrier" sentinel must be sent to BY as a literal single space, not an empty string — BY treats `""` as "no value supplied" (leaves the existing value alone) and only re-derives carrier/service during rating when it actually receives `" "` (`Dependencies.cs:1233-1239`, proven on load 23357505).
- **`EquipmentTypeCode` has no field on `processLoadRate`**: BY returns HTTP 400 ("not defined in the schema") if it is forwarded, so the no-carrier rate call never sends it even though it is computed (`Dependencies.cs:1240-1241`).
- **`OmitCarrierEquipmentServiceFields` vs. blank fields are not equivalent**: omitting carrier/equipment/service from `processLoadRate` keeps BY's current values; sending them as blank strings can cause BY to re-rate the load back to default service/trailer (`T-TR`/`1SLDT`). The plain rate call and the LOGIC_PARAM=7 path both rely on omission, not blanking (`Dependencies.cs:445-448`, `:1262-1267`).
- **`processShipmentOrderUpdate` payload source**: the real payload comes from `input.ExtensionData["ProcessShipmentOrderUpdatePayload"]`, pre-built during input normalization (`BuildUtilChngShpmtLegExtensionData`, `UtilChngShpmtLegModels.cs:492`) either by repairing an existing payload (`RepairLocationChangeShipmentPayload`) or by building one fresh from the first shipment found across several possible container names, with namespace prefixes stripped (`StripJsonNamespacePrefixes`) and ids backfilled from `ShpmtChckOutput_Results`.
- **Commodity-code overwrite guard**: `ApplyNewLocationCodesFromPipeline` (`UtilChngShpmtLegModels.cs:574`) must trust the explicit `CMDTY_CD_YN` flag, not merely the presence of `NEW_CMDTY_CD`, when deciding whether the commodity code actually changed — confirmed against a real regression on shipment **29667061**, where an origin-only change carried an incidental old/new commodity pair with `CMDTY_CD_YN=N` and WebMethods correctly left the commodity code untouched (`:621-628`).
- **Appointment mapping is mandatory**: `processStopAppointment`'s BYDM schema requires `appointmentFromDateTime`/`appointmentToDateTime`; if `getStopID`/`getLoadApt4OverRideBusHrs` can't resolve them the call is skipped and reported as success rather than sent incomplete (`Dependencies.cs:554-562`) — a deliberate behavior change from the old SOAP path, which always failed silently via `failOpenForUtility` and never actually set an appointment.
- **Oracle timestamp formatting for appointments**: `FormatBydmAppointmentTimestamp` (`Dependencies.cs:596-602`) converts the SQL Server `yyyyMMddHHmmss` appointment columns into `yyyy-MM-dd'T'HH:mm:ss'Z'` for BYDM; a value that doesn't parse is passed through unchanged rather than dropped.

## Main business sequences

### CHNG_LOGIC_PARM = 2 (shipping mode changed)

1. Gate on the mode actually flipping between blank and `P` (`:124-134`); anything else is a no-op success.
2. `LOAD_STAT=300`: if `SYSTEM_PLAN_ID` is the `NONE-BLANK` sentinel, call `UtilShipModChngOpnPlan300Async` and stop. Otherwise: read every leg on the load (`getAllI2ShpmtLegsforaLoadID`), and for each leg — `processShipmentLegRemove`, then `processShipmentOrderRetrieve`, then the shared rate utility. After the loop: read load-description makeup fields, `processLoadCreate`, then `processAssignToLoad` for every leg again.
3. `LOAD_STAT=305` or `315`: `UtilRmLegsChngModReatachAsync` directly (remove every leg, update the load, reassign every leg, then rate or set-plan depending on the resolved `LOGIC_PARAM`).
4. `LOAD_STAT=310`: `utilShpmtUpdLoadSuspendTndrCancel` (must succeed) → `UtilRmLegsChngModReatachAsync`.
5. `LOAD_STAT=320`: appointment-back → `processTenderCancel` (must succeed) → `UtilRmLegsChngModReatachAsync`.

### CHNG_LOGIC_PARM = 3 (shipment taken off the load)

1. `LOAD_STAT=300`: `processLoadCancel` if `SYSTEM_PLAN_ID` is `NONE-BLANK`, else `processShipmentRemove` (`RemoveFromPlannedLoad`, built from every leg still on the load) — then the shared rate utility.
2. `LOAD_STAT=305`/`315`: `processLoadCancel` then rate — identical code for both statuses.
3. `LOAD_STAT=310`: `utilShpmtUpdLoadSuspendTndrCancel` (must succeed) → `processLoadCancel` (must succeed) → rate.
4. `LOAD_STAT=320`: appointment-back → `processTenderCancel` (must succeed) → `processLoadCancel`; rate only runs if the cancel itself succeeded.

### CHNG_LOGIC_PARM = 4 (normal field update — the common case)

1. `LOAD_STAT=300`: rate only.
2. `LOAD_STAT=305`: rate if `DEST_WSLR_YN=Y` (destination unchanged); otherwise `utilChngRetToOpnRateLogic` (return-to-open + no-carrier rate).
3. `LOAD_STAT=310`: `utilChngShpmtLogic01` — `processLoadUpdate` → `utilShpmtUpdLoadSuspendTndrCancel` (gate) → `processLoadReturnToOpen` → `LOGIC_PARAM = DEST_WSLR_YN=="Y" ? "7" : "3"` → rate → set-plan if the rating comes back good. The overall result is now gated (`[LOGIC01_GATE_20261009]`).
4. `LOAD_STAT=315`: `utilChngRetToOpnRateLogic`.
5. `LOAD_STAT=320`: `processLoadUpdate` → appointment-back → `processTenderCancel` (must succeed) → `processLoadReturnToOpen` (must succeed) → rate with a temporary `LOGIC_PARAM="7"`. `CHNG_LOGIC_TSP_PARM` is deliberately **not** overwritten here — it is the separate appointment flag `utilShpmtOrdUpdateSetAptTSP` reads, and WebMethods maps the rate's `LOGIC_PARAM` independently of it (`:346-348`).

### The shared rate utility — `UtilShpmtChngLoadRateAsync` / `ExecuteNonSsmShpmtChngLoadRateAsync`

Every PARM/LOAD_STAT branch above ends up here at least once, which makes it the single largest piece of business logic Leg04 actually executes (`Dependencies.cs:790-940`):

1. If `POOL_CHNG_LOGIC_PARM=Y`: for every pooled leg, `processShipmentOrderRetrieve` then the shipment-order-update/appointment-TSP step.
2. Always: the shipment-order-update/appointment-TSP step (`processShipmentOrderUpdate`, slip-seat check, conditional `utilSetShpmtAppointment` + `processTenderUpdate`).
3. If the resolved `LOGIC_PARAM` is `"7"` **and** that step reported an appointment no-op: stop here and return it as-is (v9 fix — do not continue into unsuspend/rate/update).
4. Otherwise, dispatch on `LOGIC_PARAM`:
   - `1`: stop after step 2 — WM path 1 has no tail.
   - `2`/`5`: `processLoadUnSuspend` → `processLoadRate`, then the LOGIC_PARAM=6 APT-override recovery helper (only acts when the caller's `CHNG_LOGIC_PARM` is literally `"6"`, which no Leg04 branch sets).
   - `3`: resolve a no-carrier equipment type from `getEqmtType4Load` + commodity code → `processLoadUnSuspend` → rate with blank carrier/service.
   - `4`: `processLoadUnSuspend` → `processLoadRate`; on success, insert the audit change-log row.
   - `6`: `processLoadUnSuspend` → no-carrier rate with an empty equipment type; on success, insert the audit change-log row.
   - `7`: `processLoadUnSuspend` → rate with carrier/equipment/service **omitted** (not blanked) — the origin-change path that must not re-hydrate BY's default service/trailer.
   - `8`/`9`: `processLoadUnSuspend` → plain rate.
   - `10`: rate; on success, log and return. On failure: `processTenderCancel` then rate again.
   - `T1`–`T5`: trip-level rate variants (only reachable if some caller sets a `T*` LOGIC_PARAM; no Leg04 branch currently does).
   - anything else: logged as unsupported and returned as success without inventing a branch (`:936-938`).

## Output and support checks

The facade always builds a `UtilChngShpmtLegResponse` with `COMPLETESTAT_FLAG` taken verbatim from the engine's output and returns HTTP 200 for it (`Leg04.cs:93-102`) — this covers every business failure path, because `ExecuteCoreAsync` catches its own exceptions internally (`:111-115`) and converts them into a `Fail()` output before returning normally. The facade's own `try`/`catch` (`:38-109`) only produces an HTTP 400 for an empty body, a non-JSON-object body, or a genuinely unhandled exception — unlike the ADD engine, **there is no 500 path here at all**; every failure the facade itself can produce is a 400.

Two independent logging/telemetry paths exist and are easy to conflate:
- `UtilChngShpmtLeg04Service`'s own `SendDatadogAsync` (`:27-45`) sends **START** and **SUCCESS** events only — a failed run gets a `_logger.LogWarning` at `:73-76` but **no** Datadog send from this specific method.
- `FailAndLogAsync` / `LogAsync` (`:454-475`) — called from every explicit failure branch inside `ExecuteCoreAsync` — **does** send to Datadog via `_dependencies.InsertLogMsgOrclTblAsync`, with `level=ERROR` and the full input/output payloads attached (`Dependencies.cs:720-734`, `:755-777`), aligned to the same `eSystem`/`targetSystem`/`action`/`shortMessage`/`longMessage`/`flowName` fields used by the ADD and DELETE flows so Modify logs are queryable alongside them.

Use `InvocationId`/`operation_Id`, the `SHPM_ID`/`LD_LEG_ID` pair, and the Datadog `flowName` values `utilChngShpmtLeg04` and `utilChngShpmtLogic01` to trace a request. `COMPLETESTAT_FLAG` is the only reliable success signal in the HTTP response itself.

## Known implementation caveats

| Finding | Impact / review action |
|---|---|
| Only `TMS_TRANSPORT_LOAD_UPDATES_URL` is validated at Function startup (`Dependencies.cs:92-94`). `TMS_ADVANCED_QUERY_URL`, `TMS_PREBUILT_LOADS_URL`, `TMS_TRANSPORT_LOAD_STOP_UPDATES_URL` and `TMS_TRIP_UPDATES_URL` are only validated lazily inside `BydmUrlFor`/`RequiredEnv` (`:1516-1527`), the first time that specific operation is actually invoked. | Unlike the ADD engine (which fails fast on every missing URL at startup), a misconfigured `TMS_PREBUILT_LOADS_URL` or `TMS_ADVANCED_QUERY_URL` will not surface until the first PARM=2/LOAD_STAT=300 "Path A" request hits production traffic for that specific branch. |
| `RateAndSetPlanAsync` (`Leg04Service.cs:361-406`) is invoked from exactly one place (`:350`), always with `logicParam="7"`. The method's own guard (`:379-382`) returns immediately for `logicParam=="7"` — before the `GetI2LoadRateStatusGoodBadAsync`/retry-rate/`UtilLoadUpdateSetPlanAsync` tail at `:384-404` ever executes. | That retry/set-plan tail is dead code under the current call graph. It only becomes reachable if a future caller invokes `RateAndSetPlanAsync` with something other than `"7"`. Do not assume it is exercised by any existing Leg04 traffic. |
| A standalone, fully-written `UtilChngShpmtLogic01Service` class exists (`Services/UtilChngShpmtLogic01Service.cs`) with an explicit fix for BY's `77018` "operational status is not Planned or Tender Rejected" response from `processLoadReturnToOpen` (`IsReturnToOpenAlreadyNotEligible`, `:169-176`), and is registered in DI (`Program.cs:340`) — but nothing in the codebase constructs it with that registration; no constructor anywhere takes it as a parameter. | Leg04's actual PARM=4/LOAD_STAT=310 path calls the private `ExecuteNonSsmChngShpmtLogic01Async` inside `UtilChngShpmtLegDependencies.cs:1073-1121` instead, which has **no** 77018 special-casing — it does a plain `if (!ret.IsSuccess) return ret;` after `ProcessLoadReturnToOpenAsync` (`:1098-1099`). If BY legitimately answers 77018 for a tendered origin/destination change in production, the live path will report failure for a case WM — and the unused sibling class — would treat as "continue". Worth confirming whether the dead class was an abandoned fix attempt or an intended future swap-in. |
| `getTimestampReferenceNbrs` and `getAptNumber` are exposed on `IUtilChngShpmtLegDependencies` (`:32`, `:37`) and implemented, but no branch inside `UtilChngShpmtLeg04Service.cs` calls either one directly. | Both are reachable only through other utilities (the appointment-hour-override and SSM-side services) that Leg04 does not invoke on its own documented paths. Do not assume a Leg04 request populates timestamp-reference or appointment-authority data via these calls. |
| `getTimestampReferenceNbrs`'s underlying query swapped `RFRC_NUM_T` for `LD_LEG_RFRC_NUM_T` during the Oracle→SQL Server conversion (`HybridShpmtCreateAssignLoadRateRepository.cs`, comment above `:342`), and the conversion sheet notes Oracle returned 8 rows against 1 in the SQL Server dry run. | Flagged in-source as unverified against real data. If this query is ever wired into a live Leg04 path, re-validate row counts before trusting it. |
| `ProcessShipmentOrderUpdateAsync(UtilChngShpmtLegInput, ...)` (`Dependencies.cs:614-618`) is exposed on the interface with an in-code `BLOCKER` comment: `TMS_ORDER_RELEASE_UPDATES_URL` is missing on the deployed Function App, so this specific overload fails at runtime rather than degrading. | Not currently reachable from any Leg04 branch — the live path reaches `processShipmentOrderUpdate` through `UtilShpmtOrdUpdateSetAptTSPService` → `II2SoapAdapter.ProcessShipmentOrderUpdateAsync`'s BYDM `orderReleases/v1` path instead, which depends on `TMS_SHIPMENT_ORDER_CREATE_URL`/`TMS_ORDER_RELEASES_CREATE_URL`/`TMS_ORDER_RELEASES_URL`, not `TMS_ORDER_RELEASE_UPDATES_URL`. If a future change wires a Leg04 branch to the direct method at `:614` instead, the missing-URL note applies to it specifically. |
| `PostShipmentFieldsBydmAsync` (inside `I2SoapAdapter.cs`, near `:1275-1286`) logs a warning and **skips posting entirely** if none of `TMS_SHIPMENT_ORDER_CREATE_URL` / `TMS_ORDER_RELEASES_CREATE_URL` / `TMS_ORDER_RELEASES_URL` is set, rather than throwing. | A misconfigured environment silently drops every shipment-level field change `processShipmentOrderUpdate` was supposed to carry — "Shipment-level changes will NOT reach TMS" per the in-code warning text — while the call still reports a definite success/failure based on the skip, not a thrown startup error. |
| `UtilInsertOrclSysChngLogAsync` (the LOGIC_PARAM 4/6/10 audit-row insert into `TMI.SHPMT_CHG_LOG`) is gated behind `SHPMT_CHG_LOG_ENABLED`, which defaults to **false** (`UtilInsertOrclSysChngLogService.cs:44-62`). | In any environment where that flag was never explicitly set to `true`, every LOGIC_PARAM 4/6/10 success silently skips the audit insert — logged as `SHPMT_CHG_LOG_ENABLED=false`, not as a failure. Confirm the flag's value before relying on `SHPMT_CHG_LOG` as a complete change history. |
| `ExecuteCoreAsync` already catches and converts every exception it can throw into a `Fail()` output (`Leg04Service.cs:111-115`), so `ExecuteAsync`'s own outer `catch` (`:80-87`) is effectively unreachable in normal operation; anything that does land there is re-thrown and turns into the facade's generic HTTP 400. | Do not expect a distinct error signature for "crashed inside the engine" vs. "every other 400" — both produce the same facade-level message, `"An internal system error occurred."` |
| REST mutations and SQL writes have no distributed rollback here, same as the ADD engine. | Inspect actual load/shipment state in TMS before replaying a failed MODIFY request. |

## Code reference and revision

Repository: `ab-inbev/TMS-Integrations-Legacy` (Function App source; the companion Logic App is documented separately by that team). Snapshot: `BYChangesWithProdFixes` — includes the three 2026-10-09 fixes (PARM4/LOAD_STAT=300 `LOGIC_PARAM` override removal, the `[LOGIC01_GATE_20261009]` result-gate on PARM4/LOAD_STAT=310, and the `[TENDERED_SHIPMENT_FIELDS_20261009]` full-payload fix for the tendered-cancel pipeline) already applied.


