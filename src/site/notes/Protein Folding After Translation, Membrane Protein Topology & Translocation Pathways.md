---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":19,"created":"2026-12-29T22:54:52.880+03:30","categories":["[[University notes]]"],"Review Status":false,"dg-publish":true,"tags":["AI"],"Studying":2.5,"permalink":"/protein-folding-after-translation-membrane-protein-topology-and-translocation-pathways/","dgPassFrontmatter":true,"ctime":"2026-12-29T22:54:52.880+03:30","mtime":"2026-12-29T23:02:10.260+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":19,"created":"2026-12-29","categories":["[[📋/University notes]]"],"Review Status":false,"tags":["AI"],"Studying":2.5}}
---

## Part 1: Chaperones, Chaperonins & the Anfinsen Principle

### 1. Two Points Where Folding Help Is Needed

**Co-translational (during translation):** As the ribosome synthesizes a polypeptide, hydrophobic residues emerging from the ribosomal exit tunnel are exposed to the aqueous cytosol. **Chaperones** bind the nascent chain the moment it exits the tunnel and guide it along a defined folding path, preventing premature or incorrect folding and preventing aggregation.

**Post-translational (after the full chain is made):** Chaperones can also act after the complete polypeptide is released from the ribosome.

### 2. Why Chaperones Are Needed: Hydrophobic Exposure

- Correctly folded, water-soluble proteins bury hydrophobic residues in their core and expose hydrophilic residues to water.
- If hydrophobic residues remain exposed to the aqueous environment (a misfolded or partially folded state), chaperones recognize this and act: they unfold the incorrect structure, using ATP hydrolysis, and give the chain another chance to fold correctly.
- **This cycle (bind misfolded state → unfold → release → refold) repeats until the hydrophobic core is properly buried and no longer exposed to water.** Only then is the structure considered "allowed" to stay folded.

```mermaid
flowchart LR
    A[Hydrophobic residues exposed to water] --> B[Chaperone binds the misfolded region]
    B --> C[ATP hydrolysis unfolds the incorrect structure]
    C --> D[Chain released, allowed to refold]
    D -->|Hydrophobic core still exposed| A
    D -->|Hydrophobic core correctly buried| E[Native fold reached]
```
*Figure: the chaperone binding/unfolding cycle described in Section 2 — it repeats until the correct fold is reached.*

### 3. The Anfinsen Principle

Noted in the lecture as the underlying justification for this whole system: **the final 3D fold of a protein is determined by its amino acid sequence**, not by the chaperone. Chaperones do not specify *how* a protein folds — they are not sequence-specific "molds." They only create permissive conditions (preventing aggregation, giving the chain time and protection) for the sequence-encoded native fold to be reached. This is why building an "artificial enzyme" by simply linking a few amino acids together (mimicking an active site) does not work — true enzyme folding requires the complete polypeptide, made by the ribosome from its full coding sequence, to fold according to its entire sequence.

### 4. Chaperonins: The "Faraday Cage" for Folding

