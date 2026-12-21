---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":16,"created":"2026-12-18T22:31:00.000+03:30","categories":["[[University notes]]"],"tags":["AI"],"dg-publish":true,"Review Status":false,"permalink":"/protein-sorting-and-the-nuclear-pore-complex/","dgPassFrontmatter":true,"ctime":"2026-12-18T22:31:00.000+03:30","mtime":"2026-12-21T14:26:27.202+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":16,"created":"2026-12-18","categories":["[[📋/University notes]]"],"tags":["AI"],"Review Status":false}}
---

*Built from the lecture audio only — no slides were available for this session, so anything that would normally lean on a diagram is described in words, and any passage where the recording was unclear or cut out is flagged rather than guessed at.*

## The big picture: where proteins go, and how

Every protein made in the cytosol needs to “know” where it belongs. The lecture frames this as proteins having a **destination space**, and there are really only two kinds of destination:

- **Inside the cell, in a membrane-bound organelle** — the nucleus, mitochondria, chloroplast (in plants), the ER/Golgi system, peroxisomes, lysosomes, etc.
- **Outside the cell** — proteins that will be secreted. The extracellular space is treated as just another “compartment” a protein can be sent to.

**One-way vs. two-way traffic.** For most organelles, once a protein has committed to going in, it does not come back out — it stays and works there for its whole lifetime, until it’s degraded and replaced by a newly made copy. The one clear exception discussed is the **nucleus**: proteins can move both into and out of the nucleus (import *and* export), which is why the diagram in the lecture used a double-headed arrow only for nuclear traffic. (During mitosis, when the nuclear envelope breaks down, there’s a large-scale mixing of nuclear and cytoplasmic proteins; once the envelope re-forms, nuclear proteins that ended up in the cytoplasm have to be re-imported, and any cytoplasmic proteins trapped inside have to be exported back out.)

**Three ways a protein actually physically gets where it’s going** (this lecture builds on the vesicular-transport story from the previous session):

1. **Vesicular transport** — the protein is packaged into a membrane-bound vesicle (covered in detail in the previous session: COPI, COPII, clathrin, etc.) and carried from one compartment to another.
2. **Transmembrane transport** — the protein is threaded directly across a membrane through a channel/translocon, as happens entering the ER.
3. **Gated transport** — the protein passes through a large, selective gate/pore built into a double membrane. The two organelles described this way in the lecture are the **nucleus** (nuclear pore complex) and the **peroxisome**.

**The three modes, and their usual timing** (combining this section with the co-/post-translational section below):

| Mode | How the protein moves | Usual timing |
| --- | --- | --- |
| Vesicular transport | Packaged into a membrane-bound vesicle | Post-translational |
| Transmembrane transport | Threaded directly through a channel (e.g. into the ER) | Co-translational (occasionally post-translational) |
| Gated transport | Passes through a large selective pore (nucleus, peroxisome) | Post-translational |

## Co-translational vs. post-translational transport

A second, independent way to classify protein transport is by **timing**: does the transport happen *while* the ribosome is still making the protein, or only *after* the protein is completely finished?

- **Co-translational transport** — transport happens at the same time as translation. The classic example is a protein destined for the ER: a free ribosome in the cytosol starts translating, the growing chain (and the ribosome) gets directed to and docks onto the ER membrane, and the polypeptide is threaded through a channel into the ER lumen (or into the ER membrane) *as it is being made* — translation and translocation happen simultaneously. This is why rough ER looks “rough”: ribosomes are physically attached to its cytosolic face.
- **Post-translational transport** — the protein is made in full first (on a free ribosome in the cytosol), released, and *then* transported to its destination afterward. The lecture gives this as the rule for:
  - **Vesicular transport** — by the time a protein is packaged into a vesicle, it’s already a finished protein; the vesicle itself is what’s moving, so this is post-translational.
  - **Gated transport into the nucleus** — there are no ribosomes sitting at the nuclear pore, so a nuclear protein is made completely in the cytosol and only afterward imported through the pore.
  - **Transmembrane transport into mitochondria, chloroplasts, and peroxisomes** — same logic: these proteins are made on free cytosolic ribosomes and imported after translation is complete.

So a useful way to hold these two classifications in your head together: **ER entry can be co-translational (or, less commonly, post-translational if the signal is only recognized after the chain is finished)**, while **vesicular transport, nuclear import, and import into mitochondria/chloroplasts/peroxisomes are all post-translational.**

## Targeting signals: a protein’s “zip code”

How does a protein “know” where to go? Research has shown that most proteins carry a **short sequence** that acts as an address label, which is read and recognized by the sorting machinery. A protein needs this signal whether it’s headed co-translationally or post-translationally, and whether it’s leaving by vesicle, by gate, or by direct membrane crossing. The one exception the lecture calls out: **very small proteins can simply diffuse through the nuclear pore passively, without needing any signal at all** (see the size-selectivity section below).

**Nuclear localization signal (NLS)** — required to be imported into the nucleus.

