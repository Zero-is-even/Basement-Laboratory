---
{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":20.19,"created":"2026-12-19T11:26:03.793+03:30","categories":["[[University notes]]"],"dg-publish":true,"permalink":"/idk-something-about-proteins/","dgPassFrontmatter":true,"ctime":"2026-12-19T11:26:03.793+03:30","mtime":"2026-12-19T16:26:05.893+03:30","dg-note-properties":{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":20.19,"created":"2026-12-19","categories":["[[📋/University notes]]"]}}
---

- 20 amino acids are used to make proteins
	which can be hydrophile or hydrophobe 
- Amino acids grouped based in their hydropathy
---
All fixed, verified valid and stereochemically correct via a parser check (RDKit) — same charged (zwitterion) style you had, just with the dropped branch restored and the stray unbracketed @/@@ put back inside brackets where SMILES syntax requires it:

1. Hydrophobic

|               |                                                    |
| ------------- | -------------------------------------------------- |
| Amino acid    | SMILES                                             |
| Glycine       | `$smiles=[NH3+]CC(=O)[O-]`                         |
| Alanine       | `$smiles=C[C@H]([NH3+])C(=O)[O-]`                  |
| Valine        | `$smiles=CC(C)[C@H]([NH3+])C(=O)[O-]`              |
| Proline       | `$smiles=O=C([O-])[C@@H]1CCC[NH2+]1`               |
| Phenylalanine | `$smiles=[NH3+][C@@H](Cc1ccccc1)C(=O)[O-]`         |
| Methionine    | `$smiles=CSCC[C@H]([NH3+])C(=O)[O-]`               |
| Leucine       | `$smiles=CC(C)C[C@H]([NH3+])C(=O)[O-]`             |
| Tryptophan    | `$smiles=[NH3+][C@@H](Cc1c[nH]c2ccccc12)C(=O)[O-]` |
| Isoleucine    | `$smiles=CC[C@H](C)[C@H]([NH3+])C(=O)[O-]`         |

2. Polar

|            |                                                 |
| ---------- | ----------------------------------------------- |
| Amino acid | SMILES                                          |
| Serine     | `$smiles=[NH3+][C@@H](CO)C(=O)[O-]`             |
| Asparagine | `$smiles=[NH3+][C@@H](CC(=O)N)C(=O)[O-]`        |
| Tyrosine   | `$smiles=[NH3+][C@@H](Cc1ccc(O)cc1)C(=O)[O-]`   |
| Histidine  | `$smiles=[NH3+][C@@H](Cc1cnc[nH]1)C(=O)[O-]`    |
| Cysteine   | `$smiles=[NH3+][C@@H](CS)C(=O)[O-]`             |
| Threonine  | `$smiles=C[C@@H](O)[C@H]([NH3+])C(=O)[O-]`      |
| Glutamine  | `$smiles=[NH3+][C@@H](CCC(=O)N)C(=O)[O-]`       |
| Aspartate  | `$smiles=[NH3+][C@@H](CC(=O)O)C(=O)[O-]`        |
| Glutamate  | `$smiles=[NH3+][C@@H](CCC(=O)O)C(=O)[O-]`       |
| Arginine   | `$smiles=NC(=[NH2+])NCCC[C@H]([NH3+])C(=O)[O-]` |
| Lysine     | `$smiles=[NH3+]CCCC[C@H]([NH3+])C(=O)[O-]`      |

Two notes on what I changed beyond just restoring the missing piece:

- Arginine's guanidinium: your version (NC(N)=[NH2+]...) put the chain on the double-bonded nitrogen, which gives that nitrogen one bond too many (invalid valence — it'd fail to parse, which is likely part of what dropped). I moved the chain to the neutral N and the +/double bond to the terminal =[NH2+], which is the standard way to draw protonated guanidinium.
- Left the side-chain carboxyls of Aspartate/Glutamate as neutral -COOH, not -COO⁻, since your table only ever charges the backbone amino/carboxyl group — matching your existing convention rather than adding ionization you didn't ask for. Say the word if you'd rather those be charged too (more accurate to physiological pH, since Asp/Glu side chains are normally deprotonated in the cell).
---
- آمینو اسید های شاخه دار = Valine, Isoleneucin and Leucine 
	- هر سه ضروری غذایی هستند ($\neq$ ضروری)
	- الگوی کلی مربوط به سوختن آنها یکسان است و در متابولیسم آنها را یادمیگیریم 
