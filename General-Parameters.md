### num_threads
* Number of CPU threads to use, should be set to the number of logical processors; a value of 0  (auto-detect) will cause MSFragger to use the auto-detected number of processors
* Default: 0

### database_name
* Path to the protein database file in FASTA format





Spectrum Processing Parameters

minimum_peaks
Minimum number of peaks in experimental spectrum for matching

Default: 10
use_topN_peaks
Pre-process experimental spectrum to only use top N peaks

Default: 50
minimum_ratio
Filters out all peaks in experimental spectrum less intense than this multiple of the base peak intensity

Default: 0.0
clear_mz_range
Removes peaks in this m/z range prior to matching.  Useful for iTRAQ/TMT experiments (i.e. 0.0 150.0).

Default: 0.0 0.0
max_fragment_charge
Maximum charge state for theoretical fragments to match (1-4).

Default: 2
override_charge
Ignores precursor charge and uses charge state specified in  precursor_charge range (0 or 1)

Default: 0
precursor_charge
Assume range of potential precursor charge states.  Only relevant when override_charge is set to 1.  Specified as space separated range of integers.

Default: 1 4

Open Search Features

track_zero_topN
Track top N unmodified peptide results separately from main results internally for boosting features.  Should be set to a number greater than output_report_topN if zero bin boosting is desired.

Default: 0
zero_bin_accept_expect
Ranks a zero-bin hit above all non-zero-bin hit if it has expectation less than this value.

Default: 0.0
zero_bin_mult_expect
Multiplies expect value of PSMs in the zero-bin during results ordering (set to less than 1 for boosting).

Default: 1.0
add_topN_complementary
Inserts complementary ions corresponding to the top N most intense fragments in each experimental spectra.  Useful for recovery of modified peptides near C-terminal in open search.  Should be set to 0 (disabled) otherwise.

Default: 0


Modeling and Output Parameters

min_fragments_modelling
Minimum number of matched peaks in PSM for inclusion in statistical modeling


Default: 3
min_matched_fragments
Minimum number of matched peaks for PSM to be reported.  We recommend a minimum of 4 for narrow window searching and 6 for open searches.

Default: 4
output_file_extension
File extension of output files

Default: pep.xml
output_format
File format of output files (pepXML or tsv)

Default: pepXML
output_report_topN
Reports top N PSMs per input spectrum

Default: 1
output_max_expect
Suppresses reporting of PSM if top hit has expectation greater than this threshold

Default: 50.0

Static Modification Parameters

add_Cterm_peptide
Statically add mass in Da to C-terminal of peptide

Default: 0.0
add_Nterm_peptide
Statically add mass in Da to N-terminal of peptide

Default: 0.0
add_Cterm_protein
Statically add mass in Da to C-terminal of protein

Default: 0.0
add_Nterm_protein
Statically add mass in Da to N-terminal of protein

Default: 0.0
add_C_cysteine
...
add_X_usertext
Statically add mass to cysteine (or whatever amino acid is specified after ‘add_’).

Examples:
add_C_cysteine = 57.021464
add_K_lysine = 144.1021

Default: 0.0
