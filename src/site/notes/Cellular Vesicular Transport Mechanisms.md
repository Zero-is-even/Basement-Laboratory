---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":25.26,"created":"2026-12-21T17:04:49.200+03:30","categories":["[[University notes]]"],"Review Status":false,"dg-publish":true,"tags":["AI"],"Studying":2.5,"permalink":"/cellular-vesicular-transport-mechanisms/","dgPassFrontmatter":true,"ctime":"2026-12-21T17:04:49.200+03:30","mtime":"2026-12-25T12:44:25.743+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":25.26,"created":"2026-12-21","categories":["[[📋/University notes]]"],"Review Status":false,"tags":["AI"],"Studying":2.5}}
---

> [!SUMMARY] **Lecture Overview**
> Intracellular trafficking relies on membrane-bound vesicles to move cargo between organelles and the plasma membrane. This process requires five main steps:
> 1. **Budding & Coat Assembly** (driven by small GTPases & adaptor proteins).
> 2. **Cargo Selection & Cage Formation** (via coat proteins like [[COPII\|COPII]], [[COPI\|COPI]], or [[Clathrin\|Clathrin]]).
> 3. **Scission / Pinching Off** (driven by [[Dynamin\|Dynamin]] GTPase).
> 4. **Uncoating** (exposing bare membrane lipids via [[HSC70\|HSC70]] or [[Synaptojanin\|Synaptojanin]]).
> 5. **Tethering, Docking, & Fusion** (guided by [[Rab GTPases\|Rab GTPases]], [[EEA1\|EEA1]], and [[SNARE Complex\|SNARE Complex]]).

---

## Overview of Vesicular Pathways

Cells transport materials directionally using specific coat proteins:

```mermaid
graph TD
    ER[Endoplasmic Reticulum] -->|Anterograde / COPII| Golgi[Golgi Apparatus]
    Golgi -->|Retrograde / COPI| ER
    Golgi -->|Anterograde / COPI| GolgiCisterna[Golgi Cisternae]
    TGN[Trans-Golgi Network] -->|Clathrin / AP-1| Lysosome[Endosome / Lysosome]
    PM[Plasma Membrane] -->|Endocytosis / Clathrin / AP-2| EarlyEndosome[Early Endosome]
    Melanocyte[Melanocyte TGN] -->|Clathrin / AP-3| Melanosome[Melanosome]
```

## The Three Primary Protein Coat Systems

Protein coats have two main layers:
- **Inner Layer (Adaptors)**: Binds directly to cargo receptors and membrane lipid tags.
- **Outer Layer (Structural Cage)**: Forms a flexible scaffold #problem-need-to-ask that bends the membrane into a sphere.

```mermaid
graph LR
    subgraph Cargo Selection & Coat Assembly
        Cargo[Cargo Molecule] --> CargoRec[Cargo Receptor]
        CargoRec --> Adaptor[Layer 1: Adaptor Complex]
        GEF[GEF Protein] -->|Activates| GTPase[Small GTPase: Sar1 / ARF1]
        GTPase --> MembraneAnchor[Membrane Tail Insertion]
        MembraneAnchor --> Adaptor
        Adaptor --> OuterCage[Layer 2: Outer Coat Cage]
    end
```

### Coat Protein Comparison Table

| Coat Type        | Transport Direction                                    | Small GTPase        | Layer 1 (Adaptor Layer)                                                                      | Layer 2 (Outer Cage)                                | Key Functions / Notes                                                                                                        |
| :--------------- | :----------------------------------------------------- | :------------------ | :------------------------------------------------------------------------------------------- | :-------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **[[COPII\|COPII]]**    | **Anterograde** (ER $\rightarrow$ Golgi)               | **[[Sar1 GTPase\|Sar1 GTPase]]** | **Sec23 / Sec24** #problem-need-to-ask (Sec23 binds Sar1; Sec24 binds cargo receptor motifs) | **Sec13 / Sec31** (Tetrameric structural units)     | Budding from ER exit sites; Sec13/31 stimulates Sec23 GAP activity to hydrolyze Sar1-GTP.                                    |
| **[[COPI\|COPI]]**     | **Retrograde** (Golgi $\rightarrow$ ER or intra-Golgi) | **[[ARF1 GTPase\|ARF1 GTPase]]** | **Coatomer Inner Complex** (Ret-2, Ret-3, Sec21, Sec26)                                      | **Coatomer Outer Cage** (Ret-1, Sec27, etc.)        | Recycles membrane components and misfolded proteins back to ER; 7-subunit coatomer complex.                                  |
| **[[Clathrin\|Clathrin]]** | **Endocytosis** & TGN $\rightarrow$ Lysosomes          | **[[ARF1 GTPase\|ARF1 GTPase]]** | **AP-1** (TGN), **AP-2** (Plasma Membrane), **AP-3** (Melanosomes)                           | **Clathrin Triskelions** (3 Heavy + 3 Light Chains) | AP-2 is a 4-subunit heterotetramer ($\alpha, \beta, \mu, \sigma$). Does not contain intrinsic GTPase activity for uncoating. |

