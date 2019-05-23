### track_zero_topN
* Track top N unmodified peptide results separately from main results internally for boosting features.  Should be set to a number greater than output_report_topN if zero bin boosting is desired.
* Default: 0

### zero_bin_accept_expect
* Ranks a zero-bin hit above all non-zero-bin hit if it has expectation less than this value.
* Default: 0.0

### zero_bin_mult_expect
* Multiplies expect value of PSMs in the zero-bin during results ordering (set to less than 1 for boosting).
* Default: 1.00

### add_topN_complementary
* Inserts complementary ions corresponding to the top N most intense fragments in each experimental spectra.  Useful for recovery of modified peptides near C-terminal in open search.  Should be set to 0 (disabled) otherwise.
* Default: 0
