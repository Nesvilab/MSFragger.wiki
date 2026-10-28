
*Q:* __What are the hardware requirements for MSFragger?__

*A:* This depends on the complexity of the search. In general, we recommend at least 16 GB, but complex closed searches and open searches will require more. Additional variable modifications, semi-enzymatic, and non-enzymatic/non-specific searches will require additional memory and processing cores to maintain very short search times. (We do not recommend performing an open search with non-specific cleavage rules.) Performance scales well with the number of processors. Quantification of Bruker timsTOF data will require at least 32 GB.<br><br>


*Q:* __Does MSFragger require decoys in the FASTA sequence database?__

*A:* Yes, except if you are using MSFragger inside the [PD-Node](https://www.nesvilab.org/PD-Nodes/), please do NOT include decoys. Philosopher/FragPipe can download and format a custom database for you (including the addition of reversed/decoy sequences). See [this page](https://github.com/Nesvilab/philosopher/wiki/Database) for more information about using Philosopher to prepare sequence databases. <br><br>


*Q:* __Do I need to convert raw MS/MS files to mzML for MSFragger searches?__

*A:* MSFragger/Philosopher can analyze Thermo .raw files, but mzML files are required for TMT/iTRAQ quantification (see this [tutorial](https://fragpipe.nesvilab.org/docs/tutorial_convert.html) on converting Thermo .raw to .mzML). Searching and label-free quantification of Bruker timsTOF data can be done through FragPipe. Complete workflow compatibility by file format is shown below.


<img src="https://raw.githubusercontent.com/Nesvilab/FragPipe/gh-pages/images/workflow_support.png" width="600"> 

<br>
<br>

*Q:* __How can I analyze TMT-labeled data with MSFragger/Philosopher/FragPipe?__

*A:* We currently support TMT 6, 10, 11, and 16-plex, and iTRAQ 4 and 8-plex quantification from the mzML file format. Workflows for each are available in [FragPipe](http://fragpipe.nesvilab.org/). For command line use, see this [Philosopher tutorial](https://github.com/Nesvilab/philosopher/wiki/TMT-Analysis) for a step-by-step example of TMT searching and quantification. The high-throughput Philosopher [pipeline](https://github.com/Nesvilab/philosopher/wiki/Pipeline-mode-for-TMT-analysis) function can also be used for large-scale isobaric labeling experiments.<br><br>


*Q:* __Can I use MSFragger results with Skyline?__

*A:* MSFragger search results from both Thermo Orbitrap data and Bruker timsTOF data can be used with Skyline.
See [this](https://fragpipe.nesvilab.org/docs/tutorial_skyline.html) tutorial on importing validated timsTOF PASEF results into Skyline. Similar steps can be followed to import MSFragger results from Thermo data, see the Skyline documentation for more information. <br><br>


*Q:* __I got a memory error running MSFragger. What can I do?__

*A:* First make sure a 64-bit (x64) version of Java runtime environment is installed. (MSFragger requires Java 17 or later. The 64-bit Adoptium Java 17 Runtime Environment can be downloaded [here](https://adoptium.net/temurin/releases/?version=17).) If you’re using MSFragger in the command line, make sure to specify the appropriate amount of memory given your hardware configuration (e.g. `-Xmx32G` to use 32 GB). The database splitting option (available in FragPipe) can be used to reduce the size of the in-memory fragment ion index that MSFragger generates. If you still run out of memory, you can reduce the size of the fragment ion index a few ways, 1) use only reviewed sequences in your fasta database, 2) decrease digest_max_length, 3) remove some variable modifications, 4) try a fully-enzymatic search.<br><br>


*Q:* __What is the difference between "precursor_mass_lower/upper" and "precursor_true_tolerance"?__

*A:* The `precursor_mass_lower/upper` parameters are the precursor mass boundaries used in search. For example, `precursor_mass_lower = -20, precursor_mass_upper = 20, precursor_mass_units = 1` would result in 20 ppm precursor mass tolerance. The default open search precursor mass window is `precursor_mass_lower = -150, precursor_mass_upper = 500, precursor_mass_units = 0`, or [-150, +500] Da.

The `precursor_true_tolerance` is used to break ties in open searches and is also used as `precursor_mass_lower/upper` in the first search (if applicable). For example, if `precursor_true_tolerance = 20, precursor_true_units = 1`, MSFragger would use `precursor_mass_lower = -20, precursor_mass_upper = 20, precursor_mass_units = 1` in the first search no matter what the `precursor_mass_lower/upper` values were.<br><br>


*Q:* __Can low resolution (e.g. ion trap) MS/MS data be used in MSFragger?__

*A:* Low resolution MS/MS spectra are suitable for closed searches, but we recommend open searches only be performed on high mass accuracy MS/MS spectra (e.g., acquired in an Orbitrap or high-res TOF).<br><br>


*Q:* __How should experiments with multiple fractions or experimental groups be handled in FragPipe?__

*A:* See [this section](https://fragpipe.nesvilab.org/docs/tutorial_fragpipe.html#multi-experiment-report) of the FragPipe tutorial.

<!---
Select 'Multi-Experiment Report' in the 'Report' tab of FragPipe, and assign labels to each experimental condition in the 'Select LC/MS Files' tab, e.g.:

File | Experiment/Group
------------ | -------------
file1.mzML | 1_1
file2.mzML | 1_1
file3.mzML | 1_1
file4.mzML | 1_2
file5.mzML | 1_2
file6.mzML | 1_2

where the numbers before `_` indicate biological replicates and the numbers after `_` indicate replicates in each biological replicate. In this example, the first three files will be combined in `1_1`, and the other three in `1_2`. Each result file (`combined_peptide.tsv` and `combined_protein.tsv`) will have just two columns (`1_1` and `1_2`) with spectral counts and/or intensity-based quantification.

If you want to obtain a separate result for each file, then you can assign separate labels for each, e.g.:

File | Experiment/Group
------------ | -------------
file1.mzML | 1_1
file2.mzML | 1_2
file3.mzML | 1_3
file4.mzML | 2_1
file5.mzML | 2_2
file6.mzML | 2_3

The summary tables will then have quantification separately for `1_1`...`1_3`, `2_1`...`2_3`. For more help, see our [tutorial on using FragPipe](https://msfragger.nesvilab.org/tutorial_fragpipe.html).<br><br>
--><br>

*Q:* __Why do I see 'WARNING: cannot open data file' and 'WARNING: CANNOT correct data file' when running PeptideProphet (with FragPipe or command line philosopher)?__

*A:* These warnings are from PeptideProphet and can be ignored.<br><br>

*Q:* __Why is the reported number of missed cleavages in a peptide different than I expect?__

*A:* PeptideProphet does not consider a cleavage site missed if it is right next to another cleavage site, e.g. the number of missed cleavage sites in the peptide APTTDEDKK would be changed from 1 to 0 by PeptideProphet.<br><br>

*Q:* __Why can't I see the MSFragger-PD node after the installation?__

*A:* Please check that (1) you have .Net 4.7 or above installed in your computer, (2) the “MSFraggerPDv2x.dll” file is not blocked by your operating system. To unblock it, right click on the file and select ‘Properties’, then in the ‘Attributes’ section, select ‘Advanced’ and then click ‘Unblock’. Alternatively, you can run `unblock-file -path "C:\Program Files\Thermo\Proteome Discoverer 2.4\System\Release\MSFraggerPDv24.dll"` (make sure this path is correct) from Windows PowerShell as administrator.<br><br>

*Q:* __I got an error trying to generate a spectral library with EasyPQP. What can I do?__

*A:* Please check that the appropriate 'MS data type' is selected for your LC-MS files on the 'Workflow' tab of FragPipe. Also make sure you have the latest version of EasyPQP by opening Anaconda Prompt and running these two commands:

`pip uninstall --yes easypqp`

`pip install git+https://github.com/grosenberger/easypqp.git@master`<br><br>


*Q:* __I got an error when trying to update FragPipe. How can I update the tools manually?__

*A:* If GitHub cannot be reached by FragPipe (due to a firewall or some other restriction), you can install the update manually by following these steps:
1)  Go to: [https://github.com/Nesvilab/FragPipe/tree/updates/MSFragger-GUI/updates](https://github.com/Nesvilab/FragPipe/tree/updates/MSFragger-GUI/updates).
2) Download zip files there, save it to the root folder of your FragPipe install.
3) Unpack the zip (using extract here option of your archiver, so that it maintains the folder structure).
4) You should now have `<FP-install>/tools/xxx.jar` file.
5) Run FragPipe as you would normally, it should now be updated.<br><br>


*Q:* __I got an error reading Thermo .raw files, what are my options?__

*A:* Make sure the `ext` folder from the .zip release of MSFragger is in the same directory as the MSFragger JAR file. Thermo .raw files are read by a native program in the `ext/thermo` folder (`BatmassIoThermoServer.exe` in Windows and `BatmassIoThermoServer` in Linux). MSFragger communicates with this program through its standard input and output, not through network sockets, so firewall and network settings do not affect it, and Mono is not needed. In Linux, `BatmassIoThermoServer` needs to be executable. MSFragger sets the permission if it is missing; if it cannot, run `chmod +x ext/thermo/BatmassIoThermoServer`. MSFragger 4.4.1 and earlier versions read .raw files through a local network connection (and required Mono in Linux), so an error involving `ThermoGrpcServerProcess` may be caused by a firewall or network setting that blocks it. In that case, please upgrade MSFragger or change the firewall/network settings. If none of these work, we recommend [converting .raw files to .mzML](https://fragpipe.nesvilab.org/docs/tutorial_convert.html).<br><br>


*Q:* __Can I use a custom enzyme with FragPipe?__

*A:* Yes. On the MSFragger tab in FragPipe, first check that the enzyme is not listed in the 'Protein Digestion'>'Load rules' drop-down. To define a custom enzyme, enter the cleavage rules and set the ‘Enzyme name’ field to ‘nonspecific’. Select ‘ENZYMATIC’ from the ‘Cleavage’ drop-down menu.<br><br>


*Q:* __What are *.pepindex files, and can I delete them?__

*A:* A *.pepindex file contains the built peptide index. It will be reused if the MSFragger version, FASTA file, and search parameters (e.g., missed cleavages, peptide length range, peptide mass range, variable modifications, etc) are the same, slightly shortening runtime. You can delete them if you want.

<br><br>
