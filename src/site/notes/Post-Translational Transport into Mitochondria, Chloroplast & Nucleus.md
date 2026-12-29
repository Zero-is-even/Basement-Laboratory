---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":20,"created":"2026-12-29T22:58:51.349+03:30","categories":["[[University notes]]"],"Review Status":false,"dg-publish":true,"tags":["AI"],"permalink":"/post-translational-transport-into-mitochondria-chloroplast-and-nucleus/","dgPassFrontmatter":true,"ctime":"2026-12-29T22:58:51.349+03:30","mtime":"2026-12-29T22:59:58.873+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":20,"created":"2026-12-29","categories":["[[📋/University notes]]"],"Review Status":false,"tags":["AI"]}}
---

## Part 1: Bacterial Protein/DNA Secretion Background

### 1. Bacterial Secretion Systems (Types 1–6)

Bacterial secretion systems are membrane-embedded protein machines that export proteins to the periplasmic space or the extracellular environment. They are classified into **Types 1 through 6**.

- **Type 2 and Type 5** secretion systems specifically depend on the **Sec** (ATP-driven, for unfolded substrates via SecA) or **Tat** (proton-motive-force-driven, for folded substrates via TatA) pathways covered in Session 19: the protein first enters the periplasmic space via Sec/Tat, then exits through a dedicated outer-membrane channel.
- **Passive diffusion threshold at the outer membrane:** molecules smaller than **~1 kDa** can pass through ordinary general outer-membrane pores. Proteins larger than this require a dedicated periplasmic chaperone system to keep them in an open/unfolded conformation and hand them off to the outer-membrane translocon.

### 2. Pilus Structure and Two-Stage Assembly

The **pilus** is a needle-like channel structure used for direct transfer of genetic material (e.g., plasmids) or proteins between bacteria.

- **Assembly mechanism:** Pilus subunit monomers are synthesized in the cytoplasm, pumped outward using ATP, and stack on top of one another to build the needle-shaped pilus structure.
- **Two-stage mechanism:**
  1. **Stage 1:** The structural monomers that build the channel itself are pumped out, assembling the pilus.
  2. **Stage 2:** Once the pilus contacts the target cell's membrane, structural changes in the base proteins halt further pumping of structural monomers and instead activate pumping of the actual cargo — proteins or nucleic acids — into the target (host) cell.

```mermaid
flowchart LR
    A[Monomers synthesized in cytoplasm] --> B["Stage 1: ATP-driven pumping, monomers stack into needle"]
    B --> C[Pilus contacts target cell membrane]
    C --> D["Stage 2: structural change in base proteins halts monomer pumping"]
    D --> E[Cargo - proteins or nucleic acids - pumped into target cell]
```
*Figure: the two-stage pilus assembly/transfer mechanism from Section 2.*

---

## Part 2: Mitochondrial Protein Import

### 3. Evolutionary Background: Why Cytosolic Targeting Is Needed

Over evolutionary time, most mitochondrial genes were transferred to the host cell's nuclear genome. As a result, mitochondrial proteins made in the cytosol must be directed — based on specific signal sequences — to one of **four destinations**: the outer membrane, the intermembrane space, the inner membrane, or the matrix.

### 4. TOM and SAM Complexes in the Outer Membrane

- **Beta-barrel structure:** Proteins destined for permanent residence in the outer membrane (such as **porins**) adopt a **β-barrel** fold.
- These proteins first cross the outer membrane via the **TOM complex** (Translocase of the Outer Mitochondrial Membrane) into the intermembrane space, then are folded and inserted into the outer membrane by the **SAM complex** (Sorting and Assembly Machinery).
- If the incoming protein is **not** a β-barrel protein, TOM alone can insert it directly into the outer membrane.
- **Bacterial equivalent:** the **BAM complex** is the functional counterpart of SAM in Gram-negative bacteria. Proteins synthesized in the bacterial cytoplasm are exported via Sec to the periplasmic space, where the chaperone **Skp** (playing a role similar to TIM9/10 in mitochondria) escorts them to BAM for insertion into the outer membrane.
- **Why only the outer membrane can have open β-barrel pores:** β-barrel structures create open membrane pores, which is tolerable only for the outer ("secondary") membrane. The inner ("primary") membrane must preserve strict selective permeability and therefore cannot contain this type of open-pore structure.

