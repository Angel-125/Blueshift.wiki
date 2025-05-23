# 🚀 Jump Engine Mechanics – Overview (WIP)

## 🔧 Core Concept

🌀 Jump Drives generate short-lived wormholes that instantaneously transport a vessel across space.  
They are portable, high-efficiency FTL systems that balance low Graviolium cost with strict operational constraints.

Unlike Warp Drives, which allow continuous travel, or Gates, which are fixed, Jump Drives offer **burst-point FTL** with risks and tradeoffs.

---

## 🕹️ Gameplay Mechanics

Jump Drives operate based on a set of core physical and navigational rules that make jump planning both strategic and cinematic.

- 📡 **Linear Travel ("Jumpline")**  
  📏 When performing a jump, the vessel travels along a straight line — called the **Jumpline** — up to its maximum jump range.  
  ❌ Obstacles WILL block travel, and drift effects apply.  
  🧭 Vessels retain their velocity vector after performing the jump- **except when grabbed by a Jump Beacon.**  

- 🔄 **Orbital Travel**  
  📏 This is also linear travel, but the vessel ends up in a stable orbit of the targeted celestial body if it is in range.  
  ❌ Obstacles WILL block travel, and drift effects apply.  
  🌌 Conservation of gravity must be observed when performing a jump. This will affect the destination orbit.  
  🔧 The vessel's velocity vector will be adjusted to achieve the stable orbit.  
  💰 Cost is increased to make a stable orbit compared to Linear Travel.  

---
> * To enable **Orbital Travel**, simply target a celestial body. To enable **Linear Travel**, don't select a target.  
> * If linear travel intersects the SOI of a planet or moon, and jumping to planets and moons isn't allowed, then the jump won't activate.  
> * If the vessel targets a planet or moon, and jumping to planets and moons isn't allowed, then the jump won't activate.  
> * Targeting a Jump Beacon is always allowed.    
---  

- 🎚️ **Adjustable Jump Range**  
  A slider (1–100%) lets the player **adjust jump distance**, allowing for partial-range jumps.  
  - Lower percentage = lower ElectricCharge and Graviolium cost  
  - Useful for precision insertions or conserving fuel

- 🧲 **Jump Beacon Integration**  
  If a **Jump Beacon** is located within a **20–30° cone** along the Jumpline and is within maximum jump range, then the vessel will **lock to and arrive at the beacon’s location**, overriding manual target and/or distance input.

- 🧭 **Velocity Conservation**  
  During Linear Travel, a ship **conserves its velocity vector** relative to the source star — maintaining momentum and direction — except when jumping to a **Jump Beacon**, where the vessel does an orbital rendezvous with the Jump Beacon like what happens with Jump Gates.

- 🙈 **Blind Jumps**  
  If the vessel loses its selected celestial body or Jump Beacon during engine warmup, or the target becomes occluded, then the ship will make a random jump, called a **Blind Jump** - up to its maximum jump range.
  - Velocity is conserved during the jump.
  - There's an increased chance of a mis-jump when performing a blind jump.
  - The ship can still be snared by a Jump Beacon if the blind jump would leave the ship within range.

- 🌌 **Gravity Consideration** *(Open Question)*  
  🚧 **This mechanic is under evaluation** and may depend on player feedback or difficulty settings. 🚧  
  For Orbital Travel, should gravity be conserved?  
  This would affect:
  - Arrival speed near massive bodies
  - Post-jump orbital shape and correction burns  
  - Engines are rated for their **maximum gravity level**.  
    - The gravity at the current location, plus the gravity at the destination, must match the engine's rating.  
    - Ex: The ship is in a heavy gravity well, and is rated for 1g. It jumps where the gravity is at 0.9g, so its destination orbit must have a gravity level of 0.1g.
    - Put another way, the further away from the current star that the ship jumps away from, the closer to the star the ship can reach.  

## 🎮 Gameplay Impact

