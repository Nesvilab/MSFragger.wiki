
## Preparing Input Files
For Thermo .raw files, we recommend converting to .mzML (see [tutorial](https://msfragger.nesvilab.org/tutorial_convert.html) on using ProteoWizard's msconvert tool), but some workflows can be performed with the .raw file directly. 

Bruker .d files can be used with most common workflows. See the table below for full compatibility information.

![](https://raw.githubusercontent.com/Nesvilab/MSFragger/master/images/workflow_support.png)

## Downloading MSFragger
If you haven't downloaded MSFragger before, please complete steps 1-3. To upgrade to the most recent version from a previously downloaded version (JAR file), skip to step 3. Make sure Oracle Java 8 Runtime Environment is [installed](https://www.java.com/en/download/manual.jsp).

1.	Complete the [license agreement form](https://umich.flintbox.com/?embed=true#technologies/a8dd00a2-c057-4125-823b-adffac748490).
2.	Download the initial release of MSFragger software using instructions received by email.
3.	Once you download the initial version of MSFragger, update to the latest one (under the same license terms as the original) from the [upgrade site](https://msfragger.arsci.com/upgrader/). **To read directly from Thermo (.raw) or Bruker (.d) spectral files, download the .zip version and unzip/decompress. Make sure the JAR (.jar extension) file is in the same directory as the 'ext' folder, which contains the libraries needed for reading raw files directly.**
