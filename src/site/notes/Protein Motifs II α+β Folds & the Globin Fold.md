---
{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":24,"created":"2026-12-17T23:20:24.000+03:30","categories":["[[University notes]]"],"Studying":2,"tags":["AI"],"dg-publish":true,"Review Status":false,"Times read":"i","permalink":"/protein-motifs-ii-a-v-folds-and-the-globin-fold/","dgPassFrontmatter":true,"ctime":"2026-12-17T23:20:24.000+03:30","mtime":"2026-12-25T12:00:55.994+03:30","dg-note-properties":{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":24,"created":"2026-12-17","categories":["[[📋/University notes]]"],"Studying":2,"tags":["AI"],"Review Status":false,"Times read":"i"}}
---

## Two general properties of supersecondary motifs

- **Independence from sequence and evolutionary relatedness.** A single structural motif can show up in completely unrelated proteins — proteins with no evolutionary relationship and different amino acid sequences — because a given arrangement (e.g. helix-turn-helix, beta-alpha-beta) is simply one of the most thermodynamically stable and geometrically favorable ways for a polypeptide chain to fold in space. The motif recurs because of physics/geometry, not shared ancestry.
- **Relation to function.** Many motifs are purely structural and have no binding role of their own (e.g. the plain beta-alpha-beta unit). Others participate directly in a specific biological function — for example, creating a binding site for a ligand or a nucleotide cofactor (seen later in this note with the [[Rossmann fold\|Rossmann fold]]).

**All the motifs in this note, at a glance** (grouped exactly as the lecture grouped them — nothing added beyond what’s in the sections below):

```mermaid
graph TD
    SS["Supersecondary motifs"] --> A["All-α"]
    SS --> B["All-β"]
    SS --> AB["α+β"]
    A --> A1["Helix-turn-helix"]
    A --> A2["EF-hand"]
    A --> A3["bHLH"]
    A --> A4["Leucine zipper / Coiled-coil"]
    A --> A5["Four-helix bundle"]
    B --> B1["β-hairpin"]
    B --> B2["β-meander"]
    B --> B3["Greek key"]
    B --> B4["β-sandwich"]
    B --> B5["Jelly-roll"]
    B --> B6["β-propeller"]
    B --> B7["β-helix"]
    AB --> AB1["TIM barrel (β/α barrel)"]
    AB --> AB2["Rossmann fold"]
    AB --> AB3["β/α horseshoe"]
    AB --> AB4["Zinc finger"]
```

## All-α motifs (continued)

- **Helix-turn-helix (HTH)** (recap): two perpendicular α-helices joined by a short **turn**. The turn has to have a very specific geometry — a β-turn rotates the chain by exactly 180°, which is what lets the second helix sit at the correct angle to the first. HTH is one of the most common DNA-binding motifs, found in transcription factors of both bacteria and eukaryotes (e.g. homeodomain proteins), where it docks into the DNA major groove.
- **EF-hand:** also two roughly perpendicular α-helices — but this time connected by a **loop**, not a turn, so it’s technically a helix-loop-helix (HLH) arrangement (not to be confused with bHLH below). The loop between the helices is usually about 12 residues long and rich in acidic amino acids; this loop is the actual **Ca²⁺-binding site**, the way it is in calmodulin and troponin C.
	  - *Calmodulin example:* calmodulin has two structural lobes (an upper and a lower domain). Each lobe contains **two** EF-hand motifs, and each EF-hand binds **one** Ca²⁺ ion — so calmodulin can bind **four** Ca²⁺ ions in total.
	  - *Function:* calmodulin is a Ca²⁺-binding adaptor/second-messenger protein. It links intracellular Ca²⁺ signaling to cellular kinases called **CaM kinases** (“CaM” = the Ca²⁺–calmodulin complex). Calcium can act as a second messenger either directly or, more commonly, through binding calmodulin, which then activates CaM kinases; these kinases phosphorylate downstream target proteins, switching them on or off and propagating the Ca²⁺ signal into the cell.
