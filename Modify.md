
***
# utilChngShpmtLeg04 
## Purpose and scope

***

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



***


> 


# utilChngShpmtLeg05

## Purpose and scope

addActionRoutineLegacyMSG is the non-SSM ADD entry point. Unlike addActionSSMLegacyMSG, it is not a single engine: it is a **router**. It classifies on SenderID, delegates SSM traffic to the SSM engine, rejects BCS, and processes every other sender through the shared utilShpmtCreateAssignLoadRate engine. LOAD_STAT drives an optional pre-step before the engine runs. The engine then splits again on SenderID: WRS and RMR create a prebuilt load and return; all other senders create an order release and then set a shipment appointment.

This page documents the supplied ByUpgradeCode snapshot. Code links are pinned to the included repository commit, rather than a moving branch. Source was reviewed statically; deployment configuration and live SQL/API behavior were not verified. SSM behavior is described only where this router hands off to it.

## Entry point and call flow

flowchart TD
    A[POST legacy/addActionRoutineLegacyMSG] --> B[Parse pipeline and resolve ShipmtID]
    B --> C[AddActionRoutineLegacyMsgService.ExecuteAsync]
    C --> D{Action supported?}
    D -->|No| E[Throw: ADD only, plus V211 MODIFY]
    D -->|Yes| F{SenderID?}
    F -->|SSM| G[Re-wrap and delegate to SsmShpmtCreateAssignLoadRateService]
    F -->|BCS| H[Throw: WM parity not implemented]
    F -->|Other| I[BlankPreferredCarrierIfRequired]
    I --> J{LOAD_STAT?}
    J -->|310| K[utilShpmtUpdLoadSuspendTndrCancel; stop if not complete]
    J -->|320| L[utilSetShpmtAptBackLegacy then processTenderCancel]
    J -->|300/305/315/blank| M[No pre-step]
    K --> N[UtilShpmtCreateAssignLoadRateService.ExecuteAsync]
    L --> N
    M --> N
    N --> O{Logic_Param prelude}
    O -->|2| P[processLoadCancel]
    O -->|3| Q[utilRemoveAllShpmtLegs]
    O -->|1 or blank| R[No prelude]
    P --> S{SenderID WRS or RMR?}
    Q --> S
    R --> S
    S -->|Yes| T[ApplyNonSsmWrsRmrParity then addPreBuiltLoad]
    T --> U[Optional processLoadUpdate]
    U --> V[Return immediately: no appointment]
    S -->|No| W[processShipmentOrderCreate then per-shipment Retrieve]
    W --> X{POOL_FLG = Y?}
    X -->|Yes| Y[Skip appointment]
    X -->|No| Z[utilSetShpmtAppointment]
    Y --> AA[Assemble addActionRoutineLegacyMSGOutput]
    Z --> AA
    V --> AA
| Layer | File / responsibility |
| --- | --- |
| HTTP facade | [AddActionRoutineLegacyMSGFunction.cs:29](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/SSM/Legacy/AddActionRoutineLegacyMSGFunction.cs#L29) — body read, JSON parse, shipment-id resolution, Datadog start/fail telemetry, response shaping. |
| Router / dispatcher | [AddActionRoutineLegacyMsgService.cs:44](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/Services/AddActionRoutineLegacyMsgService.cs#L44) — action validation, SenderID routing, LOAD_STAT pre-steps, final response assembly. |
| Business engine | [UtilShpmtCreateAssignLoadRateService.cs:81](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/Services/UtilShpmtCreateAssignLoadRateService.cs#L81) — Logic_Param prelude, WRS/RMR parity, BY create calls, appointment handoff. |
| Shared SQL/Oracle repository | [HybridShpmtCreateAssignLoadRateRepository.cs:26](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInbound.Common/Repositories/HybridShpmtCreateAssignLoadRateRepository.cs#L26) — load-family reads in SQL Server; selected source-system methods delegate to Oracle. |
| Dependency injection | [Program.cs:144](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/Program.cs#L144) and [Program.cs:148](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/Program.cs#L148) — engine registered via AddHttpClient, router via AddScoped. |

The facade is thin. It accepts any JSON object, reads addActionRoutineLegacyMSGInput if present and otherwise treats the root as the pipeline ([:124](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/SSM/Legacy/AddActionRoutineLegacyMSGFunction.cs#L124)), and performs no shipment normalization of its own — all shape handling lives in the router. The router additionally accepts the legacy wrapper spelling addActionRetouineLegacyMSGInput ([:47](https://github.com/ab-inbev/TMS-Integrations-Legacy/blob/bfacc59cb6349d7f5e77460e1bcc7a3e0703427f/TMSInbound/TMSInboundPickedFunction/Services/AddActionRoutineLegacyMsgService.cs#L47)).

# utilChngShpmtLeg06


# utilChngShpmtLeg10


# utilChngShpmtLegTrip



***