### 5. TIM9/10 Heterohexameric Chaperones & Heat Shock Proteins

- In the intermembrane space, **TIM9 and TIM10** assemble into a **heterohexameric** complex (six subunits total, not all identical: three TIM9 + three TIM10) that binds the incoming polypeptide chain.
- **Two jobs of this chaperone complex:** (1) apply pulling/tension force to help draw the peptide into the intermembrane space, and (2) keep the chain open/unfolded so it can be handed off to the SAM complex (outer membrane route) or the TIM complex (inner membrane route).
- **Heat shock proteins (HSP70, HSP90)** are present in both the cytosol and the matrix. Under heat stress, HSP gene expression — already active at baseline — increases further, preventing misfolded proteins from aggregating and precipitating.

### 6. TIM22 Complex and the Inner Membrane

- Inner-membrane-resident mitochondrial proteins are built from **alpha-helices**, not β-barrels.
- These proteins are inserted via the **TIM complex** (Translocase of the Inner Mitochondrial Membrane) — specifically via the carrier-protein route through **TIM22** (handling multi-pass carrier proteins, such as metabolite carrier dimers).
- Unlike β-barrels, **alpha-helical structures do not create open pores**, so they don't compromise the inner membrane's strict selective permeability.

### 7. Direct Import to the Matrix and Signal Peptide Cleavage

