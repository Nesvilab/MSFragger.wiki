### clip_nTerm_M
* Specifies the trimming of a protein N-terminal methionine as a variable modification (0 or 1)
* Default: 1

### variable_mod_01 .. 07
* Sets variable modifications. (variable_mod_01 to variable_mod_07).  Space separated values with 1st value being the modification mass and the second being the residues (specified consecutively as a string) it modifies.
```
* is used to represent any amino acid
^ is used to represent a terminus
[ is a modifier for protein N-terminal
] is a modifier for protein C-terminal
n is a modifier for peptide N-terminal
c is a modifier for peptide C-terminal
```
* Syntax Examples:
```
15.9949 M (for oxidation on methionine)
79.66331 STY (for phosphorylation)
-17.0265 nQnC (for pyro-Glu or loss of ammonia at peptide N-terminal)
n^ (put the modification on the peptide N-terminus itself)
n* (put it on any amino acid that is located at peptide N-terminus (vs. e.g. -17 nQ that puts it on N-terminal Q only). There may not be a difference in the results but there is a big difference in the number of peptide candidates generated for scoring.)
```
* Default:
```
variable_mod_01 = 15.9949 M
variable_mod_02 = 42.0106 [^
```

### allow_multiple_variable_mods_on_residue
* Allow each amino acid to be modified by multiple variable modifications (0 or 1)
* Default: 1

### max_variable_mods_per_mod
* Maximum number of residues that can be occupied by each variable modification (maximum of 5).
* Default: 3

### max_variable_mods_combinations
* Maximum allowed number of modified variably modified peptides from each peptide sequence, (maximum of 65534).  If a greater number than the maximum is generated, only the unmodified peptide is considered.
* Default: 5000
