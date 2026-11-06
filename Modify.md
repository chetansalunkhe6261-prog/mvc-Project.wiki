
***
# utilChngShpmtLeg04 
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>utilChngShpmtLeg04 — Business Flow, SQL Calls and BY REST APIs</h1>
<h2>Purpose and scope</h2>
<p><code>utilChngShpmtLeg04</code> is the non-SSM MODIFY leg router for change logics <strong>2, 3 and 4</strong>. It is not an engine: it classifies on <code>LOAD_STAT</code> and <code>CHNG_LOGIC_PARM</code>, then composes shared utilities (<code>utilShpmtChngLoadRate</code>, <code>utilRmLegsChngModReatach</code>, <code>utilChngRetToOpnRateLogic</code>, <code>utilChngShpmtLogic01</code>, <code>utilShpmtUpdLoadSuspendTndrCancel</code>, <code>utilSetShpmtAptBackLegacy</code>) and BYDM calls. Logic 2 handles a shipping-mode change between blank and <code>P</code> (piggyback). Logic 3 cancels the load or removes the shipment from the planned load, then re-rates. Logic 4 re-rates or returns the load to Open depending on <code>LOAD_STAT</code>.</p>
<p>This page documents the supplied <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1</code> snapshot. Source was reviewed statically; deployment configuration, live SQL data and live BY behaviour were not verified. Business meaning of the change logics is described only as far as the code shows it.</p>
<h2>Entry point and call flow</h2>
<pre><code class="language-mermaid">flowchart TD
    A["POST legacy/UtilChngShpmtLeg04"] --&gt; B["Parse body, unwrap UtilChngShpmtLegInput"]
    B --&gt; C["UtilChngShpmtLeg04Service.ExecuteAsync"]
    C --&gt; D{"LOAD_STAT = NONE-BLANK?"}
    D --&gt;|Yes| E["utilShpmtChngLoadRate only"]
    D --&gt;|No| F{"CHNG_LOGIC_PARM"}
    F --&gt;|2| G{"Ship mode blank to P or P to blank?"}
    F --&gt;|3| H["Logic 3: cancel load or remove shipment, then re-rate"]
    F --&gt;|4| I["Logic 4: re-rate or return to Open by LOAD_STAT"]
    F --&gt;|other| J["Fail: Unsupported CHNG_LOGIC_PARM"]
    G --&gt;|No| K["Success, no action"]
    G --&gt;|Yes| L{"LOAD_STAT"}
    L --&gt;|300| M{"SYSTEM_PLAN_ID = NONE-BLANK?"}
    M --&gt;|Yes| N["Path B: utilShipModChngOpnPlan300"]
    M --&gt;|No| O["Path A: remove legs, processLoadCreate, assign legs"]
    L --&gt;|"305 or 315"| P["utilRmLegsChngModReatach"]
    L --&gt;|310| Q["utilShpmtUpdLoadSuspendTndrCancel, then utilRmLegsChngModReatach"]
    L --&gt;|320| R["utilSetShpmtAptBackLegacy, processTenderCancel, then utilRmLegsChngModReatach"]
    L --&gt;|other| K
    E --&gt; S["Return COMPLETESTAT_FLAG"]
    H --&gt; S
    I --&gt; S
    N --&gt; S
    O --&gt; S
    P --&gt; S
    Q --&gt; S
    R --&gt; S
</code></pre>

Layer | File / responsibility
-- | --
HTTP facade (facade) | TMSInboundPickedFunction/SSM/Legacy/UtilChngShpmtLeg04.cs:36 — anonymous POST legacy/UtilChngShpmtLeg04; body read, input normalization, INPUT_NORMALIZED log, response shaping.
Service (svc) | TMSInboundPickedFunction/Services/UtilChngShpmtLeg04Service.cs:48 — NONE-BLANK short-circuit, CHNG_LOGIC_PARM dispatch, per-logic LOAD_STAT branches, failure logging.
Shared bridge (deps) | TMSInboundPickedFunction/Services/UtilChngShpmtLegDependencies.cs:26 — BYDM posts, SQL reads, and the non-SSM utilShpmtChngLoadRate, utilChngShpmtLogic01, utilChngRetToOpnRateLogic and utilRmLegsChngModReatach implementations.
Appointment / order-update utility (aptTsp) | TMSInboundPickedFunction/Services/UtilShpmtOrdUpdateSetAptTSPService.cs:44 — shipment update, slip-seat check, appointment, tender update; runs at the start of every utilShpmtChngLoadRate.
Shared SQL (hybrid, sqlmod) | TMSInbound.Common/Repositories/HybridShpmtCreateAssignLoadRateRepository.cs and SqlServerModifyShpmtLegacyDbRepository.cs — SQL Server reads; selected methods delegate to Oracle.
BY adapter (adapter) | TMSInboundPickedFunction/Services/I2SoapAdapter.cs — REST posts for rate, load update, tender cancel, unsuspend and order update.
Dependency injection | TMSInboundPickedFunction/Program.cs:327 (service), :333 (bridge, AddHttpClient), :334 (adapter), :346 (change-log writer).


