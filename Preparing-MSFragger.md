
## Preparing Input Files
If running in the command line or through the Proteome Discoverer node, Thermo .raw files can be read directly. For all other raw file formats and FragPipe, MS/MS files need to be converted to mzML. See [this tutorial](https://msfragger.nesvilab.org/tutorial_convert.html) on using ProteoWizard's msconvert tool.


## Downloading MSFragger
If you haven't downloaded MSFragger before, please complete steps 1-3. To upgrade to the most recent version from a previously downloaded version (JAR file), skip to step 3. Make sure Oracle Java 8 Runtime Environment is [installed](https://www.java.com/en/download/manual.jsp).

1.	Complete the [license agreement form](http://inventions.umich.edu/technologies/7143_msfragger-ultrafast-and-comprehensive-identification-of-peptides-from-tandem-mass-spectra).
2.	Download the initial release of MSFragger software using instructions received by email.
3.	Once you obtained the MSFragger software, the latest version of the software can be downloaded (under the same license terms as the original version) using the [Upgrade site](https://msfragger.arsci.com/upgrader/). To read directly from Thermo raw files (when using MSFragger through PD or the standalone executable), download and unzip/decompress the .zip version of MSFragger. Make sure the JAR (.jar extension) file is in the same directory as the 'ext' folder, which contains the libraries needed for reading raw files directly.