### Structure of Clathrin Triskelions
- Each **triskelion** is a 3-legged structure made of **3 heavy chains** and **3 light chains**.
- The legs extend outward from a central **hinge/hub region**.
- Triskelions overlap at their leg/globular domain terminals to weave a geometric cage (built of pentagons, hexagons, or tetragons) surrounding the vesicle membrane.
#problem-need-to-ask find a diagram of this structure 
## The Phosphoinositide (PI) Lipid Code

> [!KEY-CONCEPT] **Membrane Identity Tags**
> **[[Phosphatidylinositol\|Phosphatidylinositol]] (PI)** lipids on the cytosolic membrane face are reversibly phosphorylated at positions 3, 4, and 5 of their inositol ring by specific **kinases** #problem-need-to-ask and **phosphatases**. These lipid species act as localized molecular beacons for recruiting coat adaptors and fusion proteins.

```mermaid
graph TD
    PI[Phosphatidylinositol - PI] -->|PI 4-kinase| PI4P["PI(4)P (TGN Marker)"]
    PI4P -->|PI 5-kinase| PI45P2["PI(4,5)P₂ (Plasma Membrane Marker)"]
    PI -->|PI 3-kinase| PI3P["PI(3)P (Early Endosome)"]
    PI3P -->|PI 5-kinase| PI35P2["PI(3,5)P₂ (Late Endosome / Lysosome Marker)"]
```

- **$\text{PI(4,5)P}_2$**: Highly concentrated on the plasma membrane. Recruits [[AP-2\|AP-2]] #problem-need-to-ask adaptor proteins for clathrin-mediated pinocytosis and phagocytosis initiation.
- **$\text{PI(3,5)P}_2$**: Marker for late endosomes and multivesicular bodies (MVBs). As endosomes mature, membrane invaginations form internal vesicles, and the lipid code converts from green-tagged $\text{PI(4,5)P}_2$ to orange-tagged $\text{PI(3,5)P}_2$. #problem-need-to-ask 

## Vesicle Scission #problem-need-to-ask & Uncoating Mechanics

### Scission by [[Dynamin\|Dynamin]] #problem-need-to-ask 
1. Once the clathrin coat fully forms around the budding bulb, a narrow membrane neck remains attached to the donor membrane.
2. **Dynamin** (a large monomeric GTPase) wraps around the vesicle neck in a helical ring.
3. GTP hydrolysis causes dynamin to undergo a mechanical constriction (twisting/squeezing), pinching the neck closed to cut the vesicle free (**fission/scission**).

### Uncoating (Removing the Protein Cage)
A vesicle **cannot fuse** with a target membrane while coated; the coat scaffold physically blocks fusion proteins.

- **Intrinsic #problem-need-to-ask Uncoating (COPII / COPI)**: Sec13/31 outer subunits act as GAP activators for Sec23, triggering **[[Sar1 GTPase\|Sar1 GTPase]]** #problem-need-to-ask to hydrolyze GTP $\rightarrow$ GDP. Sar1 retracts its hydrophobic tail from the membrane, causing the coat structure to collapse.
- **Chaperone-Mediated Uncoating (Clathrin)**:
  - **HSC70** (an ATPase chaperone) and co-factors **Auxilin** (or **GAK**) use **ATP hydrolysis** to peel away the clathrin triskelion cage.
  - **Synaptojanin** (a lipid phosphatase) hydrolyzes $\text{PI(4,5)P}_2 \rightarrow \text{PI(3)P}$ or $\text{PI}$, removing the lipid binding site for AP-2 adaptors, causing remaining coat fragments to detach.