- Made up of **basic (positively charged) amino acids**, with **lysine and arginine** given as the examples.
- Its position in the protein is **not fixed** — it can sit at the very N-terminus, at the very C-terminus, or somewhere in the middle of the sequence.
- Important distinction stressed in the lecture: an NLS is a **sequential motif**, not a **structural motif**. Unlike motifs such as the helix-turn-helix or zinc finger (which fold into one recognizable 3D shape), an NLS doesn’t need to adopt any particular fold — it’s recognized just by its amino-acid sequence/composition (a stretch of basic residues), not by a specific 3D structure.
- A protein that needs to leave the nucleus instead needs a different signal — the **nuclear export signal (NES)**.

**The nucleus’s two-way traffic, in one picture** (built only from what’s stated above — NLS for import, NES for export):

```mermaid
flowchart LR
    C["Cytosol\nprotein made here, carries an NLS"] -- "import through the NPC" --> N["Nucleus"]
    N -- "export through the NPC (needs an NES)" --> C
```

**Mitochondrial / chloroplast targeting signal.**

- Located at the **N-terminus** of the protein.
- Needs **positively charged amino acids at specific positions** within the signal, not just anywhere — the lecture stressed that the *spacing/position* of the charged residues matters, not only their presence. *(The exact position numbers given in the recording were unclear/garbled, so they’re left out here rather than guessed at — worth double-checking your own notes or the slides against this.)*
- Mitochondrial and chloroplast targeting signals were described as behaving similarly to one another.

**Peroxisomal targeting signal (PTS1).**

- Located at the **C-terminus** of the protein.
- Given explicitly in the lecture as the tripeptide **Serine – Lysine – Leucine (Ser-Lys-Leu)** — this matches the well-known PTS1 consensus (SKL) from the literature.

> A short aside from the lecture, not core content but explains something you’ll notice in any amino-acid table: single-letter amino acid codes aren’t random. Where the obvious letter was already taken by another amino acid, a “next-best” letter was assigned instead — e.g., **lysine** got **K** because **L** was already taken by leucine; **glutamine** got **Q** (chosen for its sound/shape association with G) because **G** was already glycine’s.

**All the targeting signals from this lecture, at a glance:**

| Signal | Sends the protein to | Position in the protein | What it looks like |
| --- | --- | --- | --- |
| NLS | Nucleus (import) | Anywhere — N-terminus, C-terminus, or internal | Cluster of basic residues (Lys, Arg); sequence-only, no fixed fold |
| NES | Nucleus (export) | — | A different sequence from the NLS |
| Mitochondrial / chloroplast signal | Mitochondria or chloroplast | N-terminus | Positively charged residues at specific positions |
| PTS1 | Peroxisome | C-terminus | Ser–Lys–Leu (SKL) |
| ER retrieval signal | Back to the ER (if it drifts into the Golgi) | — | A short C-terminal-type signal (confirm exact letters against your own slides/notes — audio was unclear) |

## The ER retrieval signal and the “open prison”

Some proteins are meant to live permanently in the ER (they’re ER-resident proteins), but because ER → Golgi vesicular traffic is constantly running, these residents can accidentally get swept along in vesicles toward the Golgi (moving from the cis side toward the trans side, cisterna by cisterna). Since they have no job to do in the Golgi, they need to be sent back.

- This retrieval signal (referred to in the recording as something like “KDEL” — the audio was not fully clear on the exact letters, so take the lecture’s own slide/notes as the authority on the precise sequence) tells the cell: *if this protein ever moves forward past the ER, return it to the ER.*
- The lecture used a vivid analogy for this: an **“open prison”** (*زندان درباز*) — like a minimum-security facility where an inmate is allowed to leave the building, but always comes back, because there’s nowhere else to go and the system is set up to return them. In the same way, an ER-resident protein can wander forward into the Golgi, but the retrieval signal guarantees it’s recognized and sent back to the ER rather than being allowed to continue down the secretory pathway.
- Of course, this only applies to proteins carrying this specific retrieval signal. A normal secretory protein (without it) does **not** get sent back — it continues on toward the plasma membrane/extracellular space as normal.

**How was this (and other signal sequences) actually proven?** The lecture described a classic experimental strategy using recombinant DNA / chimeric gene constructs:

1. Take the gene (or just the signal-coding region) suspected of carrying a targeting signal — e.g., the N-terminal signal sequence thought to be needed for ER entry.
2. Fuse it to a separate, unrelated reporter gene, so the construct expresses a chimeric (fusion) protein.
3. Introduce this construct into cells and express it, then look (by microscopy, using a color/labeling scheme) at whether the fusion protein actually ends up where the signal should send it — e.g., does it reach the ER or not?
4. By testing **truncated versions** of the candidate signal sequence (shorter and shorter fragments), researchers could narrow down the **minimum length** of sequence still sufficient to direct the protein correctly — for the ER signal, this pointed to a short hydrophobic stretch being the essential, sufficient core.
5. The same logic (test various lengths/sequences, see which one reproduces the expected targeting behavior) is how the specific boundaries of other targeting signals, including NLS-type sequences, were worked out experimentally.