<h2>Code reference and revision</h2>
<p>Repository: <code>ab-inbev/TMS-Integrations-Legacy</code>. Snapshot: <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1.zip</code>, project <code>TMSInbound</code>. References are <code>file:line</code> against that snapshot and are not pinned to a commit hash; convert them to permalinks once the commit is fixed.</p></body></html><!--EndFragment-->
</body>
</html>

***
***  
***

> 


# utilChngShpmtLeg05

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>utilChngShpmtLeg05 — Business Flow, SQL Calls and BY REST APIs</h1>
<h2>Purpose and scope</h2>
<p><code>utilChngShpmtLeg05</code> handles non-SSM MODIFY change logic <strong>5 only</strong>. It branches first on whether the load's carrier is dedicated (<code>CARR_CORPID2_TYP = DED</code>), then on <code>LOAD_STAT</code>. Change logic 5 is a carrier/service change: it re-rates the load and, depending on the outcome, re-sends the rate, cancels and returns the load to Open, or sets it back to Planned. It shares <code>utilShpmtChngLoadRate</code>, <code>utilChngShpmtLogic01</code>, <code>utilChngRetToOpnRateLogic</code>, <code>utilShpmtUpdLoadSuspendTndrCancel</code> and the BYDM helpers with the other Leg0x functions through <code>UtilChngShpmtLegDependencies</code>.</p>
<p>Reviewed against the <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1</code> snapshot by static reading only. Deployment settings, live SQL data and live BY behaviour were not exercised.</p>
<h2>Entry point and call flow</h2>
<pre><code class="language-mermaid">flowchart TD
    A["POST legacy/UtilChngShpmtLeg05"] --&gt; B["Parse body, unwrap UtilChngShpmtLegInput"]
    B --&gt; C["UtilChngShpmtLeg05Service.ExecuteAsync"]
    C --&gt; D{"CHNG_LOGIC_PARM = 5?"}
    D --&gt;|No| E["Fail: Unsupported CHNG_LOGIC_PARM"]
    D --&gt;|Yes| F{"CARR_CORPID2_TYP = DED?"}
    F --&gt;|Yes| G["Dedicated branch"]
    F --&gt;|No| H["Default branch"]
    G --&gt; I{"LOAD_STAT"}
    H --&gt; J{"LOAD_STAT"}
    I --&gt;|300| K["Rate, retry if F"]
    I --&gt;|305| L["Rate, retry if F and SRCE_SYS_CD != GRP"]
    I --&gt;|310| M["Dedicated 310: rate/log or suspend+cancel+return+rate/set-plan"]
    I --&gt;|315| N["utilChngRetToOpnRateLogic"]
    I --&gt;|320| O["Dedicated 320: rate/log or apt-back+update+cancel+unsuspend+return+rate/set-plan"]
    J --&gt;|300| K
    J --&gt;|305| L
    J --&gt;|310| P["utilChngShpmtLogic01"]
    J --&gt;|315| N
    J --&gt;|320| Q["Default 320: reefer-to-dry/cancel-rerout, else rate, else cancel+return-rate"]
    K --&gt; R["Return COMPLETESTAT_FLAG"]
    L --&gt; R
    M --&gt; R
    N --&gt; R
    O --&gt; R
    P --&gt; R
    Q --&gt; R
</code></pre>

Layer | File / responsibility
-- | --
HTTP facade (facade) | TMSInboundPickedFunction/SSM/Legacy/UtilChngShpmtLeg05.cs:31 — anonymous POST legacy/UtilChngShpmtLeg05; body read, convert, response shaping; catch at :63.
Service (svc) | TMSInboundPickedFunction/Services/UtilChngShpmtLeg05Service.cs:46 — dedicated/default split, LOAD_STAT branches, retry/escalate logic, failure logging.
Shared bridge (deps) | TMSInboundPickedFunction/Services/UtilChngShpmtLegDependencies.cs — same bridge as Leg04/Leg06/Leg10/Trip.
Appointment / order-update utility (aptTsp) | UtilShpmtOrdUpdateSetAptTSPService.cs — runs first inside every utilShpmtChngLoadRate call.
Shared SQL (hybrid, sqlmod) | TMSInbound.Common/Repositories/HybridShpmtCreateAssignLoadRateRepository.cs, SqlServerModifyShpmtLegacyDbRepository.cs.
BY adapter (adapter) | TMSInboundPickedFunction/Services/I2SoapAdapter.cs.
DI | TMSInboundPickedFunction/Program.cs:327 and neighbouring lines (shared with the other Leg0x services).


