### minimum_peaks
* Minimum number of peaks in experimental spectrum for matching.
* Default: 15

### use_topN_peaks
* Pre-process experimental spectrum to only use top N peaks.
* Default: 150

### min_fragments_modelling
* Minimum number of matched peaks in PSM for inclusion in statistical modeling
* Default: 2

### min_matched_fragments
* Minimum number of matched peaks for PSM to be reported.  We recommend a minimum of 4 for narrow window searching and 6 for open searches.
* Default: 4

### output_file_extension
* File extension of output files
* Default: pepXML

### output_format
* File format of output files (pepXML or tsv)
* Default: pepXML

### output_report_topN
* Reports top N PSMs per input spectrum
* Default: 1

### output_max_expect
* Suppresses reporting of PSM if top hit has expectation greater than this threshold
* Default: 50.0

### report_alternative_proteins
* Report alternative proteins for peptides that are found in multiple proteins (0 for no, 1 for yes).
* Default: 0

