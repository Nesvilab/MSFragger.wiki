### precursor_mass_lower
* Lower bound of the precursor mass window.
* Default: -20

### precursor_mass_upper
* Upper bound of the precursor mass window.
* Default: 20

### precursor_mass_units
* Precursor mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### precursor_true_tolerance
* True precursor mass tolerance (window is +/- this value). Used for tie breaker of results (in spectral ambiguous cases), zero bin boosting in open searches (0 disables these features), and mass calibration. This option is STRONGLY recommended for open searches.
* Default: 20

### precursor_true_units
* True precursor mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### fragment_mass_tolerance
* Fragment mass tolerance (window is +/- this value)
* Default: 20

### fragment_mass_units
* Fragment mass tolerance units (0 for Da, 1 for ppm)
* Default: 1

### calibrate_mass
* Perform mass calibration (0 for OFF, 1 for ON, 2 for ON and find optimal parameters)
* Default: 2

### decoy_prefix
* Prefix added to the decoy protein ID.
* Default: `<blank>`

### isotope_error
* Isotope correction for MS/MS events triggered on isotopic peaks.  Should be set to 0 (disabled) for open search or 0/1/2 for correction of narrow window searches.  Shifts the precursor mass window to multiples of this value multiplied by the mass of C13-C12.
* Default: 0

### mass_offsets
* Creates multiple precursor tolerance windows with specified mass offsets.  These values are multiplexed with the isotope error option. For example, mass_offsets = 0/79.966 can be used as a restricted ‘open’ search that looks for unmodified and phosphorylated peptides.  Setting isotope_error to 0/1/2 in combination with this example will create search windows around (0,1,2,79.966, 80.966, 81.966).
* Default: 0

### precursor_mass_mode
* One of isolated/selected/recalculated. Isolated uses the isolation m/z, selected uses the selected m/z, while recalculated uses a recalculated m/z from .ma files within the same directory. If the desired m/z type is not present for a scan, it will default to whatever m/z is available.
* Default: selected

### localize_delta_mass
* Generate and use mass difference fragment index in addition to the regular fragment index for search.  This allows shifted fragment ions - fragment ions with mass increased by the calculated mass difference, to be included in scoring.
* Default: 0

### delta_mass_exclude_ranges
* Exclude mass range for shifted ions searching to remove double counting of fragments in chimeric spectra and instances of monoisotopic error.
* Default: (-1.5, 3.5)

### fragment_ion_series
* Ion series used in search. Can be the combinations of `a`, `b`, `c`, `x`, `y`, `z`.
* Default: b,y

### precursor_charge
* Assume range of potential precursor charge states. Only relevant when override_charge is set to 1. Specified as space separated range of integers.
* Default: 1 4

### override_charge
* Ignores precursor charge and uses charge state specified in precursor_charge range (0 or 1).
* Default: 0

### max_fragment_charge
* Maximum charge state for theoretical fragments to match (1-4).
* Default: 2