## Tethering, Docking, & SNARE #problem-need-to-ask Membrane Fusion

```mermaid
graph TD
    A[Vesicle Uncoating] --> B["Tethering: Rab-GTP binds Tether (EEA1)"]
    B --> C["Docking: EEA1 Bends / Folds to Pull Vesicle Close"]
    C --> D["SNARE Assembly: v-SNARE + t-SNARE Interlock"]
    D --> E["Membrane Fusion: 4-Helix Bundle Zippering"]
    E --> F["SNARE Disassembly: NSF + α-SNAP + ATP"]
    F --> G["Recycling: v-SNARE Returned via Retrograde Vesicle"]
```

### 1. Tethering & Docking
- **[[Rab GTPases\|Rab GTPases]]**: Small G-proteins located on vesicle surfaces that designate organelle specificity.
- **Tethering Proteins (e.g., EEA1)**: Long, flexible fibrous proteins on the target membrane (e.g., Early Endosome Antigen 1). 
- **Mechanism**: Like casting a fishing line, EEA1 binds Rab-GTP on incoming vesicles from a distance. EEA1 then undergoes a conformational bend/hinge fold, reeling the vesicle in close to the target membrane.

### 2. The SNARE Complex & Fusion Mechanics
Membrane fusion requires overwhelming the repulsive negative charges between lipid bilayers.
- **[[v-SNARE\|v-SNARE]]** (Vesicle SNARE): Located on vesicle membrane (e.g., **VAMP** / **Synaptobrevin**).
- **[[t-SNARE\|t-SNARE]]** (Target SNARE): Located on target membrane (e.g., **Syntaxin** + **SNAP-25**).

> [!NOTE] **The Four-Helix Bundle**
> During docking, **1 helix from v-SNARE (VAMP)** interlocks with **3 helices from t-SNAREs** (1 from Syntaxin + 2 from SNAP-25) to form a tight **4-helix trans-SNARE bundle**. As the helices coil together like a spring ("zippering"), they mechanically force the two lipid bilayers together until they merge (**fusion**).

### 3. SNARE Disassembly & Recycling
- After fusion, all SNAREs reside in the same target membrane as a spent *cis*-SNARE complex.
- **NSF** (an ATPase) and **$\alpha$-SNAP** bind the spent complex and use **ATP hydrolysis** to uncoil the four helices.
- **v-SNARE Recycling**: The freed v-SNARE (VAMP) is packaged into a retrograde vesicle and shipped back to the donor compartment.
- **Kiss-and-Run Mechanism**: In rapid secretory events (such as neurotransmitter release at axon terminals), the vesicle forms a transient fusion pore, discharges cargo, and detaches immediately (*kiss and run*) without fully assimilating into the target membrane.

## Pathogen Exploitation & Medical Inhibitors

> [!KEY-CONCEPT] **Viral Entry & Fusion Blockers**
> Enveloped viruses (such as **HIV** and **Influenza**) possess surface viral fusion proteins that structurally mimic host SNARE complexes to fuse their viral envelope directly with host cell plasma membranes.

```mermaid
graph LR
    subgraph Viral Fusion Inhibition
        vSNARE[Viral Fusion Helix] --- tSNARE[Host Membrane Helix]
        Peptide[Synthetic Peptide Inhibitor] -->|Inserts Into Bundle| BlockedBundle[Blocked 4-Helix Assembly]
        BlockedBundle -->|No Zippering| NoFusion[Membrane Fusion Halt / Infection Prevented]
    end
```

- **Mechanism of Inhibition**: Synthetic peptide medications (~20 amino acids long) mimic the helical sequence of SNARE motifs.
- **Analogous Concept**: The professor described these peptide drugs as **"jamming a block of wood into tank treads."** The synthetic peptide slips between the forming viral fusion helices, preventing them from twisting into a functional 4-helix bundle. Without zippering force, viral membrane fusion is halted, stopping the virus from injecting its genome into the cell.