- When writing amino acids in the context of biology and inside the body, you need write it as it’s ion 
	i.e. $-NH_2 \rightarrow—NH_3^+$ 
	i.e. $HO- \rightarrow ^-O-$
	This is because of the pH inside the body 
- اسید آمینه های *ضروری*: آنقدر مهم هستند که خود سلول آنها را می‌سازد $\neq$ اسید آمینه های *ضروری غذایی*
	مثال : Threonine
- Amino acids with sulfur : Methionine and Cysteine 
- Charged amino acids:
	+: Lysine, Arginine
	-: ASP, ASn, Glu, Gln
- Guanidino group = Guanidine = Arginine’s side chain
	`$smiles=*NC(=N)N`
- Imidazole ring = Histidine’s side chain
	ole $\neq$ ol (ol = alcohol)
	`$smiles=*c1cnc[nH]1`
- Indole ring = Tryptophan’s side chain
	`$smiles=*c1c[nH]c2ccccc12`
- Pyrolidine ring = Proline’s ring (its side chain loops back to the backbone nitrogen)
	`$smiles=*C1CCCN1`
	$\alpha$ carbon and N are inside of the ring and this makes it special 
- اسید ها آمینه ضروری : ۹ تا
	- ۳ تا شاخه دار
	- #problem-need-to-ask 
	- #problem-need-to-ask 
	- #problem-need-to-ask 
- Peptide bond can the same characteristics as double bond
- Amide plane can rotate but parts inside the plane can’t
- Proteins Structures:
	1. Primary Structures: amino acids sequence/order
	2. #problem-need-to-ask 
--- 
### Paper Chromatography
1. You’ll hold the wattman paper on top of the jar with liquid containing amino acids, in a way that the tip of the paper touches the liquid
2. You’ll see the liquid go up the paper
3. After it’s done going up, let it dry
4. Measure $Rf$ and rank the solubility based on their order in the paper
	![Paper Chromatography.png](/img/user/Paper%20Chromatography.png)

You’ll get specific $Rfs$ based on the solvent and other conditions

$Rf_C$ = $x$ -> using an $Rf$ table you'll be able to recognize C amino acid

Ninhydrin = the substance sprayed after the paper is dried, it makes the parts that have amino acids be recognizable
	You’ll also heat up the part alongside spraying ninhydrin

---
### Sangers Way of Recognizing Polypeptide’s Sequence
DNFB = FDNB -> used by Sanger for recognizing polypeptide sequence

#### The First Amino Acid
$^{ 1 \star = R1 , 2 \star = R2 , \star =…}$

`$smiles=Fc1ccc([N](=O)[O-])cc1[N+](=O)[O-]` + `$smiles=NC([1*])C(=O)NC([2*])C(=O)[*]`
=HF exits=>
`$smiles=O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([1*])C(=O)NC([2*])C(=O)([*])`
=H$_3$O$^+$ is added=>
`$smiles=O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([1*])C(=O)O` + `$smiles=NC([2*])C(=O)O`
This is colored and can be recognized using chromatography and Rf table:
	`$smiles=O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([*])C(=O)O`
```smiles
Fc1ccc([N+](=O)[O-])cc1[N+](=O)[O-].NC([1*])C(=O)NC([2*])C(=O)[*]>>O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([1*])C(=O)NC([2*])C(=O)[*].F

```
```smiles
O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([1*])C(=O)NC([2*])C(=O)[*]>[OH3+]>O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([1*])C(=O)O.NC([2*])C(=O)O
```
#### Rest of The Chain
1. Made polypeptides into dipeptides 
2. Did the same thing for each dipeptide
	Yellow => first one -> *because of DNFB*
	Purple => second one -> *because of nynhydrine*

To understand how he put them back together:
$^{start}$ Ala-Gly-Val-Ser $^{end}$

Them after digestion:
- Ala-Gly
- Val-Ser
- Gly-Val
Order:
- Ala > Gly
- Val > Ser
- Gly > Val
	- Ala > Val
	- Gly > Ser
		- Ala > Gly > Val > Ser

1st: Ala
2nd: Gly
3rd: Val
4th: Ser

#until start of session 20

`$smiles=Fc1ccc([N+](=O)[O-])cc1[N+](=O)[O-].NC([*])C(=O)O>>O=[N+]([O-])c1cc([N+](=O)[O-])ccc1NC([*])C(=O)O`
