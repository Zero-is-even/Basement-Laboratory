---
{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":25.26,"created":"2026-12-22T10:23:02.078+03:30","categories":["[[University notes]]"],"Review Status":false,"tags":["AI"],"dg-publish":true,"permalink":"/hemoglobin-allostery-bohr-effect-and-statistical-ligand-binding-kinetics/","dgPassFrontmatter":true,"ctime":"2026-12-22T10:23:02.078+03:30","mtime":"2026-12-25T12:32:42.160+03:30","dg-note-properties":{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":25.26,"created":"2026-12-22","categories":["[[📋/University notes]]"],"Review Status":false,"tags":["AI"]}}
---

## The O2 Saturation Curve: Hemoglobin’s “Switch-On/Switch-Off” Behavior

On hemoglobin’s sigmoidal O2-dissociation curve, the professor’s key point is that a *small* change in the partial pressure of oxygen (pO2) across the steep middle part of the curve produces a *very large* change in % saturation — this is what distinguishes a cooperative protein from a simple (hyperbolic) one.

- **Units refresher (as given):** 1 mmHg (torr) pressure corresponds to 1/760 of a standard atmosphere, since 760 mmHg = 1 atm.
- **The comparison the professor draws:** picking two points along the curve’s steep region, a modest change in pO2 corresponds to hemoglobin’s saturation swinging from about 80% down to about 20% (the recording is degraded at exactly this point — he says both “\~3 mmHg” and “\~30 mmHg” for the pO2 span at different moments — so the precise number could not be pinned down with confidence; the qualitative point, a large saturation swing from a modest pO2 change, is standard and is what’s being illustrated). #problem-need-to-ask 
- **Why this matters physiologically:** because the curve is so steep in the middle, hemoglobin can behave almost like a switch — “switching on” (loading O2) in the lungs and “switching off” (unloading O2) in the tissues — over a narrow range of oxygen tension, rather than responding gradually. The professor calls this the *switch-on/switch-off* behavior, and relates the sigmoidal (S-shaped) curve directly to this cooperative mechanism.
#problem-need-to-ask find a chart of this curve
- **Contrast with a non-cooperative curve:** a hyperbolic curve (left-shifted, like myoglobin’s) has a shallower maximum slope — the same change in pO2 produces a much smaller change in saturation, so the protein doesn’t show this switch-like behavior. The professor specifically draws attention to the *steep-sloped portion* of the sigmoidal curve (not the upper or lower, shallow-sloped plateaus) as the region responsible for the cooperative “on/off” character.

**P50 shift with pH (the example given):** comparing two sigmoidal curves at different pH, the one at the more acidic pH reaches 50% saturation at a *higher* pO2 than the one at the more basic/normal pH — e.g., one curve reaches 50% saturation around a pO2 in the mid-20s-to-30s mmHg range, while the shifted (more acidic) curve needs a higher pO2 (around 40 mmHg) to reach that same 50% saturation. This shows a **decrease in O2 affinity** (the curve shifted right) at lower pH — the professor explicitly connects this to the Bohr effect, discussed next.

![Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

|  | Myoglobin | Hemoglobin |
| --- | --- | --- |
| Curve shape | Hyperbolic | Sigmoidal (S-shaped) |
| O2 affinity | Higher, more constant | Lower overall, variable with pO2 |
| Behavior | Responds to the muscle’s own O2 needs | Cooperative “switch-on/switch-off” response to O2 availability |
| Subunits | 1 (no quaternary structure) | 4 (α1, α2, β1, β2) |

## The Bohr Effect

Hemoglobin’s O2 affinity is reduced (its dissociation curve shifts right) in the presence of CO2 and protons (H+) — this is the **Bohr effect**.

**The physiological logic, as the professor lays it out:**

1. Metabolically active tissue produces CO2 as a byproduct of metabolism.
2. That CO2 is converted (via carbonic anhydrase) to carbonic acid, which releases protons — so **local pH near active tissue is lower** than in the lungs.
3. A lower pH **decreases hemoglobin’s affinity for O2**.
4. This is exactly what’s needed physiologically: near the tissues, where O2 needs to be *unloaded*, the lower local pH pushes hemoglobin to release O2 more readily. In the lungs, pH is comparatively higher (CO2/H+ is being exhaled/cleared), so affinity is higher and O2 loading is favored.

So CO2 and H+ work together, not independently — wherever CO2 is being produced, protons are too (both rise together with metabolic activity), and both push the curve the same direction.

**On the slides**, this is shown as the Bohr shift: lowering pH (e.g., from pH 7.4 to pH 7.2) shifts the O2-hemoglobin dissociation curve to the right, meaning hemoglobin “retains less O2” at a given pO2 under the higher-CO2/lower-pH condition found near respiring tissue. A companion slide generalizes this as the **left-shift/right-shift framework**: a *left shift* (increased O2 affinity) is associated with decreased 2,3-BPG, decreased \[H+\], decreased pCO2, and decreased temperature — conditions found in the lungs; a *right shift* (decreased O2 affinity) is associated with increased 2,3-BPG, increased \[H+\], increased pCO2, and increased temperature — conditions found in metabolically active tissue.

![1-Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/1-Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

```mermaid
flowchart LR
    A["Tissue metabolism"] --> B["CO2 production"]
    B --> C["CO2 + H2O to H2CO3\n(carbonic anhydrase)"]
    C --> D["H+ released\nlocal pH decreases"]
    D --> E["Hb affinity for O2 decreases"]
    E --> F["O2 unloaded to tissue"]
```

## 2,3-BPG (2,3-Bisphosphoglycerate)

**What it is:** 2,3-bisphosphoglycerate (2,3-BPG), also called 2,3-diphosphoglycerate (2,3-DPG) — the professor notes both names are used interchangeably for the same molecule. It is a glycolytic intermediate related to the normal glycolysis pathway (derived from a 1,3-bisphosphoglycerate-type intermediate in glycolysis, a side branch off the main pathway).

**Physiological role:** 2,3-BPG is produced naturally and binds hemoglobin in a way that *decreases* its affinity for O2 — i.e., it works alongside the Bohr effect (CO2/H+) to help hemoglobin release O2 more readily at peripheral tissues. Both effects (the Bohr effect and 2,3-BPG) push in the same direction and reinforce each other physiologically.

**Clinical relevance — stored blood for transfusion:** red blood cells (RBCs) in a blood bank continue to rely on glucose for glycolysis while in storage (refrigerated). Over time in storage, the available glucose is depleted, glycolytic flux slows down, and as a result **2,3-BPG levels in stored RBCs drop**. This matters because the purpose of a transfusion is for the transfused blood to deliver O2 to the recipient’s tissues — if 2,3-BPG is depleted, the transfused hemoglobin holds onto O2 too tightly and releases it less readily to tissues.

**The fix — inosine:** 2,3-BPG itself is a polar/charged molecule that cannot cross the RBC membrane, so it can’t simply be added directly to stored blood. Instead, **inosine** (a nucleoside) is used: inosine can cross the RBC membrane and, once inside, stimulates/boosts the cell’s production of 2,3-BPG via glycolysis. Inosine is mixed into the blood supply given to a recipient, alongside the transfusion, so that the RBCs being transfused are stimulated to regenerate their 2,3-BPG content — helping restore normal O2-unloading capacity in the transfused blood.

```mermaid
flowchart TD
    subgraph Fresh["Fresh RBC"]
        G1["Glucose available"] --> G2["Normal glycolysis"] --> G3["Normal 2,3-BPG level"] --> G4["Normal O2 unloading"]
    end
    subgraph Stored["Stored blood, over time"]
        S1["Glucose depleted"] --> S2["Glycolysis slows"] --> S3["2,3-BPG level drops"] --> S4["Hb holds O2 too tightly"]
    end
    S4 --> I1["Inosine added with transfusion"]
    I1 --> I2["Inosine crosses RBC membrane"]
    I2 --> I3["Stimulates glycolysis / 2,3-BPG production"]
    I3 --> I4["Normal O2 unloading restored"]
```

## Hemoglobin’s Quaternary Structure and the Evolutionary Origin of its Subunits

**Recap of the structural hierarchy** (from earlier in the course): secondary structure → motifs/supersecondary structure (e.g. helix-turn-helix) → **domains** (a motif only counts as a *domain* once it is stable enough to exist on its own — e.g. a helix-turn-helix motif alone is *not* stable enough to be a domain, but when two helix-turn-helix motifs pack together into a stable structural region, as in the calmodulin example given earlier, that packed unit *is* a domain) → **tertiary structure** (domains are the building blocks of tertiary structure; an isolated motif without stability is not considered part of tertiary-structure classification, only supersecondary structure, unless the motif itself achieves domain-level stability — as with the β-barrel, which is both a motif *and*, because it is independently stable, also counted as a domain) → **quaternary structure**, which is what hemoglobin’s four subunits represent.

**Quaternary structure in hemoglobin:** hemoglobin is built from four subunits — two α subunits (α1, α2) and two β subunits (β1, β2). Myoglobin, by contrast, has only one subunit/polypeptide chain and therefore **has no quaternary structure** — only up through tertiary structure.

**Evolutionary origin of the α and β subunits:** the professor presents this as an inferential/illustrative account (his own words: “this is something I’m inferring/reasoning through”) of how these subunits likely arose: an ancestral myoglobin-like gene is thought to have undergone gene duplication, giving two copies of the ancestral myoglobin gene; further rounds of duplication and divergence (through mutation accumulation over evolutionary time) gave rise to three lineages — one of which remained as myoglobin, while the other two diverged (through further mutations) into the α and β hemoglobin subunit genes. This is why the α and β subunits, despite amino-acid sequence differences accumulated from these mutations, still share the same **globin fold** and are considered to have descended from a common myoglobin-like ancestral gene.

**The HGF domain:** each subunit (both α and β) folds into the **heme-globin fold (HGF)** — referred to here as the HGF motif/domain — built from seven or eight α-helices (labeled A through H) arranged in a specific three-dimensional relationship to one another. Because this packed helical arrangement is stable on its own, it is counted as a domain (consistent with the domain-vs-motif distinction above). So each α subunit = one HGF domain, and each β subunit = one HGF domain.

*Illustrative only, as the professor framed it — not a rigorous phylogenetic tree:*

```mermaid
flowchart TD
    M0["Ancestral myoglobin-like gene"] -->|gene duplication| M1["Myoglobin gene"]
    M0 -->|gene duplication| M2["Ancestral hemoglobin-like gene"]
    M2 -->|duplication + divergence| A["alpha subunit gene"]
    M2 -->|duplication + divergence| B["beta subunit gene"]
```

## T-State vs. R-State: The Two Quaternary Conformations

Hemoglobin’s quaternary structure — i.e., how its four subunits (α1β1 and α2β2, treated as two dimers) are arranged relative to each other in space — exists in two distinct forms, shown side by side on the slide: the **T-form** (left) and the **R-form** (right).

- **T = Tense** (the compact/“squeezed” form)
- **R = Relaxed** (the more “open” form)

**The 15° rotation:** going from the T-form to the R-form, the α2β2 dimer rotates by about **15°** relative to the α1β1 dimer (i.e., relative to the axis defined by α1β1). This rotation changes the contact interface between the dimers: specifically, the contact area between (e.g.) α2 and β1 is larger/more extensive in the T-form than in the R-form — so **T-form is more tightly packed (more contact, more “squeezed”)** and **R-form is less tightly packed (less contact, more “relaxed”/open)**, which is consistent with the Tense/Relaxed naming.

**One subunit’s iron position (T vs. R):** looking at a single subunit’s heme pocket:

- In the **T-state (deoxy)**, the iron atom is pulled out of/below the plane of the porphyrin (heme) ring, displaced toward the proximal histidine (His F8, on helix F). The professor describes this as the iron being “pulled toward F8” and away from the heme plane — this is the conformation found when no O2 is bound.
- In the **R-state (deoxy)**, the iron is *also* displaced out of the heme plane toward F8, but to a *lesser* degree than in T-state — i.e., R-state can exist without O2 bound too, just with less iron displacement than T-state.
- When **O2 binds** (R-state, oxy), the iron is pulled essentially **into the plane of the porphyrin ring** (viewed face-on, the iron sits centered in the ring, with roughly equal heme “wings” on either side) — this is the R-state oxy-hemoglobin conformation.
- So: T-state deoxy-Hb and R-state deoxy-Hb are both possible (no O2 bound in either), and R-state oxy-Hb is the O2-bound form; the professor notes that, strictly, it would have been clearer for the textbook figure to be captioned “R-state deoxy” vs. “R-state oxy” for this specific comparison, since both panels being compared here are R-state, differing only in whether O2 is bound.

**The “breathing” analogy:** the professor compares the cycling between these iron positions (and the associated T↔R, oxy↔deoxy transitions) to a rhythmic, cyclical motion — like the up-and-down, back-and-forth rhythm of breathing (inhale/exhale) or a heartbeat — explicitly noting this is *only* an analogy for the cyclical nature of the motion, with no literal functional connection between hemoglobin’s conformational cycling and respiration/heartbeat mechanics.

![2-Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/2-Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

![3-Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/3-Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

![4-Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/4-Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

|  | T-state (Tense) | R-state (Relaxed) |
| --- | --- | --- |
| Dimer packing | More compact, more α1β2/α2β1 contact | Less compact, less contact |
| Relative rotation | Reference | \~15° rotated relative to T |
| Iron position (no O2 bound) | Pulled further out of the heme plane, toward His F8 | Pulled out to a lesser degree than T |
| Iron position (O2 bound) | (O2 cannot bind in T-form) | Essentially in-plane (R-state oxy) |
| O2 affinity | Lower | Higher |

## CO vs. O2 Binding: Why Carbon Monoxide Is Dangerous

The heme iron in Mb/Hb can bind either O2 or CO, but the protein environment makes a large difference in how much it discriminates between them.

**Free heme (no protein, no distal histidine):** CO’s intrinsic chemical preference is to bind iron “head-on” (linearly, along the axis perpendicular to the porphyrin ring plane), whereas O2 prefers to bind at an angle (bent/non-linear). On free heme (no steric constraint from a distal residue), CO can adopt its preferred linear geometry freely. As a result, **free heme binds CO about 10⁵ (100,000) times better than it binds O2** — a huge intrinsic preference for CO.

**The distal histidine (His E7) changes this:** in myoglobin/hemoglobin, the distal histidine (His E7, positioned on helix E, across the heme pocket from the proximal His F8 on helix F) sits right where a linearly-bound ligand would need to point. This forces **both** O2 and CO to bind at an angle (bent geometry) rather than linearly — O2 is already comfortable binding at an angle (that’s its natural preference), but forcing CO to bind at an angle as well goes against CO’s natural linear preference, so this geometric constraint **penalizes CO binding specifically**.

**Net effect of His E7:** this steric/geometric constraint from His E7 reduces CO’s binding advantage over O2 by roughly 500-fold (bringing the heme pocket’s intrinsic 100,000-fold CO preference down to about 200-fold) — i.e., the “kinked” binding topology imposed by His E7 favors O2 by about 100-fold relative to free heme, which (combined with the free-heme starting ratio) leaves CO still binding hemoglobin roughly **200–230-fold more strongly than O2** (the slide states “CO binding \~230-fold stronger than O2” as the final combined figure).

**Why this still matters clinically:** even though His E7 reduces CO’s advantage from 100,000-fold down to roughly 200–230-fold, that remaining advantage is still large enough that CO out-competes O2 for hemoglobin’s binding sites whenever both are present. This is also why CO poisoning is hard to reverse quickly: administering pure O2 increases the O2 available for breathing, but it cannot fully overcome a 200-fold binding disadvantage — CO remains bound to a large fraction of hemoglobin, oxygen that isn’t bound to hemoglobin can’t be delivered to tissues, and the patient can continue to suffer tissue oxygen deprivation and die even while breathing supplemental oxygen, because what matters is oxygen delivery to tissues via hemoglobin, not just oxygen availability in the lungs.

![5-Hemoglobin Allostery, Bohr Effect & Statistical Ligand-Binding Kinetics.png](/img/user/5-Hemoglobin%20Allostery,%20Bohr%20Effect%20&%20Statistical%20Ligand-Binding%20Kinetics.png)

| Binding environment | CO vs. O2 preference |
| --- | --- |
| Free heme (no distal His) | \~100,000-fold (10⁵) favors CO |
| Within Mb/Hb heme pocket (distal His E7 present) | \~200–230-fold favors CO |
| Net effect of distal His E7 | Cuts CO’s advantage by \~500-fold by forcing a bent binding geometry on both ligands |

## Switching to Ligand-Binding Thermodynamics

The professor now shifts from the descriptive biology of Hb/Mb to the general, quantitative treatment of **reversible binding between a protein (E) and a ligand (S)** — explicitly noting that the notation E + S ⇌ ES is being reused from enzyme kinetics purely as a familiar notation; there is **no enzymatic/catalytic meaning** intended here. E = any protein, S = any ligand/binding molecule (not necessarily a substrate); what matters is binding, not catalysis.

**Association constant (Ka):**

```latex
K_a = \frac{[ES]}{[E][S]}
```

The larger Ka is, the greater the binding affinity — a large Ka means that at equilibrium, \[ES\] is large relative to \[E\]\[S\], i.e. the equilibrium favors the bound complex.

**Dissociation constant (Kd):**

```latex
K_d = \frac{[E][S]}{[ES]} = \frac{1}{K_a}
```

The *smaller* Kd is, the *greater* the binding affinity — a small Kd means \[E\]\[S\] is small relative to \[ES\], i.e. the complex doesn’t readily fall apart, which also means strong binding. Ka and Kd are reciprocals of each other.

**Convention adopted going forward:** the professor notes that proteins in this topic are conventionally described using the **dissociation constant (Kd)**, not Ka — so from here on, affinity is read as: *smaller Kd = tighter/stronger binding*.

## Statistical Factors: Deriving the Macroscopic Binding Equation for a 4-Subunit Protein

*(Note: this derivation gets mathematically dense and the recording is degraded in places during the algebra — the final results below are internally consistent with each other and with the professor’s stated conclusion, but if your own notes show slightly different intermediate steps, trust your notes for the step-by-step arithmetic and use this for the overall logic and final formula.)*

### Setup and assumptions

Consider a protein with **4 identical, independent binding sites** for ligand S (like hemoglobin’s 4 subunits, but here treated completely generally — no cooperativity assumed yet). Two simplifying assumptions are stated explicitly:

1. **All 4 sites are identical** — each individual site has the same intrinsic (microscopic) affinity for S, called K0.
2. **The sites don’t influence each other** — a ligand binding to one site has no effect on the affinity of the remaining empty sites (no cooperativity). This also means it makes no difference whether the 4 sites are on one assembled tetramer or on 4 separate, independent copies of a single-site protein — the binding behavior is the same either way under these assumptions.

### Microscopic vs. macroscopic dissociation constants

The **microscopic** dissociation constant (K0) describes one specific site’s binding/release event. But experimentally, you can’t distinguish *which* site is occupied — you only observe the **macroscopic** (overall, population-averaged) state: how many ligands are bound, not which sites. This distinction matters because a partially-bound state (e.g., “1 of 4 sites occupied”) actually corresponds to **multiple possible microscopic arrangements** — the statistical factor is the number of distinct ways a given macroscopic state can be realized microscopically, and for 4 sites these counts follow the binomial coefficients:

| Ligands bound (i) | Statistical factor (ways) |
| --- | --- |
| 0 | 1 |
| 1 | 4 |
| 2 | 6 |
| 3 | 4 |
| 4 | 1 |

### The stepwise macroscopic dissociation constants

Working through the statistical-factor bookkeeping for each successive binding step (E+S↔ES, ES+S↔ES₂, ES₂+S↔ES₃, ES₃+S↔ES₄), the professor derives that the **macroscopic** stepwise dissociation constants (K1, K2, K3, K4) relate to the single intrinsic microscopic constant K0 as:

```latex
K_1 = \frac{1}{4}K_0 \qquad K_2 = \frac{2}{3}K_0 \qquad K_3 = \frac{3}{2}K_0 \qquad K_4 = 4K_0
```

**Why they’re not all equal to K0:** even though every *individual site* has the same intrinsic affinity K0, the apparent (macroscopic) affinity for each successive ligand differs because of how many statistically equivalent ways there are to reach vs. leave each state. The **first** ligand has 4 equivalent empty sites available to bind (favorable statistics → macroscopic K1 is *smaller* than K0, i.e. apparently tighter), while the **last (4th)** ligand only has 1 remaining empty site to fill but 4 ways to come back off (unfavorable statistics → macroscopic K4 is *larger* than K0, i.e. apparently weaker). Note that K1·K2·K3·K4 = K0⁴, consistent with these being purely statistical (not binding-affinity) effects — there is no real difference in site chemistry anywhere in this derivation, only bookkeeping of equivalent arrangements.

### The overall saturation equation (ν̄, “nu-bar”)

The professor defines **ν̄ (nu-bar)** as the average number of ligands bound per protein molecule:

```latex
\bar{\nu} = \frac{[ES] + 2[ES_2] + 3[ES_3] + 4[ES_4]}{[E] + [ES] + [ES_2] + [ES_3] + [ES_4]}
```

Substituting each \[ESᵢ\] in terms of \[E\], \[S\], and K0 (using the statistical factors and the stepwise constants above), the numerator and denominator both reduce — via the binomial expansion (1+x)⁴ = 1 + 4x + 6x² + 4x³ + x⁴, with x = \[S\]/K0 — to a remarkably simple final result:

```latex
\bar{\nu} = \bar{\nu}_{max}\cdot \frac{[S]}{K_0 + [S]}
```

where ν̄ₘₐₓ = 4 (the number of binding sites per protein). This is a **simple hyperbola** — the same hyperbolic shape as single-site binding, just scaled up by the number of sites.

**The key takeaway (explicitly stated):** whether a protein has 1 site, 4 identical independent sites on one assembled molecule, or 4 separate single-site protein molecules, the shape of the binding curve is the *same hyperbola* — only ν̄ₘₐₓ changes (1 vs. 4). This is the professor’s setup for next lecture, where this plain hyperbola will be compared against hemoglobin’s *actual* (sigmoidal, cooperative) binding curve — the difference between the two is exactly what the earlier assumption of “no interaction between sites” rules out, and what real cooperativity in hemoglobin will need to explain.

```mermaid
flowchart LR
    E["E\n4 empty sites — 1 way"] -->|"K1 = K0/4"| ES["ES\n1 bound — 4 ways"]
    ES -->|"K2 = 2K0/3"| ES2["ES2\n2 bound — 6 ways"]
    ES2 -->|"K3 = 3K0/2"| ES3["ES3\n3 bound — 4 ways"]
    ES3 -->|"K4 = 4K0"| ES4["ES4\n4 bound — 1 way"]
```
### Follow-up Session: Why the System Favors the More-Probable Macrostate, and the Pascal’s-Triangle Connection

This picks up exactly where the statistical-factor derivation above left off, with the professor re-deriving and then generalizing the same K1–K4 relationships.

**Re-confirmed values (consistent with above, no changes):**

```latex
K_1 = \frac{1}{4}K_0 \qquad K_2 = \frac{2}{3}K_0 \qquad K_3 = \frac{3}{2}K_0 \qquad K_4 = 4K_0
```

**The statistical-mechanics rationale for why the system “prefers” to move toward states with more microstates:** the professor draws an explicit analogy to statistical thermodynamics — a system (whether a binding equilibrium or a thermodynamic system generally) tends to move toward whichever macrostate corresponds to the _largest number of equivalent microstates_ (the most ways to arrange things that look the same at the macroscopic level), simply because that macrostate is the statistically most probable one. In thermodynamics this is the same logic behind the tendency toward disorder/maximum entropy: the most disordered macrostate is favored because it has the most microstates, not because “disorder” itself is a driving force. Applied here: going from E+S (1 microstate: all 4 sites empty) to ES (4 microstates: any one of the 4 sites filled) is statistically favorable — more ways to realize that macrostate — which is exactly why K1 comes out smaller than the intrinsic K0 (apparently tighter binding). Conversely, going from ES₃ (4 microstates) to ES₄ (only 1 microstate: all 4 sites filled) is statistically unfavorable, which is why K4 comes out larger than K0 (apparently weaker binding). This is a statistical/entropic effect only — the chemistry of each individual site never changes.

**Where the statistical factors (1, 4, 6, 4, 1) come from — Pascal’s triangle:** the professor shows this explicitly by building up the binomial expansion row by row. The coefficients of (a+b)ⁿ for increasing n are:

|   |   |   |
|---|---|---|
|n|Expansion|Coefficients|
|1|a + b|1, 1|
|2|a² + 2ab + b²|1, 2, 1|
|3|a³ + 3a²b + 3ab² + b³|1, 3, 3, 1|
|4|a⁴ + 4a³b + 6a²b² + 4ab³ + b⁴|**1, 4, 6, 4, 1**|

The row for n = 4 gives exactly the statistical factors (number of microstates) for a 4-site protein with 0, 1, 2, 3, or 4 ligands bound — confirming that the binding polynomial used to derive ν̄ is literally the binomial expansion of (1 + S/K0)⁴, with the statistical factors being nothing more than the corresponding binomial coefficients. This is the same (1+x)⁴ expansion used earlier to simplify ν̄ to the final hyperbolic equation — the professor is here showing explicitly where those coefficients come from, rather than treating them as a given.

_(A short connectivity issue interrupted the recording partway through this session — the professor paused and reconnected; no content appears to have been lost, as the re-derivation resumes consistently afterward.)_