A distinct class of chaperones — **chaperonins** — forms a large barrel-shaped/cylindrical chamber (in the lecture's analogy, a **Faraday cage**: a charged conductive shell that blocks external electric fields from affecting whatever is inside it).

- A misfolded protein is enclosed inside this chamber, and a lid closes over it.
- Inside, the protein is isolated from external electromagnetic and solvent influences that could interfere with folding, giving it an undisturbed environment to find its correct fold.
- Once correctly folded, the protein is released from the chamber.
- Named examples from the lecture: in bacteria, **GroEL/GroES**; in eukaryotes, chaperonins described as "**TRiC/CCT**" (transcribed in the lecture as resembling "Anfinsen cage" nomenclature).

### 5. Heat Shock Proteins (HSPs)

- **HSP70 and HSP90** are present in the cytosol and in organelle matrices (mitochondria, chloroplast).
- Under heat stress, misfolded/denatured proteins increase in the cell. **HSP genes are already "on" at baseline and further increase their expression (upregulation)** in response to heat, so that enough chaperone capacity exists to handle the surge of misfolded proteins and prevent them from tangling together and precipitating (aggregating).
- Functionally, HSPs repeatedly unfold incorrectly folded regions and hold the chain open, giving it further chances to find the correct fold — this is the general behavior of this chaperone class.

---

## Part 2: Transmembrane Protein Topology — Types I–IV

### 6. The General Problem

A transmembrane protein's final orientation (which terminus — N or C — ends up on which side of the membrane) is determined during insertion into the ER membrane, based on the properties of its **signal/anchor sequences** and the distribution of charged residues flanking them.

### 7. Type I Membrane Proteins

- Single-pass proteins. The N-terminus carries a **cleavable signal sequence**; after translocation and cleavage, the N-terminal region ends up in the ER lumen (eventually the extracellular/luminal side), and the C-terminus remains cytosolic.
- **Examples given:** Receptor tyrosine kinases (RTKs) — e.g. the insulin receptor and growth factor receptors — Glycophorin, and the LDL receptor.

### 8. Type II Membrane Proteins

- Single-pass proteins with an **internal, uncleaved signal-anchor sequence**. Orientation is reversed relative to Type I: the N-terminus stays cytosolic, and the C-terminus ends up extracellular/luminal.
- **Example given:** the Transferrin receptor (functions as a dimer).

### 9. The Signal/Stop-Transfer Sequence Rule (Charge Distribution)

The diagram in the notes shows how the same hydrophobic anchor sequence can adopt either orientation depending on the **distribution of positively charged residues** flanking it:

- The more positively charged end of the flanking sequence tends to stay on the **cytosolic** side ("positive-inside rule").
- This single rule explains why a Type I protein (signal cleaved, N-out/C-in) and a Type II protein (signal-anchor retained, N-in/C-out) are both possible outcomes of inserting a hydrophobic segment into the Sec61 translocon, depending only on where the charged residues sit.

### 10. Type IV Membrane Proteins — Multipass

- Proteins that cross the membrane multiple times, built from alternating pairs of **start-transfer** and **stop-transfer** sequences — each pair forms one membrane-spanning helix, and the chain zig-zags back and forth across the bilayer.
- **Named superfamily:** SPTMPs (seven-pass transmembrane proteins) — the **G-protein coupled receptor (GPCR)** superfamily, built from 7 transmembrane helices.
- **Examples given:** α- and β-adrenergic receptors.

### 11. GPI-Anchored Proteins — Not Transmembrane At All

- Some surface proteins are **not inserted into the membrane as transmembrane proteins** at all. Instead, after translation, their C-terminal hydrophobic transmembrane-like tail is cleaved off and replaced with a **GPI anchor (glycosylphosphatidylinositol)**.
- The GPI anchor structure (as drawn): a phosphoethanolamine bridge links the protein's new C-terminus to a glycan (sugar) core, which is attached to an **inositol** ring, which in turn is embedded in the outer membrane leaflet via its lipid (diacylglycerol/phosphatidyl) tail.
- GPI-anchored proteins are noted as being associated with **lipid rafts** (membrane microdomains enriched in cholesterol and sphingolipids).

### 12. All Four Topologies at a Glance
```mermaid
flowchart TB

    subgraph T1["Type I — cleaved signal"]

        direction TB

        A1["N-term — lumen / extracellular"] --> A2["membrane"] --> A3["C-term — cytosol"]

    end

  

    subgraph T2["Type II — signal-anchor, uncleaved"]

        direction TB

        B1["C-term — lumen / extracellular"] --> B2["membrane"] --> B3["N-term — cytosol, uncleaved"]

    end

  

    subgraph T4["Type IV — multipass, e.g. GPCR (7 passes)"]

        direction TB

        C1["Alternating start/stop-transfer sequences"] --> C2["Each pair forms one membrane-spanning helix"] --> C3["Chain zig-zags across the bilayer"]
    end

  

    subgraph GPI["GPI-anchored — not transmembrane"]

        direction LR

        D1["Protein C-term"] --> D2["phosphoethanolamine"] --> D3["glycan core"] --> D4["inositol"] --> D5["lipid tail in outer leaflet"]

    end
    
```
*Figure: side-by-side comparison of Type I, Type II, Type IV, and GPI-anchored topologies, drawn from Sections 7–11.*

---

## Part 3: Co-translational vs. Post-translational Translocation Across the ER / Bacterial Inner Membrane

### 13. SRP-Dependent (Co-translational) Pathway

- The **Signal Recognition Particle (SRP)** recognizes the hydrophobicity of a signal sequence as it emerges from the ribosome — **not a specific amino acid sequence**, but the general hydrophobic character of the signal.
- SRP binding **halts translation** (elongation arrest) until the ribosome-SRP complex docks at the SRP receptor on the ER membrane (or bacterial inner membrane).
- This is the **co-translational** pathway: translation and translocation happen simultaneously, threading the nascent chain directly into the translocon as it's made.

### 14. SRP-Independent (Post-translational) Pathway

- Some proteins are translocated **after** the full polypeptide is released from the ribosome.
- **Larger pre-proteins favor this SRP-independent, post-translational route** more than the co-translational route.
- Cytosolic chaperones (e.g., **SecB** in bacteria) keep the completed polypeptide in an unfolded, translocation-competent state until it reaches the translocon.

### 15. The Translocon Core and Accessory Factors

- The core protein-conducting channel is **Sec61** in eukaryotes, equivalent to the bacterial **SecYEG** complex (the main translocon, which also carries the signal peptidase activity needed to cleave cleavable signal sequences).
- **Sec62/Sec63** assist the SRP-independent (post-translational) pathway in the ER.
- **Sec71/Sec72** also assist the SRP-independent pathway.
- In bacteria, additional membrane-protein insertases — **YidC** and **SecDF** — play roles distinct from (though related to) the main SecYEG translocon in inserting/folding membrane proteins.
- Altogether, the notes count **roughly 4 translocation routes** across the co-translational/post-translational, SRP-dependent/independent distinctions.

```mermaid
flowchart TD
    A[Ribosome begins translating a signal sequence] --> B{Is the signal sequence's hydrophobicity recognized by SRP?}
    B -->|Yes: SRP-dependent| C[SRP binds, translation halts]
    C --> D[Ribosome-SRP complex docks at SRP receptor]
    D --> E["Translation resumes; chain threads directly into Sec61 / SecYEG (co-translational)"]
    B -->|No: SRP-independent, favored by larger pre-proteins| F[Full polypeptide released from ribosome]
    F --> G["Cytosolic chaperone keeps chain unfolded (e.g. SecB in bacteria)"]
    G --> H["Sec62/63 or Sec71/72 deliver the chain to the translocon (post-translational)"]
    E --> I["Core translocon: Sec61 (eukaryotes) / SecYEG (bacteria)"]
    H --> I
```
*Figure: the branch point between the co-translational (SRP-dependent) and post-translational (SRP-independent) routes described in Sections 13–15.*

### 16. Bacterial Post-Translational Transport: Sec vs. Tat

Two main **general** systems move completed/folded proteins across the bacterial inner membrane:

| System | Driving force | What it transports | Key components |
|---|---|---|---|
| **Sec pathway** | ATP hydrolysis | Unfolded proteins | **SecA** (functions as a dimer; drives translocation through SecYEG using ATP) |
| **Tat pathway** | Proton-motive force (H⁺ gradient) | **Fully folded** proteins | **TatA, TatB, TatC** — three core Tat proteins |

- **Tat substrates carry a signal sequence with a twin-arginine motif** (two consecutive arginine residues near the N-terminus) — this is the recognition feature that routes a protein to TatBC, which identifies it and hands it to the TatA translocon.
- Because the Tat system moves already-folded proteins, it cannot rely on ATP-driven threading (as Sec does for unfolded chains) — instead it uses the proton gradient directly as the driving force.

### 17. Clinical Example: *Yersinia pestis* (Plague) Secretion Systems

The lecture connected bacterial secretion-system biology to *Yersinia pestis* virulence factor delivery, and gave approximate fatality figures for the three clinical forms of plague:

1. **Pneumonic plague**
2. **Bubonic plague**
3. **Septicemic plague**

> ⚠️ **Flag for verification:** the specific percentages in the transcript audio were too garbled to transcribe reliably (the ASR output was largely noise at this point), so no numbers are reproduced here from that source. For reference, reliable sources (CDC, WHO, Merck Manual) report **approximately 30–60% mortality for untreated bubonic plague**, and **pneumonic and septicemic plague as almost invariably fatal (~100%) if left untreated** — all three forms, however, respond well to prompt antibiotic treatment. Please double-check your own recording/notes against these reference figures for the exact numbers your professor cited, since the transcript could not be trusted here.

---

## Key Takeaways for Learning

1. Folding help comes at two points: **co-translational** (chaperones catch the chain as it exits the ribosome) and **post-translational** (chaperones/chaperonins act on the completed chain).
2. The **Anfinsen principle** — sequence determines fold — is why chaperones only create favorable conditions; they never dictate the fold itself.
3. **Chaperonins** (GroEL/GroES-type barrels) isolate a misfolded protein in an enclosed chamber (the "Faraday cage" analogy) to let it fold without outside interference.
4. **HSP70/HSP90** are constitutively expressed and further upregulated under heat stress to handle a surge of misfolded proteins.
5. Membrane protein topology (**Type I–IV**, plus GPI-anchored proteins) is set by signal/anchor sequence cleavage status and the "positive-inside" charge-distribution rule.
6. Translocation across the ER/bacterial inner membrane splits into **SRP-dependent (co-translational)** and **SRP-independent (post-translational)** routes, built around the shared **Sec61/SecYEG** translocon core, with accessory factors (Sec62/63, Sec71/72, YidC, SecDF).
7. In bacteria specifically, **Sec** (ATP-driven, unfolded substrates) and **Tat** (proton-gradient-driven, folded substrates with a twin-arginine signal) are the two general post-translational transport systems — relevant to how pathogens like *Yersinia pestis* secrete virulence factors.

---

*Notes prepared for learning and understanding — ready for verification against reliable sources and eventual Anki carding with lab-core style. The Yersinia pestis mortality figures are flagged above and need your own confirmation from the original audio/your professor's stated numbers. Diagrams above are visual restatements of the text only — no new information was added.*
