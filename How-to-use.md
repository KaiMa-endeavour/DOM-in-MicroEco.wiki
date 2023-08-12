# Usage
```
usage: FtmsAnalysis [-h] -i INPUT_FILES [INPUT_FILES ...] -o OUTPUT_DIR [-f FMT] [--adduct ADDUCT] [--table_headers TABLE_HEADERS TABLE_HEADERS TABLE_HEADERS]
                    [--sample_names SAMPLE_NAMES [SAMPLE_NAMES ...]] [--skip_atomic_check] [--mass_range MASS_RANGE MASS_RANGE] [--OC_range OC_RANGE OC_RANGE] 
                    [--HC_range HC_RANGE HC_RANGE] [--groups GROUPS [GROUPS ...]] [--trans_db TRANS_DB] [-e ERROR_TERM]

Downstream data analysis program for FT-ICR-MS

options:
  -h, --help            show this help message and exit

Required arguments:
  -i INPUT_FILES [INPUT_FILES ...], --input_files INPUT_FILES [INPUT_FILES ...]
                        Multiple files containing Mass, elements (i.e. C, H, O, etc) stoichiometry and peak magnitudes. (Supports wildcards)
  -o OUTPUT_DIR, --output_dir OUTPUT_DIR
                        Directory where all results are stored.

Table format:
  -f FMT, --fmt FMT     If not <Fl_adv>, headers are marked with TABLE_HEADERS. [Fl_adv]
  --adduct ADDUCT       A json string, you can search for the element symbol "H" and increment its corresponding atomic count by 1. [None]
  --table_headers TABLE_HEADERS TABLE_HEADERS TABLE_HEADERS
                        Headers corresponding to "Mass", "Abundance" and "Error_ppm" in <custom> format [None]
  --sample_names SAMPLE_NAMES [SAMPLE_NAMES ...]
                        In the <Fl_adv> format, the sample names cound be modified. For the <custom> format, the corresponding sample names must be provided. [None]

Molecular filter:
  --skip_atomic_check   By default, the atomic number validity is checked using the rules proposed by Kujawinski and Behn in 2006. [False]
  --mass_range MASS_RANGE MASS_RANGE
                        Boundaries for the molecular weight (Da). [200 800]
  --OC_range OC_RANGE OC_RANGE
                        Boundaries for the ratio of the number of oxygen to carbon atoms. [0 1.2]
  --HC_range HC_RANGE HC_RANGE
                        Boundaries for the ratio of the number of hydrogen to carbon atoms. [0 2.4]

Groups' Kendrick mass defect:
  --groups GROUPS [GROUPS ...]
                        Calculate Kendrick mass defects (KMD) for different homologues. This parameter accepts a list of groups consisting only of CHONSP elements. 
                        It can be used to identify homologous series and their structural changes. [CH2 CO2 H2 O2 OH CHO H2O OCH2 C6H4O]

Molecular transformation:
  --trans_db TRANS_DB   A molecular transformation database with required table headers consisting of "Name" and "Mass". [None]
  -e ERROR_TERM, --error_term ERROR_TERM
                        The error between the pathways and the database for molecular transformation. The option is valid if TRANS_DB is not None. [1e-05]
```

# Example for using FtmsAnalysis

```
./FtmsAnalysis -i ./02.CSV_files/*CShOut.csv -o ./03.output_files/
```
