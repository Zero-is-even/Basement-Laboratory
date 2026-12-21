---
{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":23,"created":"2026-12-13T21:09:15.000+03:30","categories":["[[University notes]]"],"dg-publish":true,"Studying":2,"Review Status":false,"permalink":"/nuclear-rna-export-and-processing/","dgPassFrontmatter":true,"ctime":"2026-12-13T21:09:15.000+03:30","mtime":"2026-12-21T14:26:27.372+03:30","dg-note-properties":{"Course":"[[CMB I]]","Subject":["[[CMB]]"],"Professor":"[[Dr. Safarian]]","Session/s":23,"created":"2026-12-14","categories":["[[📋/University notes]]"],"Studying":2,"Review Status":false}}
---

Dec 13, 2026 · @Zero · Lecture notes built from class audio transcription (Azar 22) + slide images, cross-checked for accuracy

## 1. Export of Ribosomal Subunits (40S & 60S)

```mermaid
flowchart LR
    subgraph Nucleus
        pre40[pre-40S]
        pre60[pre-60S]
    end
    subgraph Cytoplasm
        s40[40S]
        s60[60S]
    end
    pre40 -->|CRM1/Exportin1 + RanGTP| s40
    pre60 -->|CRM1/Exportin1 + RanGTP| s60
    pre60 -.->|+ TAP/p15 NXF1/NXT1, 60S only| s60
```

Both the 40S (small) and 60S (large) ribosomal subunits are assembled in the nucleus (nucleolus) but must exit to the cytoplasm. The main export route for both is the **same Ran-dependent pathway already covered for mRNA**: **CRM1 (= Exportin1)** working together with **RanGTP**.

- In the slide, the 60S subunit's export is shown on the right, the 40S subunit's on the left.
- The complex that exits is described as a **"trimeric" (three-part) unit**: the cargo (ribosomal subunit) + the carrier molecule (CRM1/Exportin1) + RanGTP, all moving out together.

### Accessory pathway for the 60S subunit only

- For the 60S subunit specifically, there is an **additional, helper export route** that works through the proteins **TAP/p15** (also called **NXF1/NXT1**) — this can act either dependently or independently of the main CRM1/Ran pathway, assisting the export of the 60S component.
- No equivalent accessory pathway was shown for the 40S subunit in this slide.

### Why the 60S subunit needs a helper pathway (professor's reasoning)

- The 60S subunit is physically larger than the 40S subunit.
- Exporting it through the CRM1/Ran-dependent pathway alone would likely be **slower** than 40S export.
- Because the two subunits work together and must exit the nucleus in **matched numbers per unit time** (it would not make sense for one subunit to accumulate while the other lags), the 60S subunit's extra TAP/p15-dependent helper pathway exists to **speed up its export so it keeps pace with the 40S subunit**.

## 2. tRNA Export, Charging & Quality Control

tRNAs are another class of RNA made in the nucleus that must be exported. The slide shows two possible pathways, both Ran-dependent:

- **Exportin-t**: plays the same role for tRNA that CRM1 plays for ribosomal subunits/mRNA (the "CRM1-equivalent" for this cargo).
- **Another/alternative exportin** can also carry out this role for some tRNAs (a secondary route, alongside Exportin-t).

### Aminoacylation ("charging") — where it happens, and why it matters

Aminoacylation = attaching the specific amino acid to a tRNA, catalyzed by **aminoacyl-tRNA synthetase**. This step can occur in two different locations depending on the tRNA:

- **In the cytoplasm** (after export) — for tRNAs that have **no intron**.
- **In the nucleus** (before export) — for tRNAs that **do contain an intron**: these must first have their intron removed (spliced) inside the nucleus before they can be charged.

### This charging step doubles as quality control

Aminoacyl-tRNA synthetase only recognizes and charges a tRNA that has the **correct, complete, properly folded structure**. This means:

- A tRNA that is intact but **not yet processed** (intron still present) → cannot be charged → cannot exit the nucleus.
- A tRNA that was processed but **incorrectly** → also cannot be charged → also cannot exit.
- Only a correctly processed, properly folded, and successfully charged tRNA–amino acid complex is allowed to leave the nucleus.

After reaching the cytoplasm, the aminoacyl-tRNA synthetase separates from the tRNA and can return to the nucleus to repeat the process for other tRNAs.

### Species difference (explicitly noted in lecture)

- **Mammals**: intron removal (splicing) of tRNA happens **inside the nucleus** — this is why the nuclear charging/quality-control step described above is meaningful for intron-containing tRNAs in mammals.
- **Yeast** (and some other organisms): intron removal of tRNA happens **in the cytoplasm** — the reverse of mammals. This means yeast does not have the same nuclear quality-control stringency that mammalian cells have for intron-containing tRNAs, since these tRNAs can exit without first being spliced in the nucleus.

### Related: mRNA splicing and the lariat (right-side slide, for comparison)

- The spliceosome removes introns from mRNA (splicing); the excised intron forms a **lariat**-shaped structure.
- Some excised lariats can be **reopened and reused as RNA** in the cell; many others are simply degraded, since (in the professor's words) "no further process was designed for them."
- **hnRNP proteins** bind the mRNA throughout splicing and export: after splicing, the spliceosome and the excised lariat **remain in the nucleus**, while the spliced mRNA (still bound by hnRNP proteins) is exported to the cytoplasm (Fig. 9.51).

## 3. snRNA Processing, Export & Reimport Cycle

```mermaid
flowchart LR
    A["Pre-U1 snRNA (Pol II, nucleus)"] -->|"Export: PHAX/CBC/XPO1/RanGTP"| B["Cytoplasm maturation: Sm ring + SMN complex, cap to TMG, 3' trim"]
    B -->|"Reimport: Snurportin + Importin-b"| C["Cajal body (final maturation)"]
    C --> D["Nucleoplasm (spliceosome use)"]
```

snRNAs (small nuclear RNAs), together with bound proteins, form **snRNPs** (small nuclear ribonucleoproteins) — components used to build the spliceosome.

- Known types: **U1, U2, U4, U5, U6**.
- **U3 is NOT part of this group** — U3 is a **snoRNA** (small nucleolar RNA), a different story covered in Section 5.
- Transcription: **Pol II** transcribes U1, U2, U4, U5 (the same polymerase used for mRNA). **U6 is the exception — transcribed by Pol III.**

### The cycle (example: U1 snRNA)

1. **Pre-U1 snRNA** is transcribed by Pol II in the nucleus.
2. **Export to cytoplasm** via the Ran-dependent pathway, using the proteins **PHAX, CBC (cap-binding complex), XPO1 (= CRM1/Exportin1), and RAN** — the same category of machinery already described for other RNA export pathways.
3. **In the cytoplasm:**
   - **Sm proteins** bind at the Sm-binding site on the snRNA, forming a **heptameric (7-member) ring**. These are called "Sm proteins" (also referred to in lecture as the "Smith" proteins — the professor notes the coincidental-sounding name, abbreviated Sm).
   - Formation of this Sm ring is assisted by the **SMN complex** (includes SMN1, along with Gemin proteins — Gemin2, Gemin3, Gemin4, etc., also called "Gems"/"Geminins" in lecture) — the SMN complex helps load the Sm ring onto the snRNA.
   - **Cap hypermethylation**: the original m7G (monomethylguanosine) cap is converted into **m2,2,7G**, also called the **TMG cap (2,2,7-trimethylguanosine cap)** — i.e., a total of three methyl groups (one originally at guanine position 7, two more added at position 2).
   - **3′ end trimming**: a segment is also removed from the 3′ end of the snRNA.
4. **Reimport into the nucleus**: carried out by karyopherins — specifically **Snurportin** (shown smaller in the diagram, acting like the "alpha"-type partner) together with **Importin-β** (shown larger) — the professor draws the analogy to a classical alpha/beta karyopherin pair, with Snurportin filling the alpha-equivalent role here.
5. **Import destination**: first into the **Cajal body** (not directly into the general nucleoplasm) — final maturation modifications happen there (see Section 4).
6. From the Cajal body, the mature snRNP is released into the **nucleoplasm** for its actual function: participation in the **spliceosome** (labeled "splicing" on the diagram's blue pathway).

### Key point emphasized in lecture

This Ran-dependent snRNA export-and-reimport cycle closely parallels the general export logic already covered for mRNA and tRNA — the same categories of players recur (RanGTP, specific exportins/importins, cap-binding proteins), just applied to a different RNA cargo each time.

## 4. Cajal Bodies (CBs) and Gems

The nucleus contains organelles, but **none of them have a membrane** (unlike cytoplasmic organelles). This is an important distinction the professor emphasized: "nucleus has organelles, but no membrane-bound organelles."

- The **most famous** membrane-less nuclear organelle is the **nucleolus** (site of ribosome synthesis, Pol I transcribes most rRNAs there).
- Another membrane-less nuclear body is the **Cajal body (CB)**, often paired with **Gems** (named for the "Gemin" proteins) — together sometimes called the **"Cajal body–Gem complex."**

### Pronunciation note (from lecture)

"Cajal" is a Spanish name; the "j" is pronounced like Persian خ (a sound roughly between "kh" and a guttural "h"). English speakers who can't produce that sound pronounce it closer to "y," giving "Cajal" ≈ "Kayal" in English, versus the original Spanish ≈ "Kahal."

### Function

- The Cajal body/Gem complex is where **snRNAs complete their final maturation** after their cytoplasmic processing steps (Sm ring assembly, cap hypermethylation, 3′ trimming — Section 3) and before release into the nucleoplasm for spliceosome use.
- It also plays a role in **snoRNA processing/maturation** (Section 5) — specifically for the C/D-box class of snoRNA proteins, which pass through the Cajal body before reaching the nucleolus.
- This complex is one of several non-membranous nuclear bodies, with the nucleolus being the best known and the Cajal body/Gem complex being another.

## 5. snoRNA Processing & Ribosome Biogenesis

```mermaid
flowchart LR
    subgraph HACA["H/ACA box pathway"]
        H1["Cytoplasm: Dyskerin, Gar1p, Nop10p, Nhp2p"] --> H2[Nucleolus]
    end
    subgraph CD["C/D box pathway"]
        C1["Cytoplasm: Fibrillarin, Nop56p, Nop58p"] --> C2["Cajal body"] --> C3[Nucleolus]
    end
```

snoRNAs (small nucleolar RNAs) are used in building ribosomal components inside the nucleolus. The RNA + its bound proteins together form **snoRNPs** (small nucleolar ribonucleoproteins, sometimes read aloud as "snorps"), used for ribosome synthesis.

### Two sequence classes of snoRNA, each with its own proteins and its own route

| Class | Associated proteins (named in slide) | Pathway |
| --- | --- | --- |
| **H/ACA box** (shown in red) | Dyskerin, Gar1p, Nop10p, Nhp2p | From cytoplasm → nucleus → **directly to the nucleolus** (no detour through the Cajal body) |
| **C/D box** (shown in green) | Fibrillarin, Nop56p, Nop58p | From cytoplasm → nucleus → **first into the Cajal body/Gem complex** for further processing → only then into the nucleolus |

- Both classes, after their respective protein-binding steps, must undergo further processing/maturation before they are usable in the nucleolus.
- In the slide diagram, a **red arrow** shows proteins moving from the cytoplasm into the Cajal body/Gem complex, and a **green arrow** shows the subsequent movement from there into the nucleolus — illustrating that import of some proteins needed for snoRNP assembly passes through the Cajal body/Gem complex before reaching the nucleolus.

## 6. miRNA Biogenesis & Gene Expression Control

```mermaid
flowchart LR
    A["Pri-miRNA (Pol II transcript)"] --> B["Pre-miRNA (Pasha processing)"]
    B -->|"Exportin-5 + RanGTP"| C["miRNA duplex (Dicer cleavage, cytoplasm)"]
    C --> D[Mature miRNA] --> E["Silences target mRNA (blocks translation or triggers degradation)"]
```

miRNAs (microRNAs) are a separate class of small RNAs from everything above — their job is **controlling gene expression**, not building ribosomes or splicing.

### Biogenesis pathway (nucleus → cytoplasm)

1. **Transcription**: RNA polymerase II transcribes the miRNA gene from DNA, producing the **pri-miRNA** (primary miRNA transcript) — capped and polyadenylated like a normal Pol II transcript.
2. **Nuclear processing**: the pri-miRNA is processed (cropped down) by the **Pasha**/Drosha-type microprocessor complex into the **pre-miRNA**, a hairpin-shaped precursor. (The professor also mentioned a partner protein alongside Pasha in this step, though only Pasha is clearly labeled in the slide.)
3. **Export**: the pre-miRNA hairpin is exported from the nucleus to the cytoplasm through the nuclear pore by **Exportin-5**, using **Ran-GTP** (the same Ran-dependent exportin family as CRM1/Exportin-1 and Exportin-t).
4. **Cytoplasmic cleavage**: in the cytoplasm, **Dicer** (an endonuclease) cleaves the pre-miRNA hairpin, producing a **miRNA duplex** (two paired strands).
5. **Strand selection**: the duplex is separated into the **mature miRNA** (the functional strand, shown in red in the diagram) and a complementary strand that is discarded.

### Function

The mature miRNA binds its target mRNA and silences it by one of two mechanisms:

- blocking ribosome binding (inhibiting translation), or
- promoting degradation of the mRNA.

Either way, the outcome is **gene silencing**.

### Terminology note (from the professor)

- **miRNA** = microRNA.
- **siRNA** = small interfering RNA — a closely related/overlapping class.
- Both fall under the general functional umbrella of **RNA interference (RNAi)**, which the professor explicitly distinguished as the broader term covering both.

## 7. Slide Content Not Covered in This Lecture's Audio

Two of the images you sent were **not actually narrated anywhere in this lecture's transcript**, even though they were part of the slide deck:

- The **nuclear pore complex structure** figure (showing ribosomes, outer and inner nuclear membrane, LBR, Emerin, the nuclear lamina, and chromatin).
- The **nuclear envelope breakdown/reassembly during mitosis** figure (interphase → prophase → early telophase → late telophase, with lamin phosphorylation and dephosphorylation and fusion of nuclear envelope fragments).

Rather than guessing at what the professor would have said about these (since that's not something I can verify from the audio), I'm flagging them here instead of writing content for them. The professor's closing remark about continuing "more smoothly" in upcoming sessions suggests these two figures are previewing the **next lecture's** topic (nuclear envelope/lamina structure and its behavior during mitosis). If you get that session's transcript, I can add a proper note for this material then — just send it over.
