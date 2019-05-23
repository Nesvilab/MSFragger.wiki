### minimum_peaks
* Minimum number of peaks in experimental spectrum for matching.
* Default: 15

### use_topN_peaks
* Pre-process experimental spectrum to only use top N peaks.
* Default: 150

### minimum_ratio
* Filters out all peaks in experimental spectrum less intense than this multiple of the base peak intensity.
* Default: 0.01

### clear_mz_range
* Removes peaks in this m/z range prior to matching. Useful for iTRAQ/TMT experiments (i.e., 0.0 150.0).
* Default: 0.0 0.0