### minimum_peaks
* Minimum number of peaks in experimental spectrum for matching
* Default: 10

### use_topN_peaks
* Pre-process experimental spectrum to only use top N peaks
* Default: 50

### minimum_ratio
* Filters out all peaks in experimental spectrum less intense than this multiple of the base peak intensity
* Default: 0.0

### clear_mz_range
* Removes peaks in this m/z range prior to matching.  Useful for iTRAQ/TMT experiments (i.e. 0.0 150.0).
* Default: 0.0 0.0

### max_fragment_charge
* Maximum charge state for theoretical fragments to match (1-4).
* Default: 2

### override_charge
* Ignores precursor charge and uses charge state specified in  precursor_charge range (0 or 1)
* Default: 0

### precursor_charge
* Assume range of potential precursor charge states.  Only relevant when override_charge is set to 1.  Specified as space separated range of integers.
* Default: 1 4