| Feature | Gameplay Effect |
|--------|------------------|
| ⚡ **Fast Travel** | Instant transit between stars — no slow buildup like warp |
| ⛽ **Efficient Cost** | ~275 Graviolium/ton/ly — cheaper than Warp, balanced by limitations |
| 🔋 **Charge-Up Time** | Requires several seconds of uninterrupted power-up before jumping |
| ❌ **Can Be Interrupted** | Jump fails if engines are damaged or disrupted during charge-up |
| 🛰️ **Cannot Target Moons/Planets** | Must arrive in high stellar orbit and spiral down |
| 🔄 **Accuracy Degrades with Distance** | Long-range jumps suffer from vector drift (Galactica-style) |
| 🧭 **Beacons or Astrogators Improve Accuracy** | Precision tools reduce drift and improve jump targeting |
| 🧲 **Line-of-Sight Required** | Must have clear trajectory to destination — cannot jump from occluded or buried positions |
| ⏳ **Cooldown After Jump** | Prevents immediate re-jump; encourages commitment to destinations |
| 👨‍🚀 **Crew Skill Matters** | Jump-capable ships benefit from trained navigators (Scientists) or special crew traits |

## 💥 Mis-Jump Mechanics

Under certain risky conditions — such as planetary targeting, occluded jumps, or high jump drift — the Jump Drive system may experience a **mis-jump**. This is a form of controlled failure, adding tension and consequence to aggressive jump usage.

### ⚠️ Trigger Conditions
Mis-jumps can occur when:

- The vessel performs a jump with a high `jumpRiskMultiplier`
- Jumping to a planet or moon without a beacon
- Jumping through occlusion or gravitational interference
- Jumping while damaged or overcharged
- Performing a blind jump **guarantees a mis-jump**

---

### 💣 Possible Mis-Jump Effects

| Type | Description |
|------|-------------|
| ❌ **Jump Failure** | The jump aborts at the last moment; ElectricCharge is lost, and cooldown still applies |
| 📍 **Arrival Offset** | The vessel arrives far from the target — sometimes thousands of kilometers off |
| ⚡ **System Damage** | The jump engine or nearby parts take heat, damage, or temporary failure |
| 🧊 **Graviolium Discharge** | A portion of Graviolium is lost due to unstable discharge or containment breach |
| 🎲 **Randomized Drift** | Overrides standard drift with a large offset in a random direction (even backward) |

---

### 🔊 Warning Messages (Optional UI Feedback)

- `"⚠️ Jump Field Instability Detected — Attempting Correction..."`
- `"⚠️ Mis-jump Risk Exceeds Safe Threshold!"`
- `"‼️ Jump Solution Degraded — Emergency Vector Calculated"`

---

### 🛠️ Mitigation Tools

- 🛰️ **Jump Beacons**: Lock vector, eliminate drift and reduce risk
- 🧠 **Astrogation Computers**: Lower the `jumpRiskMultiplier`
- 👩‍🚀 **Trained Crew**: May apply a passive bonus to reduce failure probability
- 🚦 **Abort Window**: If implemented, allow the player to cancel the jump during charge-up

---

### 📚 Lore Hook

> "Phase instability grows with every variable you fail to control.  
> The deeper the gravity well, the darker the outcome if you miscalculate.  
> Most ships reappear. Some... don't."

---

## 📚 Jump Drive in Context

| FTL Method | Grav Cost/ton/ly | Portability | Precision | Setup |
|------------|-------------|-------------|-----------|--------|
| **Warp Drive** | 1750 | ✅ Mobile | ✅ High | ⚙️ Complex |
| **Jump Drive** | 275 | ✅ Mobile | ⚠️ Variable (drift) | 🔋 Charge-up |
| **Player-Built Gate** | 300 | ❌ Fixed* | ✅ High | 🧱 Manual deployment |
| **Alien Gate** | 250 | ❌ Fixed* | ✅ High | 🧭 Must be discovered |
> * Technically mobile, but not easily
---

