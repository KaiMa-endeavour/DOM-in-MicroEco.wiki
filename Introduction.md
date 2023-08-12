## 🚥 **Filtration**

1. Duplicate molecules are removed based on the principle of minimum mass error.
2. Molecules containing C13 atoms are eliminated.
3. (Optional) The molecules are filtered based on the criteria provided by [Kujawinski and Behn., (2006)](https://doi.org/10.1021/ac0600306).
    - The H atoms count must be no less than one-third of the C atoms count, and cannot exceed 2C + N + 2.
    - The total sum of H and N atoms must be an even number.
    - The number of N atoms must not surpass the number of C atoms.
4. Setting the range of mass, oxygen-to-carbon ratio (O/C) and hydrogen-to-carbon ratio (H/C).

## 🚇**Calculation**

### Molecule-based
Double bond equivalence (DBE), oxygen subtracted double bond equivalence (DBE<sub>O</sub>), AI, AI<sub>mod</sub>, O/C, H/C, N/C, P/C, N/P, P/N, nominal oxidation state of carbon (NOSC), standard Gibb’s Free Energy of carbon oxidation (GFE), polarity index (PI), theoretical mass of excimer ion (TheoMass), kendrick mass defect<SUB>CH<SUB>2</SUB></SUB> (KMD-CH2), KMD-CO2, KMD-H2, KMD-O2, KMD-OH, KMD-CHO, KMD-H2O, KMD-OCH2 and KMD-C6H4O.

$$  DBE=1+\frac{2\times C-H+N+P}{2}  $$

$$  DBE_O=1+\frac{2\times C-H+N+P}{2}-O  $$

$$  AI=\frac{1 + C - O - S - 0.5 \times (N + P + H)}{C - O - S - N - P}  $$

$$  AI_{mod}=\frac{1 + C - 0.5 \times O - S - 0.5 \times (N + P + H)}{C - 0.5 \times O - S - N - P}  $$

$$  NOSC=4-\frac{4 \times C + H - 2 \times O - 3 \times N + 5 \times P - 2 \times S}{C}  $$

$$  GFE = 60.3 - 28.5 \times NOSC  $$

$$  PI=\frac{O+N}{C}  $$

$$  TheoMass=12 \times C + 1.007825 \times (H-1) + 15.994915 \times O + 14.003074 \times N + 30.97376 \times P + 31.97207 \times S  $$

$$  KMD = round(TheoMass, 0)-TheoMass\times radio  $$

where $radio=\frac{14}{14.01565}$ for CH2, $radio=\frac{44}{43.98983}$ for CO2, $radio=\frac{2}{2.015650}$ for H2, $radio=\frac{32}{31.98983}$ for O2, $radio=\frac{17}{17.00274}$ for OH and $radio=\frac{29}{29.00274}$ for CHO.

The carbon use efficiency (Ymet) are calculated by the method provided by [Send et al., (2020)](https://github.com/hyunseobsong/lambda).

### Samples-based
Molecular lability boundary: 

$$  MLB_l=\frac{N_{H/C≥1.5}}{N}  $$

The I<sub>DEG</sub> are calculated using the method provided by [Flerus et al., (2012)](https://bg.copernicus.org/articles/9/1935/2012/).

A formula similar to the following is used to calculate the weighted mean of these molecular traits within the samples:

$$  \overline{Mass}=\sum_{i=1}^N\frac{Mass_1\times RI_1 + Mass_2\times RI_2 + \cdot\cdot\cdot+Mass_N\times RI_N}{N}  $$

$$  \overline{DBE}=\sum_{i=1}^N\frac{DBE_1\times RI_1 + DBE_2\times RI_2 + \cdot\cdot\cdot+DBE_N\times RI_N}{N}  $$

where *RI*: relative intensity of molecules, *N*: the total number of molecules in the sample.

