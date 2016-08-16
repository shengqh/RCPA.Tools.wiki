* [Abstract](#Abstract)
* [Usage](#Usage)
    * [Location](#location) 
	* [Options](#options)
	* [Step by step](#step)

<a name="Abstract"/>
#Abstract

A promising strategy that is available for quantifying rates of protein synthesis is the administration of heavy water (deuterium oxide, D2O) to living organisms. In this strategy, mass spectrometry is used to monitor the kinetics of deuterium incorporation into the newly synthesized protein molecules, and the kinetics of deuterium enrichment are calculated over a time-course experiment. Currently, however, there are few freely available software for deuterium enrichment analysis based on high resolution mass spectrometry data.
We have developed a user friendly software, DeuteriumCalculator, that efficiently extracts the chromatograph information of identified peptides from high resolution mass spectrometry data and calculates the extent of deuterium enrichment based on isotopomer distribution. A real data example is given to demonstrate the effectiveness and output format of the software.
DeuteriumCalculator is designed to facilitate D2O-based protein turnover research by automating the most time-consuming step in the data analysis: calculation of the extent of deuterium enrichment from the mass spectrometry data. DeuteriumCalculator is expected to substantially expedite the process of deuterium enrichment analysis. It can be downloaded for free as part of the ProteomicsTools software suite at https://github.com/shengqh/RCPA.Tools

<a name="Usage">
#Usage

<a name="location">
###1 Tool Location
ProteomicsTools -> Quantification -> Deuterium Calculator

<a name="options">
###2 Options

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/DeuteriumCalculator/main.png)
    **Figure 1** Overview of DeuteriumCalculator.

- Input raw files (Raw/mzData/mzXml): browse used raw files in noredundant/peptide file
- Browse Noredundant/Peptide File: browse tab-delimitered text file for deuterium calculation.
	- Load button: load experimental information from source file and put into "time point setup" panel.
- Time point setup: setup the experimental to time point map.
	- Pattern: regex pattern used to extract time point from experimental name.
	- Merge: select multiple experimental name and merge them as one time point
	- Rename: rename the time point name (must be digital only)
- Precursor tolerance (ppm): precursor tolerance in ppm used to extract isotopimers from high resolution mass spectrometry data
- Minimum profile length: minimum profile length for isotopimers extraction
- Minimum isotopic percentage (0 ~ 1): minimum isotpic percentage for theoretical profile construction which will be used for deuterium calculation
- Thread count: maximum processor used in calculation
- Draw image: draw image for each peptide-spectrum-match for validation
- Exclude isotopic 0 in calculation: calculate the deuterium calculation using different formula (see manuscript)
- Use peptide in all time point only: use peptide in all time point for deuterium of protein estimation
- Overwrite old result: overwrite old result if it already exists

<a name="step">
###2 Step by step
- Input raw files by click "Add"
- Browse source file by click "Browse Noredundant/Peptide File"
- Click "Load" button to load experimental information from source file and put into "time point setup" panel.
- Setup regex pattern to extract time from experimental name, or merge/rename manually in time point panel
- Setup options
- Click "Go" to run the software.