<h2>Code reference and revision</h2>
<p>Repository: <code>ab-inbev/TMS-Integrations-Legacy</code>. Snapshot: <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1.zip</code>, project <code>TMSInbound</code>. References are <code>file:line</code> against that snapshot, not pinned to a commit hash.</p></body></html><!--EndFragment-->
</body>
</html>

***
***
***

***

# utilChngShpmtLeg06

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>utilChngShpmtLeg05 — Business Flow, SQL Calls and BY REST APIs</h1>
<h2>Purpose and scope</h2>
<p><code>utilChngShpmtLeg05</code> handles non-SSM MODIFY change logic <strong>5 only</strong>. It branches first on whether the load's carrier is dedicated (<code>CARR_CORPID2_TYP = DED</code>), then on <code>LOAD_STAT</code>. Change logic 5 is a carrier/service change: it re-rates the load and, depending on the outcome, re-sends the rate, cancels and returns the load to Open, or sets it back to Planned. It shares <code>utilShpmtChngLoadRate</code>, <code>utilChngShpmtLogic01</code>, <code>utilChngRetToOpnRateLogic</code>, <code>utilShpmtUpdLoadSuspendTndrCancel</code> and the BYDM helpers with the other Leg0x functions through <code>UtilChngShpmtLegDependencies</code>.</p>
<p>Reviewed against the <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1</code> snapshot by static reading only. Deployment settings, live SQL data and live BY behaviour were not exercised.</p>
<h2>Entry point and call flow</h2>
<pre><code class="language-mermaid">flowchart TD
    A["POST legacy/UtilChngShpmtLeg05"] --&gt; B["Parse body, unwrap UtilChngShpmtLegInput"]
    B --&gt; C["UtilChngShpmtLeg05Service.ExecuteAsync"]
    C --&gt; D{"CHNG_LOGIC_PARM = 5?"}
    D --&gt;|No| E["Fail: Unsupported CHNG_LOGIC_PARM"]
    D --&gt;|Yes| F{"CARR_CORPID2_TYP = DED?"}
    F --&gt;|Yes| G["Dedicated branch"]
    F --&gt;|No| H["Default branch"]
    G --&gt; I{"LOAD_STAT"}
    H --&gt; J{"LOAD_STAT"}
    I --&gt;|300| K["Rate, retry if F"]
    I --&gt;|305| L["Rate, retry if F and SRCE_SYS_CD != GRP"]
    I --&gt;|310| M["Dedicated 310: rate/log or suspend+cancel+return+rate/set-plan"]
    I --&gt;|315| N["utilChngRetToOpnRateLogic"]
    I --&gt;|320| O["Dedicated 320: rate/log or apt-back+update+cancel+unsuspend+return+rate/set-plan"]
    J --&gt;|300| K
    J --&gt;|305| L
    J --&gt;|310| P["utilChngShpmtLogic01"]
    J --&gt;|315| N
    J --&gt;|320| Q["Default 320: reefer-to-dry/cancel-rerout, else rate, else cancel+return-rate"]
    K --&gt; R["Return COMPLETESTAT_FLAG"]
    L --&gt; R
    M --&gt; R
    N --&gt; R
    O --&gt; R
    P --&gt; R
    Q --&gt; R
</code></pre>

Layer | File / responsibility
-- | --
HTTP facade (facade) | TMSInboundPickedFunction/SSM/Legacy/UtilChngShpmtLeg05.cs:31 — anonymous POST legacy/UtilChngShpmtLeg05; body read, convert, response shaping; catch at :63.
Service (svc) | TMSInboundPickedFunction/Services/UtilChngShpmtLeg05Service.cs:46 — dedicated/default split, LOAD_STAT branches, retry/escalate logic, failure logging.
Shared bridge (deps) | TMSInboundPickedFunction/Services/UtilChngShpmtLegDependencies.cs — same bridge as Leg04/Leg06/Leg10/Trip.
Appointment / order-update utility (aptTsp) | UtilShpmtOrdUpdateSetAptTSPService.cs — runs first inside every utilShpmtChngLoadRate call.
Shared SQL (hybrid, sqlmod) | TMSInbound.Common/Repositories/HybridShpmtCreateAssignLoadRateRepository.cs, SqlServerModifyShpmtLegacyDbRepository.cs.
BY adapter (adapter) | TMSInboundPickedFunction/Services/I2SoapAdapter.cs.
DI | TMSInboundPickedFunction/Program.cs:327 and neighbouring lines (shared with the other Leg0x services).


<h2>Code reference and revision</h2>
<p>Repository: <code>ab-inbev/TMS-Integrations-Legacy</code>. Snapshot: <code>TMS-Integrations-Legacy-BYChangesWithProdFixes_9_1.zip</code>, project <code>TMSInbound</code>. References are <code>file:line</code> against that snapshot, not pinned to a commit hash.</p></body></html><!--EndFragment-->
</body>
</html>


***

***

***

***



# utilChngShpmtLeg10


# utilChngShpmtLegTrip



***