## 🧠 Strategic Role

Jump Drives are ideal for:
- **Frontier expeditions** to uncharted stars
- **Emergency jumps** to retreat or escape
- **Bridge ships** that support beacon placement

They are **not ideal** for:
- Combat repositioning
- Precise orbital insertion
- Rapid multi-hop navigation

---

## 📖 Lore Hook: *“Ride the Resonance”*

> The jump drive forms wormholes — momentarily, unpredictably.  
> For a few seconds, your ship becomes a whisper in a storm of mass and momentum.  
> That’s why you never jump blind… unless you’re ready to miss the target by a star system.


## ✅ Locked-In Balance Features for Jump Tech

| Mechanic | Summary |
|---------|---------|
| ⏳ **Cooldown based on cost** | Prevents chain-jumping; enforces pacing between jumps |
| 🧲 **Line-of-sight required** | Blocks "blind jumps" from inside atmospheres or behind massive bodies |
| ⚠️ **Charge-up can be interrupted** | Adds risk in combat or high-turbulence zones — jump prep is fragile |
| 🧬 **Requires skilled crew or Astrogator** | Encourages crew specialization and tech progression |
| 🌍 **Cannot jump directly to moons/planets** | Jumps target stellar orbits only — requires post-jump maneuvering |
| 🔄 **Jump drift (Galactica-style)** | Long-range jumps cause accuracy loss — may miss target by km or AU |

### 📝 Note for Single-Star Systems

In installations where only one star exists (e.g., the stock Kerbolar system), Jump Drives will adapt their behavior to remain useful:

- In-system **stellar orbit jumps** are enabled
- Jump Beacons can be deployed to create anchor points
- Planetary orbit jumps **are allowed**, but may introduce drift or risk penalties

This fallback mode ensures Jump Drives remain viable even before interstellar exploration is unlocked.

---

## 📖 Lore: *Field Instability and Phase Reversion*

> Jump engines rely on creating a brief **resonance inversion** across the vessel's mass geometry.  
> The farther the jump, the harder it is to maintain **waveform coherence** across the jump bubble.  
>  
> Even minor deviations in field stability result in **vector drift** — often measured in kilometers or more.  
> While navigational computers attempt compensation, only quantum-linked **Astrogators** or **Jump Beacons** can guarantee precise arrival.

---

## 🔧 Jump Engine Models

| Feature                     | ⚙️ S1 "Rigel" Grav Engine | 🔧 S2/Mk2 "Altair" Grav Engine | 🚀 S3/Mk3 "Starfield" Grav Engine | 🚧 MW-5 “Protostar” Jump Engine
|----------------------------|----------------------------------|------------------------------------|------------------------------------| ------------------------------------|
| 🧠 Tech Tree Node              | Miniature Jump Tech           | Miniature Jump Tech              | Advanced Jump Tech | Jump Technologies |
| ⚡ Charge Time              | 🐢 Slowest                       | ⏳ Slower                         | ⚡ Fastest                          | 🐢 Very slow (even with ample power)|
| 🔋 ElectricCharge Requirement | 🔋 Very Low                  | 🔋🔋 Low                            | 🔋🔋🔋 High                           | ⚠️ Extreme |
| 📏 Jump Range              | 📏 Very Short                    | 📏 Short                          | 🌌 Long                             | 📏 Short to Medium (inefficient field geometry) |
| 🔁 Cooldown Duration       | 🔁 Very Short                    | 🔁 Short                          | 🕒 Long                             | 🕒 Longest |
| 🧭 Min Jump Distance       | 🚀 Extremely short               | 🚀 Very small                     | ⛔ Cannot jump short distances      | ⛔ Cannot jump under 30% range (field instability) |
| 🪨 Gravity Tolerance       | 🪨 High (works near planets)     | 🪨 High                           | 🚫 Lower (needs high orbit)         | 🪨 Surprisingly High (designed before proper field theory) |
| 🎯 Drift Without Beacon    | 🎯 Low                           | 🎯 Low                            | 📡 High                             | 💫 High — must be stabilized with beacon or Astrogator |
| 💥 Failure Severity        | ⚠️ Minimal                       | ⚠️ Manageable                     | 💣 Dangerous                        | 💣💥 Extremely dangerous — may damage ship or glitch jump vector |
| 🛰️ Planetary Orbit Jumps  | ✅ Allowed                       | ✅ Allowed                        | ❌ Not allowed                      | ❌ Not allowed |

