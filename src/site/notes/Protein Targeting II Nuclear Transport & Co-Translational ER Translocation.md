---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":17.18,"created":"2026-12-26T07:54:00.000+03:30","categories":["[[University notes]]"],"Review Status":false,"Studying":2,"dg-publish":true,"tags":["AI"],"permalink":"/protein-targeting-ii-nuclear-transport-and-co-translational-er-translocation/","dgPassFrontmatter":true,"ctime":"2026-12-26T07:54:00.000+03:30","mtime":"2026-12-26T08:01:10.346+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":17.18,"created":"2026-12-25","categories":["[[📋/University notes]]"],"Review Status":false,"Studying":2,"tags":["AI"]}}
---

This note covers two consecutive Cellular & Molecular Biology sessions: (1) the Nuclear Pore Complex, karyopherins, and nuclear import/export signals, and (2) co-translational translocation into the ER — the signal hypothesis, SRP, the translocon, and the rules that determine a membrane protein’s final topology. It is built from your professor’s own lecture audio (including some heavily degraded recordings, flagged where relevant), your classmate’s slide photos, and your classmate’s typed notes — cross-checked against standard cell biology. It continues from your earlier [Protein Sorting & the Nuclear Pore Complex](https://claude.ai/artifact/9unEL8fo6GoXw4VFJ8g99k) note; a few basics (general destinations, passive-diffusion size limit) are briefly recapped here rather than repeated in full.

## 1. Recap: How Proteins Find Their Destination

Every protein needs to end up somewhere specific in or out of the cell: the cytosol, the nucleus, mitochondria, chloroplast (in plant cells), peroxisome, the ER/Golgi/secretory pathway, the plasma membrane, or the extracellular space. The extracellular space counts as a “destination compartment” for this purpose too, even though it isn’t a membrane-bound organelle, because secreted proteins still need a specific routing decision to get there.

**The targeting signal.** What tells a protein where to go is a **signal sequence** (also called a sorting sequence or signal/sorting sequence) — a short stretch of the protein itself that acts as an address label. Different destinations need different, specific signal sequences (e.g. a mitochondrial signal sequence is different from a nuclear one).

**Routing is one-way, usually.** Once a protein has committed to a destination and entered that compartment, it normally stays there for its functional lifetime — it isn’t shuttled back out, and it is eventually degraded and replaced by newly made protein. The one major exception is **the nucleus**: nuclear transport is explicitly two-way — proteins move both into and out of the nucleus (for example, when the nuclear envelope breaks down during mitosis and re-forms afterward, trapped proteins on the wrong side have to be re-sorted across the reassembled envelope in whichever direction gets them home).

**Two broad patterns of protein traffic**, which this note’s two sessions cover in detail:

- **Vesicular transport** — proteins ride inside membrane-bound vesicles that bud off a donor compartment and fuse with a target compartment (ER → Golgi → plasma membrane/secretion is the classic route; endocytosis brings material in the reverse direction). This is **not** restricted to proteins made at the ER: cytosolic proteins destined for organelles reached by vesicular carriers are included conceptually, though most of what is pictured in the lecture’s diagram is ER-to-Golgi-to-surface traffic.
- **Protein (non-vesicular) transport**, which splits further into:
  - **Gated transport** — through a selective channel that opens/closes; this is how the nucleus is reached, via the Nuclear Pore Complex (Section 2).
  - **Transmembrane transport** — the protein itself crosses a membrane through a protein-conducting channel, either **co-translationally** (threaded through while still being synthesized, as for the ER — Sections 7–12) or **post-translationally** (made free in the cytosol first, then imported after translation is complete, as for mitochondria, chloroplasts, and peroxisomes).

## 2. The Nuclear Pore Complex (NPC): Architecture

The nuclear envelope is two concentric membranes (outer and inner nuclear membrane) separated by the **perinuclear space**, which is continuous with the ER lumen (the outer nuclear membrane is literally continuous with the ER membrane). The two membranes fuse into one at hundreds of sites, and at each fusion site sits one **Nuclear Pore Complex (NPC)** — the only gateway between the cytosol and the nucleoplasm.

**Eight-fold symmetry.** Viewed from above (down the pore’s axis), the NPC shows a clear **8-fold symmetric** arrangement — essentially everything in it comes in multiples of eight. It is built from roughly 30 different **nucleoporin** proteins, assembled into a large complex of several hundred individual protein subunits.

**Four main rings**, stacked along the pore’s axis (professor’s description, matching the classic textbook cross-section, e.g. Alberts Fig. 9.24/9.25):

- **Cytoplasmic ring** — faces the cytosol.
- **Nuclear ring** — faces the nucleoplasm.
- Two **annular (luminal) rings** sandwiched between them, of slightly different diameters (one somewhat larger, one somewhat smaller) — these sit in the plane of the nuclear envelope membrane itself and form the pore’s central, narrowest constriction (the “waist”).

**Spokes.** The cytoplasmic ring, nuclear ring and the two luminal rings are not free-floating — they are laced together side-by-side by connecting protein elements called **spokes** (8 of them, matching the 8-fold symmetry), which hold the whole assembly together as one structural unit and give the central channel its hourglass-like profile (wider at the cytoplasmic/nuclear faces, narrower at the mid-membrane waist).

**Filaments extending from the rings:**

- **Cytoplasmic filaments** project from the cytoplasmic ring out into the cytosol (8 of them). These are the first point of contact for a protein complex arriving from the cytosol.
- **Nuclear filaments** project from the nuclear ring into the nucleoplasm (8 of them) and are bundled together at their distal ends by a **terminal ring** (also called the distal ring), forming a basket-shaped structure known as the **nuclear basket**.

**FG-repeat nucleoporins.** The central channel is lined with nucleoporins that carry repeated **Phe-Gly (FG) sequences** (“FG-repeats”). These FG-repeat regions are intrinsically disordered and fill the channel’s lumen; they’re the actual molecular surface that a transported protein complex interacts with as it crosses, independent of (and more specific than) the sequence of the cargo protein itself. Named examples that appear on the lecture’s slide (matching known cell-biology figures) include Nup170/Nup188, Nup155/Nup205, Nup2, Nup50, POM121, gp210, and Ndc1 — structural and FG-repeat nucleoporins positioned around the scaffold and channel.

**Pore size / passive vs. active transport.** Consistent with your earlier NPC note: small molecules and ions diffuse passively through the channel, but there’s a functional size ceiling for passive diffusion (\~9 nm). Anything larger requires active, signal-mediated transport, during which the channel can dilate considerably — the professor describes gold-nanoparticle experiments (detailed in Section 3) showing the pore can open to accommodate particles up to roughly 30 nm when coated with the correct transport signal, versus being blocked above \~9 nm with no signal.

![NPC.jpeg](/img/user/NPC.jpeg)

*From your classmate’s slide photo — matches the architecture described above (rings, spokes, filaments, basket) label for label.*

## 3. Karyopherins, the NLS/NES, and Why Recognition Is Active — Not Electrostatic

**Karyopherins** are the transport receptors that ferry cargo through the NPC. They come in two functional flavors:

- **Importins** — carry cargo *into* the nucleus.
- **Exportins** — carry cargo *out* of the nucleus.

Both exist as **α** and **β** subtypes (so you’ll see “karyopherin-α,” “karyopherin-β,” etc.). Traffic through the NPC’s central channel is genuinely **bidirectional** — the same pore handles both import and export, just with different signals and different karyopherin complexes recognizing them.

**Two different signal sequences, for two different directions:**

- **NLS — Nuclear Localization Signal**: required for a protein to be imported *into* the nucleus.
- **NES — Nuclear Export Signal**: required for a protein to be exported *out of* the nucleus.

A protein that needs to go in must carry an NLS; one that needs to come back out must carry a (different) NES. The professor notes that small proteins can diffuse through the NPC’s open spaces without needing a signal at all; it is mainly larger proteins that require these dedicated address sequences.

**What an NLS looks like.** The classic example given is a short stretch — on the order of 7–8 amino acids — containing residues with a **positive charge**, such as **lysine (Lys)** and **arginine (Arg)**. Unlike mitochondrial transit peptides (Section 4), an NLS is **not restricted to the N-terminus**: it can sit at the N-terminus, the C-terminus, or an internal position within the protein.

**Important clarification from lecture — this is NOT simple electrostatic attraction.** The professor explicitly corrects a natural-seeming assumption here: because the NLS is rich in positively charged residues, it’s tempting to picture it being drawn into the pore the way opposite electrical charges attract each other. The lecture is explicit that **this is not the mechanism.** Nuclear import/export is instead described as an **active process that depends on specific physical protein–protein interactions**: the karyopherin must physically recognize and bind the NLS (or NES) as a sequence-specific binding event, and the cargo–karyopherin complex must then make a further series of specific molecular interactions with the FG-repeat nucleoporins lining the channel (Section 2) in order to be allowed through. The positive charge of the NLS is, in this framing, almost incidental to *why* it works — what matters is that it is a sequence recognized by a specific receptor, not that it is electrically attractive to something in the pore.

> ⚠️ **Keep this distinct from Section 9.** Later in this note (signal peptides at the ER translocon), a *different* electrostatic mechanism — the **positive-inside rule** — genuinely does describe an electrostatic interaction, but in a completely different context (how a membrane-protein segment orients itself across the ER membrane during co-translational insertion). These are two separate processes in two separate locations (NPC nuclear import vs. ER translocon orientation) described in your two source materials, and your professor’s point here is specifically that *nuclear* import/export recognition is not that kind of mechanism. Don’t let the two blend together.

**Evidence: the gold-nanoparticle experiment.** To test what the pore actually allows through, researchers coated gold nanoparticles of known, controllable diameter with proteins — in some experiments carrying an NLS, in others not — and tracked them (including by electron microscopy) to see whether they entered the nucleus:

- **Without a targeting signal**, particles were blocked once they exceeded roughly the passive-diffusion limit (\~9 nm); they simply could not get through on their own.
- **With the appropriate signal (and the necessary protein–protein interactions in place)**, particles considerably larger — up into the tens of nanometers (the lecture cites figures in the \~30 nm range) — were able to cross, showing that the channel can dilate for an actively, correctly recognized cargo complex in a way it never does for an unsignaled particle of the same size.

This active transport costs energy — the lecture is explicit that moving a large, signal-bearing cargo through the NPC is an energy-requiring process, in contrast to the passive diffusion of small molecules through the same pore.

## 4. Signal Sequences: General Properties Across Destinations

**Sequential, not structural, motifs.** The professor stresses that these targeting/signal sequences work as **linear (sequential) motifs** — recognized directly from their amino-acid sequence — rather than as **structural (conformational) motifs**, which would require a specific 3-D fold (the way an antibody epitope can depend on tertiary structure). A signal sequence does create *some* local spatial arrangement that gets recognized, but not nearly to the extent of a fully folded structural motif; it’s recognized essentially linearly.

**N-terminal vs. C-terminal location.** Unlike the NLS (which, per Section 3, can sit almost anywhere in the protein), several organelle-targeting signals are positionally fixed:

- **Mitochondrial transit peptides** sit at the **N-terminus**.
- **Chloroplast transit peptides** (plant cells) also sit at the **N-terminus**. The professor notes that mitochondria and chloroplasts show clear structural similarities in their import machinery, and *infers* from this resemblance that their transit peptides should share some common underlying features — **this is explicitly flagged in lecture as an inference from structural similarity, not a directly cited fact**, so treat the mitochondria/chloroplast parallel as reasoning rather than a settled textbook statement.
- A worked example given for the **mitochondrial** transit peptide: a roughly **10-residue stretch** in which specific positions are consistently occupied by amino acids carrying a **positive charge** (the lecture highlights this charge pattern, shown in color on the slide, as functionally important for recognition during import — analogous in spirit, though not necessarily in detailed mechanism, to the NLS’s positive residues).

**Peroxisomal targeting signals (PTS1 and PTS2).** Two distinct peroxisomal signal sequences are described:

- **PTS1** — located at the **C-terminus**, a short motif the lecture gives as resembling **Ser–Lys–Leu (SKL)**-type residues.
- **PTS2** — located near the **N-terminus** (an internal/near-N-terminal amino-acid motif, distinct from PTS1).

**The start codon: Met vs. formyl-Met (fMet).** The first amino acid of any polypeptide corresponds to the start codon, but what that residue actually *is* chemically differs by domain of life:

- In **eukaryotes**, translation starts with a plain **methionine (Met)**.
- In **bacteria**, translation starts with **N-formylmethionine (fMet)** — methionine carrying a formyl group, needed for initiator-tRNA recognition by the bacterial ribosome. This formyl group is later **removed post-translationally** (by a deformylase), and in many cases the Met itself is also subsequently trimmed off — so a mature bacterial protein does not necessarily retain this residue.
- **Archaea**: the professor is explicitly **uncertain** here and says this needs to be looked up/confirmed rather than asserting it — his tentative guess is that archaea resemble eukaryotes (plain Met), but he does not commit to this as a verified fact in the recording. Flagging this honestly rather than stating it as settled.

## 5. KDEL and the ER “Open Prison”

Some proteins are permanent **residents of the ER** — they work there and have no function anywhere else. But vesicular transport doesn’t know that: bulk vesicular flow out of the ER carries *everything* in the ER lumen forward into the Golgi, cisterna by cisterna, all the way toward the far (trans) end of the Golgi stack, resident ER proteins included.

**The retrieval signal.** To correct this, ER-resident proteins carry a short C-terminal retrieval signal — referred to in lecture as the **KDEL-type sequence** — that is recognized in the Golgi and causes the protein to be packaged into a **retrograde (Golgi → ER) vesicle** and sent back to the ER, where it belongs and where it’s needed again.

**The “open prison” analogy.** The professor explicitly compares this to an **open prison** (“zendan-e baaz”): a KDEL-tagged ER protein is free to wander out of the ER along with the bulk flow — it isn’t physically restrained from leaving — but the retrieval system is arranged so that wherever it wanders to, it keeps getting caught and sent back, precisely because there’s no other compartment where it belongs or can usefully stay (just as an escaped inmate from an open-security prison has nowhere else to productively go and eventually ends up back inside). The point of the analogy is that **ER residency here is enforced by continual retrieval, not by preventing the protein from ever leaving in the first place.**

## 6. How We Know: The Genetic-Engineering Proof

How do we know a short signal sequence is actually what’s doing the targeting, rather than just correlating with it? The professor describes the classic genetic-engineering experiment used to prove this directly (consistent with the standard transplantation/chimeric-gene experiments in cell biology, e.g. Blobel-style signal hypothesis tests):

1. **Start from a known case.** Take a gene that is known to encode an ER-targeted protein, and identify within it the stretch believed to be the ER-targeting signal sequence (the lecture notes it needs a **hydrophobic domain** to be able to penetrate into the ER membrane/lumen — consistent with it being recognized by the ER-targeting machinery).
2. **Cut and splice (make a chimeric/recombinant construct).** That signal-sequence-encoding DNA segment is excised and genetically fused onto the front of a *different* gene — one encoding a protein that is **not normally sent to the ER**. This creates a recombinant (chimeric) gene: part of one gene deleted, a new part (the candidate signal) added in its place.
3. **Express it in cells and track it visually.** The chimeric construct is carried on a vector and introduced into cells. To make the outcome visible, the constructs are tagged with distinguishable markers (the lecture mentions color-tagging — e.g., one construct glowing green, a control glowing red) so that where each protein ends up inside the cell can be directly observed under the microscope.
4. **Read out the result.** If the spliced-in signal sequence is both **necessary and sufficient** for ER targeting, the chimeric protein should now be redirected into the ER, visualized as the tagged color accumulating in the ER rather than staying diffusely spread through the cytosol. This is exactly what is observed: the protein with the transplanted signal ends up in the ER; a construct lacking it (or a scrambled/control version) stays in the cytosol.
5. **Mapping the minimum requirement.** Having shown the signal works, researchers then tested **truncated versions** of it — removing residues from one end and seeing at what point ER targeting is lost — to map out the *minimum* length and composition the sequence needs to still function. Below a certain size (or outside a certain pattern), targeting fails; at or above it, targeting succeeds, regardless of which particular gene is carrying it. This is how the general, transferable “rules” for what counts as an ER-targeting signal (its length, the position of its hydrophobic stretch, etc.) were worked out — not just assumed from inspection, but confirmed by actually swapping the sequence into unrelated proteins and testing whether targeting could be conferred or lost.

## 7. Co-Translational Translocation: The Signal Hypothesis, SRP & the SRP Receptor

> 📌 A note on sources for Sections 7–12: the raw audio for this part of the lecture was very badly degraded (heavy filler, looping, and even nonsense ASR artifacts in the transcription). Where the audio was unusable, this section leans on your classmate’s clean typed notes, cross-checked against standard molecular biology (the signal hypothesis / co-translational translocation pathway, e.g. Alberts/Lodish-level). Nothing here is invented beyond what’s independently corroborated between the slide images and the typed notes; where only the garbled audio supports a specific detail, it isn’t included.

**Signal sequence vs. signal peptide — these are not synonyms.** A **signal sequence** is the general umbrella term for *any* sequence that marks a protein’s destination — it can be located anywhere in the protein, including the C-terminus. A **signal peptide** is more specific: it refers to a signal sequence that is (a) at the **N-terminus** and (b) subsequently **cleaved off** by a dedicated enzyme (signal peptidase) once it has done its job. So every signal peptide is a signal sequence, but not every signal sequence is a signal peptide.

**The charge pattern that sets orientation.** The region of the signal peptide closer to the protein’s N-terminus carries a more **positive** charge; the region farther from the N-terminus is more negative/neutral. This charge asymmetry is what determines which way the signal peptide sits in the translocon wall (detailed in Sections 8–9).

**SRP (Signal Recognition Particle) — structure.** SRP is a ribonucleoprotein: one RNA molecule plus six different proteins. The most functionally important of the six is **SRP54 (“P54”)**, which has two separate functional domains:

- One domain **recognizes the emerging signal sequence** and also binds the SRP RNA.
- The other domain **binds GTP** and is responsible for **binding the SRP receptor** on the ER membrane.

**Why translation slows down (but doesn’t fully stop).** When SRP binds the emerging signal sequence on a translating ribosome, it reduces the rate of translation elongation substantially — but it is **not an absolute, complete halt**. The analogy given is a traffic light that slows traffic down without stopping it dead: translation continues, just much more slowly, while the SRP–ribosome–nascent-chain complex is delivered to the ER membrane. This pause buys time for everything to dock correctly before the chain grows too long in the cytosol.

**The delivery mechanism, step by step:**

1. A free ribosome in the cytosol begins translating an mRNA as normal.
2. Once the signal sequence emerges from the ribosome’s exit tunnel, it is recognized and bound by **SRP**.
3. SRP binding (together with **GTP** bound in SRP’s other domain) slows elongation.
4. The whole complex — ribosome, nascent chain, and bound SRP — docks onto the **SRP receptor**, an integral ER-membrane protein.
5. The complex is then transferred from the SRP receptor to the **translocon** (Section 8); SRP and the SRP receptor do not themselves remain attached to the translocon.
6. **GTP hydrolysis** at this point releases SRP from the SRP receptor, freeing both to be reused for another round.
7. With SRP released, translation **resumes at its normal (fast) rate**, now feeding the growing polypeptide directly into the translocon channel.

**Energy source: GTP, not ATP.** The energy that drives this SRP-mediated delivery step specifically is **GTP hydrolysis** (both SRP itself and the SRP receptor are GTPases), not ATP — worth being precise about, since ATP is the energy currency for the analogous *post-translational* import pathways into mitochondria, chloroplasts, and peroxisomes.

```mermaid
flowchart TD
    A[Free ribosome translates mRNA in cytosol] --> B[Signal sequence emerges from exit tunnel]
    B --> C[SRP binds signal sequence + GTP]
    C --> D[Elongation slows sharply, but does not fully stop]
    D --> E[Complex docks onto SRP receptor on ER membrane]
    E --> F[Ribosome-chain complex transferred to translocon]
    F --> G[GTP hydrolysis releases SRP + SRP receptor for reuse]
    G --> H[Translation resumes at normal speed, chain feeds into translocon]
```

*This flowchart is just the 7 steps above redrawn — same facts, laid out in order.*

## 8. The Translocon (Sec61 Complex): Structure, Gates & the U-Shaped Hairpin

The **translocon** is the protein-conducting channel in the ER membrane that the ribosome docks onto once SRP has delivered it there (Section 7). It is built around the **Sec61 complex**, and functions as a passageway that can open toward the ER lumen, toward the cytosol (where the ribosome sits), or sideways into the lipid bilayer itself.

**Two gates:**

- A **lumenal (“bottom”) gate**, which is normally **closed**. Its job is to keep the ER lumen sealed off from the cytosol at all times *except* when a signal sequence has actually arrived and needs to pass through — this prevents the ER’s internal contents (and the permeability barrier of the ER membrane generally) from leaking or being compromised between translocation events. It opens specifically upon arrival of the signal sequence/ribosome complex.
- A **lateral gate**, which opens sideways, directly into the surrounding lipid bilayer. This is the exit used by hydrophobic transmembrane segments that are meant to stay embedded in the membrane rather than pass all the way through into the lumen (relevant for signal-anchor and stop-transfer sequences, Section 9).

**The U-shaped hairpin loop.** When the signal peptide enters the translocon, it doesn’t thread straight through nose-first — it inserts as a **U-shaped hairpin loop**, with its **N-terminal end staying on the cytosolic side** while the loop itself sits within the channel wall. Which way around this hairpin sits (i.e., which end ends up facing the lumen vs. the cytosol) is set by the **positive-inside rule**: the more positively charged end of the signal’s charge-asymmetric pattern (Section 7) is retained on the cytosolic face, drawn there by an electrostatic interaction with the translocon wall’s cytosolic-facing negative character. (As flagged in Section 3: this is a genuinely electrostatic mechanism, but it is a *different* process from NPC/NLS recognition — don’t conflate the two.)

Once positioned, the ribosome continues translating, with the growing polypeptide chain threading directly into the lumenal side of the channel; no separate energy source (like a pump) is needed to push the chain through — the act of translation/decoding itself provides the mechanical push, since the ribosome is essentially anchored (via the translocon) and mRNA is drawn toward it, rather than the ribosome moving along a stationary mRNA.

## 9. Three Topogenic Sequence Types

What happens to a translocating chain — whether it passes all the way into the lumen, or gets stuck as a membrane anchor — depends on which of three types of sequence is driving it at the translocon:

| Type | Also recognized by SRP like a signal peptide? | Cleaved by signal peptidase? | Role |
| --- | --- | --- | --- |
| **Signal Peptide** (= Start-Transfer sequence) | Yes | **Yes** — cut off the mature protein | Initiates transfer; the cleaved piece is not part of the final protein’s structure |
| **Signal-Anchor (SA) sequence** | Yes — behaves like a signal peptide for recognition/transfer-initiation purposes | **No** | Initiates transfer but stays permanently embedded as a **membrane anchor**, because it sits mid-protein (no N-terminal position) or simply lacks a cleavage site |
| **Stop-Transfer Anchor (STA) sequence** | N/A — acts during elongation, not at initiation | Not applicable (not cleaved) | **Halts** ongoing translocation and becomes a membrane anchor itself; after it exits laterally into the bilayer, the ribosome detaches from the translocon and the rest of the chain is made free in the cytosol |

**Why the Signal-Anchor isn’t cleaved.** A true Signal Peptide is only ever found at the very N-terminus of a chain, with nothing of the protein upstream of it — which is exactly the structural condition signal peptidase needs to cut it away cleanly. A Signal-Anchor sequence, by contrast, sits in the *middle* of the protein (there’s already protein sequence before it), so there’s no free end for signal peptidase to act on, and/or no actual cleavage site is present — it simply stays put as the protein’s membrane anchor.

**The positive-inside rule, again.** As in Section 8, whichever of these sequences is acting, the same electrostatic rule governs its orientation: the end of the sequence carrying the **more positive charge is retained on the cytosolic side**. This single rule, applied consistently to successive signal-anchor/stop-transfer sequences along a multi-pass protein, is what lets the cell build up consistent, reproducible membrane topologies (Sections 10–11).

## 10. The Rotation Rule & Single-Pass Topology (3 Cases)

**The rotation rule.** A membrane-spanning segment can only rotate (flip its orientation) **while it is still free and not yet wedged into the membrane**. Once a segment has actually inserted into the lipid bilayer, it is locked in place and cannot rotate independently anymore. So any rotation that is going to happen for a given segment must happen *before* that segment enters the membrane, and it rotates **as a whole, consistent unit** — you can’t rotate half of a transmembrane segment relative to the other half.

This rule is what makes a protein’s final topology predictable from its sequence of signals, and it’s also the key constraint behind the even/odd rule for multi-pass proteins in Section 11.

**For a single-pass (one transmembrane segment) protein, there are exactly three possible routes to a final topology**, depending on which sequence type is used and whether it rotates:

| Case | Sequence type | Rotates? | Cleaved? | Final topology | (Informal “Type”) |
| --- | --- | --- | --- | --- | --- |
| (a) | **Signal Peptide** + a downstream **Stop-Transfer Anchor (STA)** | No (signal peptide’s orientation is fixed by definition — N-terminus must go to the lumen) | Yes, the signal peptide is cleaved | N-terminus → **lumen**, C-terminus → **cytosol** | “Type I” |
| (b) | **Signal-Anchor (SA)**, no rotation | No | No | N-terminus → **cytosol**, C-terminus → **lumen** | “Type II” |
| (c) | **Signal-Anchor (SA)**, with reversed rotation (its charge pattern is the mirror image — more negative charge near the N-terminus instead of more positive) | Yes | No | N-terminus → **lumen**, C-terminus → **cytosol** | “Type III” |

**A key logical consequence worth internalizing:** A true Signal Peptide’s N-terminus can *never* end up on the cytosolic side — by definition, a signal peptide’s N-terminal end always goes toward the lumen. So:

- If you’re told the **final** topology has **N-terminus in the lumen and C-terminus in the cytosol**, it is ambiguous from that fact alone which mechanism produced it — it could be case (a) *or* case (c).
- But if you’re told the final topology has **N-terminus in the cytosol and C-terminus in the lumen**, it **must** be case (b) — no other case can produce that outcome, since a true signal peptide could never leave its N-terminus in the cytosol.

## 11. Multi-Pass (Polytopic) Membrane Proteins & the Even/Odd Rule

A protein that crosses the membrane more than once builds its topology by **alternating Signal-Anchor (SA) and Stop-Transfer Anchor (STA) sequences** along its length: SA → STA → SA → STA → …, each one flipping the chain’s orientation relative to the one before it, the way a thread sewn back and forth through fabric alternates sides.

**The even/odd rule (the single most important rule in this discussion):**

- An **even** number of membrane-spanning segments (2, 4, 6, …) → the N-terminus and C-terminus end up on the **same side** (both in the lumen, or both in the cytosol).
- An **odd** number of membrane-spanning segments (1, 3, 5, …) → the N-terminus and C-terminus end up on **opposite sides**.

**Worked examples:**

- **2 crossings:** N-terminus and C-terminus both end up on the **same** side — e.g., both in the lumen (or, depending on the starting orientation, both in the cytosol).
- **3 crossings:** N-terminus and C-terminus end up on **opposite** sides — either N-lumen/C-cytosol or N-cytosol/C-lumen, depending on which sequence type started the chain and whether that first segment rotated.
- **4 crossings:** back to the **same**-side outcome — N-lumen/C-lumen or N-cytosol/C-cytosol, depending on the starting orientation.

**Only the very first segment can ever be a true signal peptide.** If the mature protein’s N-terminus ends up in the lumen, it’s tempting to think any of the segments could have been the cleaved signal peptide — but that’s wrong for a multi-pass protein. Only the chain’s **very first** segment (the one closest to the true N-terminus of the nascent chain) can possibly be a genuine, cleavable, non-rotating signal peptide. Every segment after the first is, by the rotation rule (Section 10), unable to rotate independently once earlier segments are already membrane-embedded — so no internal segment can ever behave as a true signal peptide; internal segments can only be signal-anchor or stop-transfer-anchor sequences.

**The “logic of construction”:** because of this rotation constraint, the sequence of segment types down a multi-pass protein isn’t arbitrary — each new segment’s type and orientation is effectively dictated by the position and orientation of the segment immediately before it (SA forces the next to be STA, and vice versa, with the correct relative orientation falling out automatically). You can’t skip a segment or re-choose its type freely partway through the chain, because by the time a given point in translation is reached, every upstream segment is already locked into the membrane.

![Even.odd rule for protein targeting.jpeg](/img/user/Even.odd%20rule%20for%20protein%20targeting.jpeg)

*From your classmate’s typed notes (page 10) — this is the standard reference figure for the even/odd rule: trace segments 1–6 and check each N-/C-terminus against the rule above.*

## 12. Termination: What Happens When Translation Ends

Once the ribosome reaches a **stop codon**, a short, defined sequence of events wraps up translocation:

1. **Chain release.** The completed polypeptide chain detaches from the ribosome, and the ribosome itself detaches from the translocon.
2. **Signal peptidase cleaves.** A luminal enzyme, **signal peptidase**, cleaves the signal peptide away from the N-terminus of the (now complete, or still membrane-embedded) protein — this is the step that converts a Signal Peptide/Start-Transfer sequence from “attached” to “cleaved and gone” (Section 9).
3. **Lateral release of the cleaved signal peptide.** The translocon’s **lateral gate** opens toward the lipid bilayer and releases the just-cleaved signal peptide fragment directly into the membrane (rather than into the lumen or the cytosol).
4. **Degradation.** That released signal-peptide fragment is eventually degraded within the membrane; it has no further role.

**Where the finished protein goes next.** A fully translocated **soluble** protein ends up in the ER lumen and is now on the default **secretory pathway**: ER → Golgi → plasma membrane → exocytosis (unless it carries a retrieval signal like KDEL, Section 5, or another sorting signal that diverts it elsewhere). A useful topological fact to keep in mind throughout this whole pathway: the lumen of any vesicle budded from this system is topologically equivalent to **outside the cell** — anything that ends up inside a vesicle’s lumen is, in effect, already facing what will become the extracellular space once that vesicle fuses with the plasma membrane. This is also why a membrane protein’s lumenal-facing domains end up extracellular, and its cytosolic-facing domains stay cytosolic, all the way through the secretory pathway to the cell surface.

> 📌 Flagged for honesty: the audio around “the translocon becomes unusable for another ribosome until it resets / the ribosome has to find a new translocon for its next round” was too garbled to transcribe reliably. The general picture above (points 1–4) is solid, cross-checked against the clean notes and standard cell biology; this one extra detail about translocon re-use between rounds is mentioned in the recording but not included here with confidence.