## The nuclear pore complex (NPC): structure

**The nuclear envelope itself:**

- A **double membrane** surrounds the nucleus (an outer and inner membrane).
- Underneath the inner membrane sits the **nuclear lamina** — a meshwork of protein filaments that supports the envelope from inside, described as functionally analogous to the **cell cortex** that sits just under the plasma membrane.
- The **outer** nuclear membrane is continuous with the rough ER and has ribosomes attached to its cytosolic face; the **inner** nuclear membrane (facing the nucleoplasm) does **not** have ribosomes attached — which is consistent with nuclear import being strictly post-translational (there’s no co-translational route directly into the nucleus).

**The nuclear pore complex (NPC) itself** is the large protein assembly that spans both membranes wherever a pore exists, built with **8-fold symmetry**:

- In electron micrographs (viewed face-on, from above), the NPC appears built from **eight repeating units arranged in a ring**, like eight beads or links woven into a wreath.
- Looking at the complex from the side, it’s organized into roughly **four main ring-like layers**: one ring facing the cytoplasm, one ring facing the nucleoplasm, and two more rings in between (an inner, membrane-spanning portion). Each of these rings is itself built from eight copies of its component protein(s).
- The whole assembly is made of many individual proteins called **nucleoporins** — the lecture is clear that the “eight-fold” symmetry describes how the overall assembly is organized (built from repeating sets of 8), not that there are literally only eight different nucleoporin proteins.
- Projecting from this ring structure are protein filaments extending into both compartments:
  - **Cytoplasmic fibrils** extend out into the cytosol.
  - On the nuclear side, filaments are woven together into a basket-like structure called the **nuclear basket** (built from nuclear fibrils).
- Finger-like projections from the nucleoporins reach into the central channel; these are what actually perform the job of recognizing and selectively gating passing molecules (i.e., they’re the part of the complex directly responsible for the pore’s selectivity, discussed below).

**The NPC’s layered structure, from cytoplasm to nucleoplasm** (built only from the rings/fibrils/basket already described above):

```mermaid
flowchart TD
    CF["Cytoplasmic fibrils (cytosol side)"] --> CR["Cytoplasmic ring (8 subunits)"]
    CR --> IR["Inner / spoke rings — membrane-spanning (8 subunits each)"]
    IR --> NR["Nuclear ring (8 subunits)"]
    NR --> NB["Nuclear basket (woven nuclear fibrils)"]
```

## How selective is the pore? The gold-particle experiments

A key question the lecture raises: does a protein always need a signal (and energy) to get through the nuclear pore, or can some things just diffuse through freely?

- **Very small proteins can pass through the NPC by simple passive diffusion** — no signal sequence and no energy input required — as long as they’re below a certain size.
- This size limit was tested experimentally using **colloidal gold particles of different, controlled diameters**. Gold itself isn’t a protein, so to study transport, protein fragments (or other molecules) were **non-covalently adsorbed onto the gold particle’s surface** (just stuck on physically, no covalent bond needed) — this let researchers attach a targeting signal to the particle, or leave it bare.
- The coated gold particles were injected into the cytoplasm of cells; the cells were then fixed, sectioned, and examined by **electron microscopy** to see whether the gold particles had made it into the nucleus.
- The results:
  - Particles **smaller than about 9 nm** passed through the pore freely by passive diffusion — no signal, no energy needed.
  - Particles up to roughly **30 nm** could still get through, **but only if** they were coated with a targeting signal (i.e., actively recognized by the pore) **and** the process was supplied with energy — the pore itself can dilate/widen to let these larger, signal-bearing cargoes through.
  - Gold particles **larger than this upper limit did not pass**, even when carrying a signal sequence — at some point the particle is simply too large for the pore to accommodate, however it’s coated.
- So nuclear transport sits on a spectrum: tiny molecules diffuse through for free; larger ones need a signal and energy to be actively, selectively let through; and beyond a certain size, nothing gets through at all.

**Size-selectivity, at a glance:**

| Particle size | Needs a signal? | Needs energy? | Gets through? |
| --- | --- | --- | --- |
| Below \~9 nm | No | No | Yes — passive diffusion |
| \~9–30 nm | Yes | Yes | Yes — active, signal-mediated transport |
| Above \~30 nm | — | — | No, regardless of signal |

## Footnote: the start residue (formyl-methionine vs. methionine)

A short tangent from the lecture, worth keeping separate from the main sorting story:

- In **bacteria**, protein synthesis starts with a modified amino acid, **N-formylmethionine (fMet)**, not plain methionine.
- In **eukaryotes**, cytosolic protein synthesis starts with plain **methionine**.
- **Mitochondria and chloroplasts** were noted as following the **bacterial-style pattern (formyl-methionine)** for the start residue — consistent with their evolutionary origin as endosymbiotic bacteria, though the lecture itself didn’t dwell on the endosymbiotic explanation, just the pattern.
- This formyl group on the initiator methionine is a feature of initiation specifically, and is later removed; it’s not found on internal methionines elsewhere in the protein.