---
> * The Starfield Grav Engine is first unlocked at Gravity Wave Applications. It has a WBIGravEngine- a stripped version of the WBIGraviticEngine from Kerbal Flying Saucers (no Crazy Mode, no integration with Kerbal Actuators).  
> * The Starfield Grav Engine gains its jump module after unlocking Advanced Jump Tech.
> * The Rigel and Altair Grav Engines have both the jump module and the grav engine.  
---

## 📚 Jump Engine Class Lore

- **⚙️ S1 "Rigel" Grav Engine**  
  The smallest and safest jump drive available. Designed for short tactical hops and probes.  
  Low power requirements and extremely forgiving — but very limited in range and capacity.  

- **🔧 S2/Mk2 "Altair" Grav Engine**  
  A general-purpose system for system-wide navigation. Offers solid performance without excessive risk.  
  Can be integrated into mid-sized vessels and benefits from Jump Beacon support.

- **🚀 S3/Mk3 "Starfield" Grav Engine**  
  Heavy-duty interstellar jump core. Offers unmatched range and charge rate,  
  but suffers in planetary environments and is highly dependent on support infrastructure.  
  Misuse can lead to catastrophic mis-jumps. Requires high orbit and proper field stabilization.  

- **🚧 MW-5 “Protostar” Jump Engine**
  One of the only early models that worked… barely. It survived just long enough to get real data. Other prototypes? Disintegrated or disappeared.  
  Before quantum field compression was understood, jump engineers tried to brute-force mass into alternate states.  
  Consumes Graviolium inefficiently, requiring over 1.5× the cost of modern S3-class engines.  
  Prone to mis-jumps.  
  Large (5m diameter, 15m long), massive (32t), and bulky.  

---

## ⚙️ 1. Charge-Up System
- The jump engine **requires ElectricCharge & Graviolium** to activate.
- ElectricCharge is **generated by Fusion Reactors**.
- The engine **absorbs ElectricCharge over time** until the required cost is met.
- Once charged, the engine expends the required Graviolium and rapidly discharges ElectricCharge into it to create the wormhole.
- Charging is visible in the UI and supports cinematic FX buildup.

---

## 📊 2. Dynamic Jump Cost Formula

Graviolium jump cost is dynamically calculated based on:
```
// csharp
totalCost = baseCost
          + (vesselMass × massMultiplier)
          + (jumpDistance × distanceMultiplier)
          + (gravityModifier × gravityStrength × gravityPenaltyMultiplier)
```

| Component                  | Description                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| `baseCost`                 | Baseline cost for any jump                                          |
| `vesselMass`               | Total mass of the vessel (in tons)                                  |
| `jumpDistance`             | Distance from origin to destination (in meters)                     |
| `gravityModifier`          | Penalty based on position inside SOI (0.0 at edge, 1.0 near center) |
| `gravityStrength`          | Local gravity strength (computed as GM / r²)                        |
| `gravityPenaltyMultiplier` | Tuning constant to scale gravitational penalties                    |

---

### ⚛️ Graviolium Reaction Visual FX

Jump engines culminate in a dramatic **Graviolium discharge event** that visually marks the formation of the wormhole.  
This is the moment when massive amounts of stored ElectricCharge are funneled into the Graviolium core, triggering the jump.

