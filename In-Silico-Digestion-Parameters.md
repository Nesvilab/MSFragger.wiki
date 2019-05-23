### search_enzyme_name
* Name of enzyme to be written to the pepXML file.
* Default: Trypsin
* For Nonspecific searches, please use `nonspecific` as the enzyme name.

### search_enzyme_cutafter
* Residues after which the enzyme cuts (specified as a string of amino acids).
* Default: KR

### search_enzyme_butnotafter
* Residues that the enzyme will not cut before (misnomer: should really be called butnotbefore).
* Default: `<blank>`

### num_enzyme_termini
* Number of enzyme termini (0 for non-enzymatic, 1 for semi-enzymatic, and 2 for fully-enzymatic).
* Default: 2

### allowed_missed_cleavage
* Allowed number of missed cleavages.
* Default: 1

### digest_min_length
* Minimum length of peptides to be generated during _in silico_ digestion.
* Default: 7

### digest_max_length
* Maximum length of peptides to be generated during _in silico_ digestion.
* Default: 50

### digest_mass_range
* Mass range of peptides to be generated during _in silico_ digestion in Daltons (specified as a space separated range).
* Default: 500.0 5000.0
