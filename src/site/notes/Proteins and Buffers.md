---
{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":18,"created":"2026-12-19T00:47:09.999+03:30","categories":["[[University notes]]"],"Studying":4.5,"dg-publish":true,"Review Status":false,"Times read":"i","permalink":"/proteins-and-buffers/","dgPassFrontmatter":true,"ctime":"2026-12-19T00:47:09.999+03:30","mtime":"2026-12-21T23:41:07.450+03:30","dg-note-properties":{"Course":"[[Structural Biochemistry]]","Subject":["[[Biochemistry]]"],"Professor":"[[Dr. Safarian]]","Session/s":18,"created":"2026-12-19","categories":["[[📋/University notes]]"],"Studying":4.5,"Review Status":false,"Times read":"i"}}
---

- Proteins = amino acid’s polymers = amino acids units connected using peptide bonds
- Proteins:
	1. Single subunit
	2. Multisubunit 
- Amino acid residue: $^-$OOC-CH(NH$_3^+$)-*R*
	`$smiles=[*]C(C(=O)[O-])[NH3+]` $\star$ = R
- ![Peptide bond.png](/img/user/Peptide%20bond.png)
- Peptide bond goes through resonance: `$smiles=[*]C(=O)N[*]` and `$smiles=[*]C([O-])=[NH+][*]`
	But it’s not a true double bond. The energy is something between a double bond’s and a single bond’s 
	Yet because of this “double” bond, the structure can’t rotate on that axel. But! The [[peptide planes\|peptide planes]] still can rotate.
		each peptide plane has a double bond 
- ==each amino acid sequence alone is dipolar:==
	Carboxylic acid end: negative 
	Amine end: positive
- Polarity is measured using $\mu$; And the unit is D
	$\mu$ $\alpha$ polarity
- an amino acid chain’s polarity when taking R into notice:
	1. Total charge $=$ 0
		e.g. ![example of a neutral peptide chain.jpeg](/img/user/example%20of%20a%20neutral%20peptide%20chain.jpeg)
		==When the total charge is zero the peptide sequence will precipitate==
	2. Total charge $\neq$ 0
- PI = [[Point of Isolation\|Point of Isolation]] = the exact PH that the protein precipitates 
- PI =3.142 #problem-need-to-ask (formula)
- When the proteins precipitates, they won’t be functional anymore so PI for the proteins in the body is set in a way that they wouldn’t precipitate 
- Albumin = Polyvalent anion #problem-need-to-ask 
	Helps transport other molecules in the blood, both polar and non-polar.
	For non-polar molecules, albumin uses it’s hydrophobic pockets 
- ==The proteins charge when:
	PH $>$ PI => negative 
	PH $<$ PI => positive ==
- Henderson-Hasselbalkh equation… thought process (?): #problem-need-to-ask 
	$HA \leftrightarrow H^+ + A^-$ 
		*”$\leftrightarrow$” shows that it’s for weak acids*
	$K_d = K_{acid} = \frac{[H^+][A^-]}{[HA]}$ 
		$K_d$ -> Dissosiaction constant
		$[HA]$ -> after equilibrium 
	$LogK_{acid} = log[H^+] + log\frac{A^-}{HA}$ 
	$-log[H^+] = PH = -log(K_a) + log\frac{A^-]}{[HA]}$ 
	$PH = pK_a + log\frac{[A^-]}{[HA]}$ = **[[Henderson-Hasselkalkh euqation\|Henderson-Hasselkalkh euqation]]**
- log1 = 0 
- Phosphate acid’s $K_{a1}$, $K_{a2}$ and $K_{a3}$:![Phosphate acid’s $K_{a1}$, $K_{a2}$ and $K_{a3}$.jpeg](/img/user/Phosphate%20acid%E2%80%99s%20$K_%7Ba1%7D$,%20$K_%7Ba2%7D$%20and%20$K_%7Ba3%7D$.jpeg)
- Phosphate acid’s titration curve: ![phosphoric acid's titration curve.jpeg](/img/user/phosphoric%20acid's%20titration%20curve.jpeg)
	this shows that phosphoric acid can be a buffer both in an acidic and an alkaline environment
- You need to calculate the correct molarity for your buffer, depending on how much $H^+$ your reaction produces
	i.e. based on “buffering capacity”
- تعریف ناحیهء بافری = #problem-need-to-ask 
- Dibasic = #problem-need-to-ask 
- Monobasic = #problem-need-to-ask 
---
### How to Make a Buffer $^{\text{(in pH = 7 as an example)}}$

- $Na_2HPO_4$ : Dibasic phosphoric acid
- $NaH_2PO_4$ : Monobasic phosphoric acid

$pH = pK_a + log\frac{[Na_2HPO_4]}{[NaH_2PO_4]}$ => 7.o = 7.21 + $log\frac{[Na_2HPO_4]}{[NaH_2PO_4]}$
	$log\frac{[Na_2HPO_4]}{[NaH_2PO_4]}$ = 0.61 = $\frac{61}{100}$
	
$[Na_2HPO_4] = \frac{61}{100+61} = 0.38$
$[NaH_2PO_4] = \frac{100}{100+61} = 0.62$ 

For a 50 mm buffer:
	$[Na_2HPO_4] = 0.38 \times 50 mM \approx 1.9 mM$
	$[NaH_2PO_4] = 0.62 \times 50mM \approx 31 mM$ 
---
### How to Calculate PI $^{\text{(for Glutamic acid for example)}}$
#problem-need-to-ask 
$pK_R = 4.25$
$pK_{COOH} = 2.19$
$pH_{NH_2} = 9.67$

These can be calculated like this:

| Enviornment pH | Structure                               | Net Charge | $\Delta$pH |
| -------------- | --------------------------------------- | ---------- | ---------- |
| pH = 1         | `$smiles=[NH3+]C(CCC(=O)O)C(=O)O`       | +1         |            |
| pH = 3.25      | `$smiles=[NH3+]C(CCC(=O)O)C(=O)[O-]`    | 0          | 2.19       |
| pH = 6.5       | `$smiles=[NH3+]C(CCC(=O)[O-])C(=O)[O-]` | -1         | 4.25       |
| pH = 12        | `$smiles=NC(CCC(=O)[O-])C(=O)[O-]`      | -2         | 9.67       |
Charge in pH =
	- 2.19: 
		- 50% : +1 
		- 50% : 0
	- 4.25
		- 50% : 0
		- 50% : -1
	- 9.67
		- 50% : -1
		- 50% : -2
	changes are not sudden and you need to get out of the buffer zone for the charge change to be 100%
![Buffer zones.png](/img/user/Buffer%20zones.png)