#### 🔥 Visual & Audio Effects Ideas:
- **Energy surge**: Electric arcs dance around the drive coil during charge-up
- **Field collapse**: Sudden implosion or warping distortion just before the jump
- **Flashpoint**: A sharp visual flash or ripple when the wormhole opens
- **Discharge wave**: Shockwave, blue plasma arc, or blackhole-like shimmer
- **Sound FX**: Deep pulse or oscillating hum that builds with charge, then snaps or booms

#### 💡 Optional Variants:
- Higher-mass vessels = larger discharge effect
- Failed jump = unstable burst of Graviolium plasma or partial flicker
- AI-enhanced ships = cleaner, symmetrical vortex formation

#### 📚 Lore Hook:
> "Graviolium is inert until catalyzed by high-frequency power harmonics.  
> At the critical moment, the field collapses, and spacetime folds inward,  
> leaving behind only a brief ripple — and a long silence."

---

### 🎮 Gameplay Summary – Factors affecting GravityWave cost

| Factor | Effect on Cost |
| --- | --- |
| 🛠 **Heavier ship** | Increases cost — more mass requires more energy to generate a stable wormhole |
| 📏 **Longer jump distance** | Increases cost — forming a wormhole across greater distances demands more power |
| 🧲 **Deeper in a gravity well (closer to a celestial body)** | Increases cost — strong gravitational curvature disrupts wormhole formation |
| 🪐 **Stronger gravity body (like Eve or the Sun)** | Increases cost — high-gravity environments amplify the gravitational interference |
| 🌌 **Near SOI edge or in deep space** | Decreases cost — optimal conditions for clean and stable wormhole creation |
| 🛰️ **At SOI edge of small body (e.g. Minmus)** | Super cheap — ideal conditions for jump staging and interstellar transit hubs |

---

## 🧲 3. Gravity Modifier
- Calculated based on proximity to the celestial body’s center.
- Uses a quadratic falloff:
```
    gravityModifier = 1.0 - (distanceFromCenter / SOIRadius)²
```
| SOI Position | Jump Efficiency | Gravity Modifier |
|---|---|---|
|Center of SOI | 0% (worst) | 1.0 |
|Middle of SOI | ~75% | ~0.25 |
|Edge of SOI | 100% (best) | 0.0 |

---

## ⚠️ 4. Jump Risk Zone
If jump efficiency < 40%, the following risks may occur:
* Jump misalignment (appearing off-target)
* System damage (overheat, energy loss)
* Jump failure (cancellation, partial refund)
> Thresholds are configurable per engine or global setting.

---

## ⏳ 5. Cooldown Mechanic
* After a successful jump, the engine enters a cooldown period.
* Cooldown duration scales with the cost:
* cooldownTime = gravioliumCost × cooldownMultiplier
> This prevents immediate repeat jumps and supports strategic retreat timing.

---

## 📡 6. Jump Efficiency Sensor
The GRAVMAX Negative Gravioli Detector has upgraded functionality:
* Displays Jump Efficiency %
* Gives a qualitative readiness state: Excellent, Good, Suboptimal, Poor
> Uses shared logic from the WBIJumpDriveUtilities class.

# Mitigating the Jump Risks & Restrictions
Crew, Jump Beacons, specialized computer systems, and more can help reduce the risks and restrictions placed on jump engines. The Jump Beacon and computer system parts are available in Advanced Jump Tech.

## ⚖️ Combined Gameplay Flow