- **bHLH (basic helix-loop-helix):** a helix-loop-helix motif, but with a wide, scissor-like opening angle between the two helices — geometrically quite different from the tight EF-hand HLH. The “basic” in the name refers to a basic ==(positively charged)== region that ==contacts DNA==. bHLH proteins have two functionally distinct regions: *a **basic region** (DNA-binding) and an **HLH region** (mediates **dimerization**). Both dimerization and DNA binding are defining features of this motif; examples include Myc and Max.*
- **Coiled-coil / Leucine zipper:** a wide-angle motif formed by two (or more) α-helices that wind around each other like the strands of a rope. A regular repeat of leucine residues every seventh position (a **heptad repeat**) drives this: because the repeat is every 7th residue rather than every 8th, each successive leucine is rotated slightly around the helix instead of stacking in a straight line, which is exactly what lets the leucines trace a shallow spiral down the helix and lets the two helices wrap around one another through hydrophobic (leucine–leucine) contacts.
	  - *Compared with bHLH:* the DNA-binding helices in bHLH are short and cannot coil around each other (too short, and not leucine-rich). The DNA-binding helices in a leucine zipper are **longer** and leucine-rich, so they both can and do coil into a true coiled-coil.
	  - Used by the same general class of proteins as bHLH — transcription factors that dimerize and then insert their paired helices into the DNA major/minor groove.
- **Four-helix bundle:** four α-helices packed together with an **α-up-and-down** topology: helices 1 and 2 run the same direction (both “up”) and are joined by a long **overhand loop**; helices 3 and 4 likewise run the same direction as each other (both “down”). The bundle packs around a hydrophobic core. This up-up-down-down topology is the hallmark of the major **cytokine/growth-hormone family** — growth hormone (GH), erythropoietin (EPO), interleukins such as IL-2 and IL-4 — and is also seen in myohemerythrin, an O₂-storage protein found in marine worms.

&#91;image: EF-hand Ca²⁺-binding loop\] #problem-need-to-ask 

&#91;image: Leucine zipper coiled-coil on DNA\] #problem-need-to-ask 

**bHLH vs. leucine zipper, side by side** (same comparison the lecture drew between the two):

| Feature | bHLH | Leucine zipper |
| --- | --- | --- |
| DNA-binding helix length | Short | Long |
| Leucine content | Not leucine-rich | Leucine-rich (heptad repeat) |
| Can coil around its partner helix? | No | Yes — true coiled-coil |
| Shared features | Dimerization + DNA binding | Dimerization + DNA binding |

## All-β motifs (continued)

