* [Abstract](#Abstract)
* [Usage](#Usage)
    * [TurboRaw2MGF](#TurboRaw2MGF) 
	    * [Global Parameters](#sdglobal)
	    * [Peak Picking](#sdpp)
	    * [Transition Grouping](#sdgrouping)
	    * [Filter Criteria](#sdfilter)

<a name="Abstract"/>
#Abstract

Isobaric labelling technique coupled with high resolution mass spectrometry has been widely employed in the proteomics workflows requiring relative quantification. For each high resolution tandem mass spectrum (MS/MS), it can be used not only to identify the peptide it derived from, but also to quantify the peptide from different samples by reporter ions simultaneously. Since isobaric related ions act as noises in database searching, the MS/MS spectrum should be preprocessed before peptide/protein identification. In this paper, we demonstrated that there were a lot of high frequency, high abundance isobaric related ions in MS/MS spectrum. By combining removing isobaric related ions with deisotoping and deconvolution in MS/MS preprocessing procedure, the peptide/protein identification sensitivity improved significantly. A user-friendly software TurboRaw2MGF (v2.0) has been implemented for converting  raw TIC data files to mascot generic format files which can be downloaded for free from https://github.com/shengqh/RCPA.Tools/releases as part of the software suite ProteomicsTools. 

<a name="Usage">
#Usage

###1 Tool Location
ProteomicsTools -> Format -> TurboRaw2MGF

<a name="TurboRaw2MGF">
###2 TurboRaw2MGF

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/turboraw2mgf/main.png)
    **Figure 1** Overview of TurboRaw2MGF.

In the upper panel, user can add, remove or clean the raw files waiting for conversion. User can also save the file locations to a list file or load the file locations from a saved list file.

A target directory is also required to save the converted MGF files.

<a name="sdglobal">
####2.1 Global option

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/turboraw2mgf/global.png)
   **Figure 2** Global parameters.

- Scan title format: there are three scan title formats allowed:
	- {Raw File Name}.{First Scan Number}.{Last Scan Number}.{Precursor Charge}.dta
	- {Raw File Name}, Cmpd {Scan Number}, +MSn({Precursor Mz}), {Retention Time} min
	- Cmpd {Scan Number}, +MSn({Precursor Mz}), {Retention Time} min
- Precursor mass weight range: only the spectrum with singly charged precursor mass within this range will be exported.
- Minimum ion intensity: only the ions with intensity equals/larger than this value will be considered.
- Minimum ion count: only the spectrum with ions more than this value will be considered.
- Absolute total ion intensity threshold: only the spectrum with absolute total ion intensity larger than this value will be considered.
- Default charge: for those spectra without precursor charge information, those default charge will be exported to MGF file
- Keep top X peaks in 100 Daltons: only X ions will be kept in each 100 Daltons window.
- Parallel mode: conversion of multiple files in multiple threads mode
- Group by scan mode: 
- Calculate base line (noise) from the lowest X percent of whole chromatograph.

<a name="sdpp">
####2.2 Peak Picking
  
![](https://raw.github.com/wiki/shengqh/RCPA.Tools/turboraw2mgf/isobaric.png)
    **Figure 3** Peak picking parameters.
  
- By baseline (noise) : A scan is initialized as valid whose product ion intensity is larger than X folds of base line.
- By highest peak : For the data without consistent base line, a scan is initialized as valid whose product ion intensity is larger than X percentage of highest ion.

 