| Configuration | Jump Performance |
|---------------|------------------|
| ❌ No beacon, no computer | High drift, long cooldown, must have clear line of sight, cannot jump to moons/planets |
| 🧠 Astrogator only | Moderate drift reduction, reduced cooldown, still requires line of sight, planetary targeting not allowed |
| 🛰️ Beacon only | Eliminates drift, precise arrival, still limited by cooldown and line of sight unless override is installed |
| 🛰️ Beacon + 🧠 Computer | High-precision jumps, reduced cooldown, supports fleet-scale logistics and efficient long-range ops |
| 🌍 Targeting Override Array | Allows planetary/moon targeting, but introduces increased jump drift and/or misjump risk |
| 🛰️ Beacon + 🌍 Override | Precision planetary targeting with **no drift penalty** — beacon eliminates misjump risk |
| 🛰️ Beacon + 🧠 Computer + 👩‍🚀 Trained Crew | **Optimal performance** — no drift, minimal cooldown, bypass occlusion (if supported), full planetary precision |


## 🛰️ Jump Beacons – Drift Elimination & Target Stabilization

Jump Beacons serve as **anchor points in space** that completely eliminate jump drift and improve jump precision.  
They are manually deployed in orbit and must be powered to be effective. The part is 5m in diameter, 20m long, and masses 50t.

### Effects:
- ✅ Eliminates jump drift
- ✅ Allows jumps to planets & moons
- ✅ Enables blind jumps (optional)- the ship performing a blind jump may veer towards the Jump Beacon if within range.
- 🔋 Requires ElectricCharge and Graviolium to maintain lock
- ⚓ Must be placed and activated in advance
- ⚓ Must be calibrated at destination in advance

---

## 🧠 Computer Systems – Jump Risks & Restrictions Reduction via Guidance

Specialized computer parts (like Quantum Astrogators or Navigational Cores) improve jump performance.

### Effects:
- 🧩 Configurable — Select the desired effect from the list of options. 
- 🔽 Optionally jump drift by a percentage (e.g. 50%)
- ✅ Optionally improves jump range through superior navigation calculations.
- ✅ Optionally allows jumping from occluded positions
- 🧩 Modular — stack multiple assist modules for additive benefit
- ✅ Jump Beacons **cancel the drift penalty** if the vessel jumps into range of an active beacon.
- ✅ Beacons restore **full jump accuracy**, even when targeting moons or planets.

## 🧩 Jump Recovery Optimizer

### Effects:
- ⏳ Reduces cooldown between jumps

## 🌍 Targeting Override Array

### 🎮 Gameplay Effect:
- ✅ Allows jumps to **moons and planetary surfaces**
- ⚠️ Introduces **positional drift penalty** or increased misjump chance
- 🔧 Best used when Jump Beacons aren't available at the target.
- 🚫 Does not reduce cooldown or eliminate drift on its own

---

### 🧠 Lore:
> Normally, jump drives avoid planetary gravity wells due to high field instability.  
> The Targeting Override Array forcefully synchronizes a jump solution to a planetary body — but at the cost of precision.  
> When used without proper compensation, the results can be catastrophic.  
> **Skilled pilots** and **field beacons** are strongly recommended.

---

### ⚙️ Suggested Mechanics (Optional for Implementation)

If `allowsOccludedJump = true`, consider applying the following mechanics in your jump engine code:

- 🌀 **Drift Penalty**:  
  Add a percentage increase to `driftRadius`:
  ```csharp
  driftRadius *= 1.5; // 50% greater inaccuracy

### 💣 Jump Risk Multiplier *(if you implement failure logic)*

Increase the chance of:

- ❌ Jump failure  
- ⚡ Energy backlash  
- 📍 Arrival offset far outside the intended target zone  

---

### 🔊 Warning Messages

Display contextual warnings when attempting risky planetary jumps:

- `"Warning: Jump Lock Degraded — Navigational Drift Expected."`
- `"Caution: Planetary Jump Lock Compromised. Engage Beacons or Risk Misjump."`

---

## 🔧 Module Configuration:
```cfg
MODULE
{
  name = WBIJumpAssistModule
  driftReductionPercent = 0
  cooldownModifier = 0.75 // Reduces cooldown by 25%
  allowsOccludedJump = false
}
```