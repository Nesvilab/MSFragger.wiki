## General Parameters

### num_threads
* Number of CPU threads to use, should be set to the number of logical processors; a value of 0  (auto-detect) will cause MSFragger to use the auto-detected number of processors
* Default: 0

### database_name
* Path to the protein database file in FASTA format


## Search Tolerances

### precursor_mass_tolerance
* Precursor mass tolerance (window is +/- this value).
* Default: 20

### precursor_mass_upper
* Overrides the upper bound of the window set by precursor_mass_tolerance.  
* Example: 500 (for an asymmetric window of -200 to 500)

### precursor_mass_lower
* Overrides the lower bound of the window set by precursor_mass_tolerance.  
* Example: -200 (for an asymmetric window of -200 to 500)


### precursor_mass_units
* Precursor mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### precursor_true_tolerance
* True precursor mass tolerance (window is +/- this value). Used for tie breaker of results (in spectral ambiguous cases) and zero bin boosting in open searches (0 disables these features). This option is STRONGLY recommended for open searches.
* Default: 0

### precursor_true_units
* True precursor mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### fragment_mass_tolerance
* Fragment mass tolerance (window is +/- this value)
* Default: 20

### fragment_mass_units
* Fragment mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### isotope_error
* Isotope correction for MS/MS events triggered on isotopic peaks.  Should be set to 0 (disabled) for open search or 0/1/2 for correction of narrow window searches.  Shifts the precursor mass window to multiples of this value multiplied by the mass of C13-C12.
* Default: 0

### mass_offsets
* Creates multiple precursor tolerance windows with specified mass offsets.  These values are multiplexed with the isotope error option. For example, mass_offsets = 0/79.966 can be used as a restricted ‘open’ search that looks for unmodified and phosphorylated peptides.  Setting isotope_error to 0/1/2 in combination with this example will create search windows around (0,1,2,79.966, 80.966, 81.966).
* Default: 0

### shifted_ions
* Generate and use mass difference fragment index in addition to the regular fragment index for search.  This allows shifted fragment ions - fragment ions with mass increased by the calculated mass difference, to be included in scoring.
* Default: 0

### shifted_ions_exclude_ranges
* Exclude mass range for shifted ions searching to remove double counting of fragments in chimeric spectra and instances of monoisotopic error.
* Default: (-1.5, 3.5)