- **β-hairpin:** the simplest all-β topology ("β-up-and-down"): two antiparallel β-strands connected by a short turn. Seen in e.g. bovine trypsin inhibitor and snake venom erabutoxin.
- **β-meander:** an up-and-down antiparallel arrangement of *more than two* strands, mostly connected strand-to-strand by turns — but, ==unlike a plain hairpin stack, some of its connections are longer loops rather than tight turns.==
- **Greek key motif:** four antiparallel β-strands in an up-and-down arrangement, but ==with one connection that **crosses over** to a non-adjacent strand instead of simply turning to its neighbor== — this crossover connection is what produces the zigzag path that resembles the ancient Greek “meander” key ornament. (Connections between strands are either simple **turns**, regular/uniform, or irregular **loops**/**crossover connections** — the latter give the chain more flexibility but aren’t as conformationally fixed.)
- **β-sandwich:** two β-sheets (each often a Greek-key or up-and-down arrangement of about four strands) packed face-to-face against each other. ==Because a β-sandwich is large and stable on its own, it is often classified as a full **domain** rather than just a motif== (e.g. fibronectin, 1TTG, 94 residues — built from a hairpin + Greek key).
- **Jelly-roll motif:** a variant where two four-stranded, Greek-key-style sheets are again packed face-to-face (like a β-sandwich) but with their own characteristic strand connectivity, giving the “rolled” topological path the motif is named for (e.g. satellite panicum mosaic virus, 1STM, 157 residues — built from Greek key + jelly roll).
- **Comparison of β-barrels #problem-need-to-ask :** the lecture compared three distinct ways of closing a β-sheet into a barrel — **up-and-down**, **γ-crystallin-like**, and **jelly-roll** — which differ only in how their strands are connected to each other, not in the fact that they all form a closed, cylindrical β-structure. A further real example of a simple up-and-down β-barrel is fatty acid binding protein (1HMS, 132 residues, 10 strands).

### β-propeller (β-blade) motif and β-helix motif

- **β-propeller / β-blade motif:** built from 4–8 (or more) four-stranded antiparallel β-sheets (“blades”), arranged radially around a central axis. Viewed from the top it looks like a pinwheel/propeller, with each blade visible as a separate wedge; viewed from the side it’s a short cylindrical stack. Example: the β-subunit of G proteins (a WD40-repeat propeller). Because it is large and independently stable, a β-propeller can be described as either a motif or a full domain.
- **β-helix (β-solenoid):** repeated β-strands arranged helically/spirally around a central axis, forming a coil. This is explicitly **not** a secondary structure in the usual sense — it’s a tertiary-level (third-order) structural arrangement built out of repeated β-strand secondary structure, the same way the coiled-coil is a tertiary arrangement built out of repeated α-helices.
	  - *Antifreeze protein examples:* one antifreeze protein was isolated from the larva of the insect *Choristoneura fumiferana* (the spruce budworm) — a dimeric, right-handed β-helical antifreeze protein. A second antifreeze protein, with the same general β-helix fold, was isolated from a mealworm beetle.

**All-β motifs at a glance:**

| Motif | Strand arrangement | Example from the lecture |
| --- | --- | --- |
| β-hairpin | 2 antiparallel strands, simple turn | — |
| β-meander | >2 antiparallel strands, up-and-down | — |
| Greek key | 4 strands, one strand crosses over to connect non-adjacent strands | Satellite panicum mosaic virus |
| β-sandwich | Two β-sheets packed face-to-face | Fibronectin |
| Jelly-roll | Two Greek-key sheets wrapped into a barrel-like roll | Satellite panicum mosaic virus |
| β-barrel (up-and-down) | Strands connected to nearest neighbor, closed into a barrel | Fatty acid binding protein |
| β-propeller | 4–8 similar 4-stranded blades arranged radially | — |
| β-helix | Strands coiled helically, triangular cross-section | Antifreeze proteins (spruce budworm, mealworm beetle) |

## α+β (βα) motifs

α+β motifs combine both helix and strand secondary structure in one unit. As a group they show the **greatest structural diversity**, and the largest number of enzymes and regulatory proteins are built around them.

### TIM barrel and Rossmann fold

- **TIM barrel (β/α barrel motif):** a β-α-β unit repeated **four** times, producing **8 parallel inner β-strands** forming a closed barrel, surrounded on the outside by **8 α-helices** #problem-need-to-ask . Named for **triose phosphate isomerase (TIM)**, a glycolytic enzyme that adopts this fold; the TIM barrel underlies many metabolic enzymes. Like the β-propeller, ==it is large and stable enough to be called either a motif or a full domain (“TIM-barrel domain”).==
- **Rossmann fold (β-α-β-α-β pattern):** formed from **two** repeats of the β-α-β unit, giving a central sheet of parallel β-strands flanked on both faces by α-helices. This fold provides the classic binding site for nucleotide cofactors — **NAD⁺, FAD, ATP** — in dehydrogenases and kinases #problem-need-to-ask. (This is a case where the motif itself *is* the binding site — see the function note at the top of this document.)

### β/α horseshoe motif and zinc finger motif

- **β/α horseshoe:** a repeat of β-α units — built from **leucine-rich repeats (LRR)** — that, instead of closing into a barrel the way the TIM barrel does, curves into an open, horseshoe-like shape: curved **parallel** β-sheets on the inside of the curve, α-helices arranged on the outside. Example: ribonuclease inhibitor; the same leucine-rich-repeat/horseshoe fold is also used by Toll-like receptors.
- **Zinc finger motif:** a small, very common motif, typically one β-hairpin plus one α-helix, held together by a single Zn²⁺ ion coordinated by conserved **cysteine** and **histidine** residues #problem-need-to-ask. It plays a key role in recognizing specific DNA (and RNA) sequences.
  - **Classic zinc finger (C2H2 type):** conserved cysteines and histidines bind zinc in a tetrahedral geometry; built from an antiparallel two-stranded β-sheet plus one α-helix. The repeating sequence motif is written **Cys2…His2** #problem-need-to-ask (two cysteines, then two histidines) — i.e. 2 β-strands + 1 α-helix, repeated 3–4 times in a row, with each repeat inserting into the DNA major groove.
	  - Both **Cys2…Cys2** and **His2…Cys2** sequence patterns are seen across different zinc-finger proteins; both are common variants of the same basic fold.
	  - *Example:* a DNA-binding protein with **three** zinc-finger repeats acts like a three-pronged structure, with each “prong” (each zinc finger) inserting into the DNA major groove. Depending on how this binding affects the gene nearby, it can either block (repress) or enhance (activate) transcription.

&#91;image: Classic C2H2 zinc finger: Zn²⁺ coordinated by conserved Cys/His\] #problem-need-to-ask 

**α+β motifs at a glance:**

| Motif | Pattern | Example from the lecture |
| --- | --- | --- |
| TIM barrel (β/α barrel) | (βα) repeated 8 times → inner parallel β-barrel surrounded by α-helices | Triose phosphate isomerase |
| Rossmann fold | (βαβ) repeated, parallel β-sheet sandwiched by helices | Nucleotide/dinucleotide-binding proteins |
| β/α horseshoe | Leucine-rich (βα) repeats curving into a horseshoe shape | Ribonuclease inhibitor |
| Zinc finger (classic C2H2) | β-hairpin + α-helix, held together by a Zn²⁺ coordinated by 2 Cys + 2 His | DNA-binding transcription factors (3-finger example) |

## Helix Globin Fold (HGF) and the hemoglobin/myoglobin oxygen story

### Structure of the fold

The Helix Globin Fold is built from **7–8 α-helices (labeled A through H)** connected by short loops. It’s seen in lysozyme, cytochromes, myoglobin, and each subunit of hemoglobin.

- Helices **E and F** form the front/open face of a **hydrophobic pocket** buried in the protein’s interior; helices **G and H** form the back wall of that same pocket.
- The **CD loop** (the loop between helices C and D) sits like a lid over the top of this pocket, limiting water access so the pocket can stay hydrophobic.
- The **heme group** — a flat, disc-shaped ring — sits inside this hydrophobic pocket, non-covalently bound.

### The heme iron and oxygen binding

The heme iron is coordinated by two histidines, named for their position on their helix:

- **His #problem-need-to-ask F8** (“proximal” histidine, 8th residue of helix F) — directly bonded to the iron at all times.
- **His E7** (“distal” histidine, 7th residue of helix E) — sits on the opposite face from His F8, near where O₂ binds, but does **not** directly bond the iron when oxygen is present.

&#91;image: Heme proximal (His F8) and distal (His E7) sites\] #problem-need-to-ask 

When no O₂ is bound (**deoxy**), the iron sits pulled slightly **out of the plane** of the porphyrin ring, toward His F8. When O₂ binds (**oxy**), the iron moves **into the plane** of the ring, shifting by about 0.4 Å — described in lecture as behaving like a tiny heartbeat, moving in and out of plane with every binding/release cycle. (This structural mechanism was worked out by X-ray crystallography — solving hemoglobin’s structure won its discoverer a Nobel Prize.)

### T-state and R-state

Hemoglobin/myoglobin exist in equilibrium between two conformations:

- **T-state (tense):** the deoxy conformation; the gap between the helices carrying His E7/His F8 is narrower; O₂ does not bind well here.
- **R-state (relaxed):** the oxy conformation; this gap widens, which is what allows O₂ to bind. **O₂ binds preferentially to the R-state.**

	&#91;image: T-state to R-state transition in hemoglobin\] #problem-need-to-ask ˆ

**The T-state ↔ R-state cycle, as described above** (built only from the facts already stated in this section — no new mechanism added):

```mermaid
flowchart LR
    T["T-state: tense / deoxy\nHis F8–Fe–His E7 bond intact\nFe pulled out of heme plane"] -- "O2 binds at the 6th coordination site" --> R["R-state: relaxed / oxy\nHis E7–Fe bond breaks\nFe moves into the heme plane"]
    R -- "O2 released" --> T
```

Each oxygen-binding/release cycle moves the protein between these two states.

### Myoglobin vs. hemoglobin: one subunit vs. four

Myoglobin is a **single-subunit** heme protein that stores O₂ in muscle. Hemoglobin is a **four-subunit** assembly (2α + 2β, "α₂β₂"), each subunit built like one myoglobin, that transports O₂ in blood.

### Hyperbolic vs. sigmoidal #problem-need-to-ask saturation curves

- **Myoglobin’s** O₂-saturation curve is **hyperbolic** — the mathematical signature of a single, non-cooperative binding site.
- **Hemoglobin’s** O₂-saturation curve is **sigmoidal** — the signature of **cooperative** binding across its four subunits.

Worked numeric example from the slides: at pO₂ = 100 torr (lungs), both proteins are essentially 100% saturated. At pO₂ = 20 torr (typical tissue), myoglobin is still about 80% saturated (it holds onto its O₂), while hemoglobin has already dropped to about 20% saturation (it has released roughly 80% of its O₂ to the tissue). If pO₂ falls further, to about 5 torr (very active muscle), myoglobin releases about half of its remaining O₂ (down to \~50% saturation) — this is myoglobin finally acting as the O₂ reserve of last resort — while hemoglobin by that point has already released almost all of its O₂ (down to \~2% saturation).

**Why this matters physiologically:** hemoglobin’s sigmoidal curve behaves like an on/off switch — a small drop in pO₂ across the physiological range (lungs → tissues) produces a large, efficient release of O₂. A hyperbolic curve, like myoglobin’s, doesn’t behave this way, which is exactly why myoglobin is suited to simply *storing* a reserve of oxygen rather than *transporting/exchanging* it the way hemoglobin does.

### DPG (2,3-BPG) and the Bohr effect

2,3-BPG (DPG) binds **hemoglobin only, not myoglobin** — it binds in the central cavity between the β subunits of deoxyhemoglobin, stabilizing the T-state.

> *A flagged note on the transcript here: the lecture states that DPG cannot cross the red blood cell membrane to other cells, and mentions a compound (transcribed as “inosine”) that speeds up the reactions that synthesize DPG inside the RBC. This passage was not fully clear in the audio, and the standard textbook route for DPG synthesis is the Rapoport–Luebering shunt off of glycolysis — take the “inosine” detail as uncertain rather than settled fact.* #problem-need-to-ask 

- **Rising DPG** (plus rising H⁺, rising pCO₂, rising temperature — conditions found in metabolically active **tissues**) shifts the saturation curve **right**, **decreasing** O₂ affinity — i.e. making it easier for hemoglobin to let go of O₂ where it’s needed.
- **Falling DPG** (plus falling H⁺, falling pCO₂, falling temperature — conditions found in the **lungs**) shifts the curve **left**, **increasing** O₂ affinity — making it easier to pick up O₂.

The same logic explains the comparison of dissociation curves for **exercising vs. resting muscle**: in actively exercising muscle, relative pO₂ drops further (toward \~5 torr), which is specifically the regime where myoglobin finally discharges its stored O₂, exactly as in the numeric example above.