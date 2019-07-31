## Run MSFragger in the command line

**Windows users:**

Ensure that you have placed MSFragger.jar in your working directory and have modified the parameter file to reference your protein database.

Determine the amount of system memory available that you would like to make available to MSFragger. This will be specified by the Java maximum heap size parameter `-Xmx (e.g. -Xmx3700M for 3700 MB or -Xmx20G for 20 GB)`.  

MSFragger takes the first argument as the input parameters file, followed by a list of one or more MS/MS data files:

```
java -Xmx20g -jar <path to msfragger.jar file> <path to fragger.params file> <path to mzML/.raw files>
```

The -Xmx flag is very important to ensure that MSFragger has access to sufficient memory to perform the search efficiently. We recommend that you allocate a minimum of 8G for standard tryptic digestions.

`-Xmx20g` specifies the maximum memory assigned to the Java virtual machine. In this example, the maximum value is 20 GB. This should be changed to suit your computer configuration.

Detailed command line options can be displayed with:
```
java -jar <path to msfragger.jar file>
```


**Linux users:**

A [FragPipe](https://fragpipe.nesvilab.org/)-equivalent shell script can be found [here](https://msfragger.nesvilab.org/tutorial_linux.html).


### Performance notes

**Database splitting**

When searching very large sequence databases, performing nonspecific searches, and/or specifying many variable modifications, it may be necessary to use the database splitting option in FragPipe. This option requires Python installation. If running using command-line, download a [Python script](https://raw.githubusercontent.com/Nesvilab/FragPipe/develop/MSFragger-GUI/tools/msfragger_pep_split.py) and run MSFragger using the following command:
```
python3 <path to msfragger_pep_split.py file> <num> "java -Xmx20g -jar" <path to msfragger.jar file> <path to fragger.params file> <path to mzML/mzXML/MGF files>
```
Replacing `<num>` with the number (e.g. 4) of slices for database splitting, and also changing the maxium allowed memory as described above.


**Batch processing**

MSFragger allows multiple MS/MS input files to be processed in a batch.  Passing multiple files to MSFragger at once allows MSFragger to reuse the fragment index for subsequent MS/MS run.  This is particularly important for narrow window searches which may only take fractions of a second.

On computers or clusters with many processor cores, we highly recommended setting MSFragger to process files sequentially with all available processor cores rather than running multiple instances of MSFragger in parallel (assigning a smaller number of cores to each).  This reduces initialization times and allows the fragment index to be re-used, at the same time reducing overall memory requirements.



<!--
## Expected Behavior

The first time running MSFragger on a new protein database or set of search parameters with a given database, it will first perform an in-silico digestion, create, and cache the peptide index (in .pepindex files adjacent to where the FASTA database is stored).  These pepindex files can be safely removed at any time and should be removed to free up disk space when a set of search parameters is no longer used (MSFragger will automatically re-generate the index as needed).

The process begins with filtering and in-silico digestion subject to the digestion parameters.

[[images/image01.png]]

Followed by peptide sorting and de-duplication. The non-redundant set of peptides are then evaluated to generate the set of variably modified peptides (based on the specified variable modifications) which are then sorted by mass and stored.

[[images/image02.png]]

After peptide index generation is complete (or is read from disk in the below screenshot). MSFragger selects the fragment index bin width to use and estimates the memory available for fragment index storage based on the available memory (in this case, 8GB of memory was made available to the Java Virtual Machine, of which MSFragger estimates that 4976.67MB can be safely reserved for fragment index operations). It then computes the number of theoretical fragments to be generated for the entire index, the number of slices or iterations (in multi-pass searches when there is insufficient memory), and the total amount of memory represented by the entire fragment index.  The fragment index is then generated, and a time is reported for the index generation time (at the end of each Operating on slice 1 of X: line, 4770 ms below).  If the maximum fragment slice size is very small compared to your desired amount of system memory or the number of slices is unexpectedly high, double check that the -Xmx flag is correctly set.

[[images/image03.png]]

Search begins and the current file is reported, along with the time needed to read and pre-process the MS/MS data, along with current search progress.

[[images/image04.png]]

At the completion of the search, a completed time is reported, and the results are written to disk in the same folder as the MS/MS data (if they are not in the same folder as your working directory). Note that there is a current bug that causes MSFragger to incorrectly display the average rate of matching at the conclusion of the run (although the total time can be divided by the total number of spectra to calculate this value).
-->