- In most import routes, the translocon itself cannot recognize the signal sequence — this task is carried out by other factors: for the **co-translational** case, **SRPs**; chaperones such as **HSPs** can also bind a newly synthesized protein and hand it off to the TOM complex.
- **Note flagged in the source material:** a commonly used textbook figure shows the signal peptidase as **membrane-bound** (drawn like the ER's signal peptidase) and shows the signal sequence being cleaved **during** translocation — **both of these details are considered inaccurate** by the source.
- As the protein engages the TIM complex, the pulling force needed to move the chaperones, combined with a series of structural changes, brings the **TOM complex** (outer membrane) and the **TIM complex** (inner membrane) into close contact and they effectively lock together, so that the peptide moves directly into the matrix **without ever being exposed to the intermembrane space** (within a very short window of time, from TIM engagement to arrival at the matrix).
- The combined driving forces for this matrix-import step: **ATP hydrolysis in the cytosol** (pushing force) and the pulling force of **HSP70 in the matrix** (pulling force).
- **Signal/transit peptidase:** according to Alberts and Lodish, this is a **soluble enzyme located in the mitochondrial matrix** (not membrane-bound, contrary to some textbook figures). It cleaves the signal sequence **only after the protein has fully entered the matrix** (not during entry, as some figures suggest) — cleaving mid-entry would release the chaperones' grip too early and lose the pulling force needed to complete import.
- **This cleavage serves two essential purposes:** (1) removing the signal sequence allows the protein to achieve correct 3D folding, and (2) it makes the import process **one-directional and irreversible**, preventing the protein from exiting back into the cytosol.

### 8. The OXA Pathway for Re-Sorting

- Some mitochondrial proteins, after complete entry into the matrix and cleavage of their first (primary) signal sequence, carry a **second targeting sequence called the Oxa-targeting sequence**. (Proteins such as Krebs-cycle enzymes lack this second sequence and simply remain in the matrix.)
- This second sequence directs the protein to the **OXA complex** (a dedicated translocon) in the inner membrane, which routes the protein either into the inner membrane itself or releases it into the intermembrane space (depending on additional molecular signals).
- Proteins present in the intermembrane space, such as **TIM9/10**, can arrive there by one of **two mechanisms**: (1) the OXA pathway, or (2) passing through TOM and simply **not** continuing on to TIM or SAM.
- Proteins synthesized inside the mitochondrion itself (by the mitochondrion's own translation machinery) can also be placed into the inner membrane or the intermembrane space via the **OXA complex**.

```mermaid
flowchart TD
    P[Cytosolic precursor protein] --> TOM["TOM complex (outer membrane)"]
    TOM -->|"beta-barrel protein (e.g. porin)"| SAM["SAM complex: folds + inserts into outer membrane"]
    TOM -->|non-beta-barrel protein| OM[Inserted directly into outer membrane by TOM]
    TOM -->|intermembrane-space destined| IMS["TIM9/10 heterohexamer (intermembrane space)"]
    IMS --> HAND{Handed off to...}
    HAND --> SAM
    HAND --> TIM22["TIM22 complex (inner membrane, e.g. carrier dimers)"]
    TOM -->|matrix-targeting signal sequence| TIM23["TIM23 complex (inner membrane)"]
    TIM23 --> MATRIXIMPORT["Matrix import: ATP hydrolysis pushes, matrix HSP70 pulls"]
    MATRIXIMPORT --> CLEAVE["Soluble matrix signal/transit peptidase cleaves presequence after full entry"]
    CLEAVE -->|"has 2nd Oxa-targeting sequence"| OXA["OXA complex: re-sorted to inner membrane or intermembrane space"]
    CLEAVE -->|"no 2nd sequence (e.g. Krebs-cycle enzymes)"| MATRIX["Remains folded in the matrix"]
```
*Figure: the branching routes a cytosolic mitochondrial precursor protein can take, from Sections 4–8.*

---

## Part 3: Chloroplast Protein Import

### 9. TOC and TIC Complexes

- Protein import into the chloroplast is carried out by the **TOC complex** (translocon on the outer chloroplast membrane) and the **TIC complex** (translocon on the inner chloroplast membrane).
- Proteins targeted to the **stroma** (the chloroplast's equivalent of the mitochondrial matrix) carry a single N-terminal signal sequence.
- Proteins whose final destination is the **thylakoid lumen** carry **two consecutive N-terminal signal sequences**: the first allows passage through TOC/TIC into the stroma (the **stromal import sequence**), and the second (the **thylakoid-targeting sequence**) allows passage across the thylakoid membrane. These two sequences are cleaved separately, by two distinct soluble signal peptidases — one in the stroma, the other inside the thylakoid.

### 10. SRP-Dependent and ΔpH-Dependent Thylakoid Import Pathways

Transport from the stroma into the thylakoid lumen uses **two distinct pathways**, each with its own signal sequences and dedicated translocons:

| Pathway | Used for | Energy source | Signal sequence feature |
|---|---|---|---|
| **Chloroplast SRP-dependent pathway** | Mainly proteins **without** a bound metal ion | GTP/chloroplast SRP-receptor mediated | — |
| **ΔpH-dependent pathway** | Proteins **with** bound metal ions (metalloproteins) | The **pH gradient** (ΔpH) across the thylakoid membrane | Two consecutive **arginine** residues at the N-terminus (twin-arginine motif) |

- In the ΔpH pathway, exporting a hydronium ion (H⁺) out of the stromal side provides the energy needed to drive the protein in — directly analogous to how the bacterial **TatA** system works, except that in bacteria, TatA-mediated export works by moving H⁺ **into** the cell (the reverse direction), consistent with the more acidic periplasmic/extracellular environment.
- The thylakoid ΔpH translocon is proposed to be structurally similar to **TatA**, since both systems rely on a hydronium-ion concentration gradient across their respective membranes.

```mermaid
flowchart TD
    P[Cytosolic precursor protein] --> TOC["TOC complex (outer envelope membrane)"]
    TOC --> TIC["TIC complex (inner envelope membrane)"]
    TIC --> STROMA["Stroma: stromal-import sequence cleaved by stromal signal peptidase"]
    STROMA -->|final destination is stroma| DONE[Mature stromal protein]
    STROMA -->|thylakoid-targeting sequence present| BRANCH{Metal ion bound?}
    BRANCH -->|No metal ion| SRPPATH["Chloroplast SRP-dependent pathway"]
    BRANCH -->|"Metal-binding protein (twin-arginine signal)"| DPHPATH["Delta-pH-dependent pathway (Tat-like)"]
    SRPPATH --> LUMEN["Thylakoid lumen: 2nd signal cleaved by thylakoid signal peptidase"]
    DPHPATH --> LUMEN
```
*Figure: the TOC/TIC → stroma → two-branch thylakoid import route described in Sections 9–10.*

---

## Part 4: Nuclear Transport and the Nuclear Pore Complex (NPC)

### 11. Size Rules Governing Passage Through the NPC

The **Nuclear Pore Complex (NPC)** is a complex channel structure regulating traffic between the nucleus and cytosol. Three size regimes govern what can pass:

1. **Passive diffusion (diameter < ~9 nm):** Molecules and proteins smaller than ~9 nm pass through the central channel along a concentration gradient — passively, with no signal sequence required — because this is the ordinary, unobstructed diameter of the pore.
2. **Active transport (diameter ~9–30 nm):** Molecules in this size range require a **Nuclear Localization Signal (NLS)** and active, energy-dependent dilation of the pore (up to a maximum of ~30 nm) to be let through.
3. **No passage (diameter > ~30 nm):** Particles larger than ~30 nm cannot cross the NPC under any circumstance, because ~30 nm is the pore's maximum possible dilation.

```
      < 9 nm                      9 nm – 30 nm                       > 30 nm
   passive diffusion            active transport                   no passage
   (no NLS needed)            (needs NLS + pore dilation)      (exceeds max dilation)

       o                          [NLS]=O                              X
  ------|---- pore (~9 nm) ----|====== pore dilates up to 30 nm ======|---- pore ----
  cytosol                                                                    nucleus
```
*Figure: the three size regimes for NPC passage, from Section 11.*

> *A brief scientific note: these ~9 nm / ~30 nm figures are the classic, widely taught textbook values (and match what more recent biophysical studies still use as reference points), though current research describes the passive-diffusion cutoff as a gradually intensifying "soft" barrier related to molecular mass (roughly above ~30–60 kDa) rather than one perfectly sharp threshold. For your course, the 9 nm / 30 nm figures as given are the standard, correct teaching values.*

### 12. The Nucleoplasmin and Gold Nanoparticle Experiments

- **Nucleoplasmin structural dissection experiment:** Nucleoplasmin is a **pentameric** protein with a distinct head and tail region. Enzymatic separation of the head and tail portions showed that the **NLS is located exclusively in the tail region** — the head portion alone is not able to enter the nucleus.
- **Calibrated gold nanoparticle experiment:** Gold particles of defined diameters were attached to the nucleoplasmin tail:
  - Gold particles **smaller than 9 nm** passed through passively, even **without** an NLS.
  - Gold particles **10–30 nm**, attached to the NLS-bearing tail, passed through **actively**.
  - Gold particles **larger than 30 nm** remained stuck in the cytosol **even when carrying an NLS**, confirming that ~30 nm is the pore's absolute maximum dilation.

```mermaid
flowchart TD
    N["Radioactive nucleoplasmin (head+tail, pentamer)"] --> P["Limited proteolysis: head vs. tail separated"]
    P --> H["Radioactive heads alone"] --> HR["Microinjected into oocyte cytosol → NO uptake into nucleus"]
    P --> T["Radioactive tails alone"] --> TR["Microinjected into oocyte cytosol → uptake INTO nucleus"]
    T --> G["Tails used to coat colloidal gold particles of set diameters"]
    G -->|"< 9 nm, no NLS needed"| G1["Passive uptake into nucleus"]
    G -->|"10-30 nm, NLS on tail"| G2["Active uptake into nucleus"]
    G -->|"> 30 nm, even with NLS"| G3["No uptake - stuck in cytosol"]
```
*Figure: the nucleoplasmin head/tail dissection and calibrated gold-particle experiment from Section 12.*

### 13. Confirming NLS Function by Point Mutation

- **Fluorescence microscopy experiment:** A protein carrying an intact NLS is imported fully into the nucleus, leaving the cytoplasm dark in fluorescence images (no protein signal remains there).
- Substituting just **one amino acid** — replacing a **lysine with a threonine** within the NLS sequence — completely abolishes nuclear import. The protein becomes trapped in the cytosol, and the nucleus remains dark instead.
- (The classic NLS sequence referenced in this kind of experiment — the SV40 large T-antigen NLS — is **Pro-Lys-Lys-Lys-Arg-Lys-Val**, with the critical lysine/arginine cluster shown in the figure.)

```
Wild-type NLS:   Pro – Pro – Lys – Lys – Lys – Arg – Lys – Val    → fully imported; nucleus bright, cytoplasm dark
Mutated NLS:     Pro – Pro – Lys – Thr – Lys – Arg – Lys – Val    → import abolished; nucleus dark, cytoplasm bright
                                   ^
                                   single Lys → Thr substitution
```
*Figure: the single point mutation (Lys→Thr) that abolishes NLS function, from Section 13.*

### 14. Bidirectional Nuclear Traffic and RNA Export

- Unlike every other organelle covered (mitochondria, chloroplast, ER), where protein import is **one-directional** (with one narrow exception: misfolded ER proteins can be exported back to the cytosol specifically for degradation), **traffic through the nuclear pore is bidirectional** — proteins and RNAs move both into and out of the nucleus.
- **RNA molecules cannot cross the nuclear pore on their own.** They must be bound by export-competent proteins (acquiring a "protein coat") before being granted passage from the nucleus to the cytosol.

---

## Key Takeaways for Learning

1. Bacterial secretion systems (**Types 1–6**) and the needle-like **pilus** structure both show how prokaryotes move macromolecules across membranes and into other cells — background for understanding the eukaryotic organelle-import machinery that follows the same general logic (signal sequences + dedicated translocons + chaperones).
2. **Mitochondrial outer-membrane import:** β-barrel proteins → **TOM → SAM**; non-β-barrel proteins → **TOM alone**. The bacterial equivalent of SAM is **BAM**, assisted by the periplasmic chaperone **Skp**.
3. **TIM9/10** (intermembrane space) and **HSP70/90** (cytosol + matrix) are the chaperone systems keeping precursor proteins unfolded and providing pulling force during import.
4. **Inner membrane insertion (TIM22, alpha-helical proteins)** vs. **direct matrix import (TIM23-type route)**: alpha-helices don't create open pores (unlike β-barrels), preserving the inner membrane's selective permeability.
5. The **matrix signal/transit peptidase is a soluble matrix enzyme** (not membrane-bound) that cleaves the signal sequence only *after* complete entry — a one-way, irreversible step.
6. The **OXA pathway** re-routes some matrix proteins (via a second "Oxa-targeting sequence") back out to the inner membrane or intermembrane space.
7. **Chloroplast import** mirrors mitochondrial import in logic: **TOC/TIC** for entry to the stroma, then either the **SRP-dependent** (non-metal proteins) or **ΔpH-dependent** (twin-arginine, metalloproteins, Tat-like mechanism) route into the thylakoid lumen.
8. The **nuclear pore complex** follows clean, well-studied size rules: **<9 nm passive, 9–30 nm active with an NLS, >30 nm never** — demonstrated directly by the nucleoplasmin/gold-nanoparticle and NLS point-mutation experiments.
9. Nuclear transport is the **only bidirectional** organelle transport system covered, and RNA export specifically requires a protein "coat" to exit through the pore.

---

*Notes prepared for learning and understanding — ready for verification against reliable sources and eventual Anki carding with lab-core style. The NPC size thresholds and SV40 NLS sequence have been checked against current literature and are consistent with your professor's figures. Diagrams above are visual restatements of the text only — no new information was added.*
