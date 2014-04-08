* [Abstract](#Abstract)
* [Citation](#Citation)
* [Usage](#Usage)
    * [SRMDistiller](#SRMDistiller) 
	    * [Global Parameters](#sdglobal)
	    * [Peak Picking](#sdpp)
	    * [Transition Grouping](#sdgrouping)
	    * [Filter Criteria](#sdfilter)
    * [SRMValidator ](#SRMValidator) 
	    * [File Mode](#svfilemode)
	    * [Transition Mode](#svtransitionmode)
	    * [Compund Mode](#svcompoundmode)

<a name="Abstract"/>
#Abstract

With high sensitivity and reproducibility, selected reaction monitoring (SRM) has become increasingly popular in proteome research for targeted quantification of low abundance proteins and post translational modification. SRM is also well accepted in other mass-spectrometry based research areas such as lipidomics and metabolomics, which necessitates the development of easy-to-use software for both post-acquisition SRM data analysis and quantification result validation. Here, we introduce a software tool SRMBuilder, which can automatically parse SRM data in multiple file formats, assign transitions to compounds, match light/heavy transition/compound pairs and provide a user-friendly graphic interface to manually validate the quantification result at transition/compound/sample level. SRMBuilder will greatly facilitate processing of the post-acquisition data files and validation of quantification result for SRM. 

<a name="Citation">
#Citation

1.	Sheng Q, Wu C, Su Z, Zeng R: SRMBuilder: a user-friendly tool for selected reaction monitoring data analysis. Journal of bioinformatics and computational biology 2011, 9 Suppl 1:51-62.
 [[pubmed](http://www.ncbi.nlm.nih.gov/pubmed/22144253)]

<a name="Usage">
#Usage

###1 Tool Location
ProteomicsTools -> Quantification -> SRMBuilder

<a name="SRMDistiller">
###2 SRMDistiller

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/srmdistiller.png)
    **Figure 1** Overview of SRMBuilder.

<a name="sdglobal">
####2.1 Global parameters

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/globalparameters.png)
   **Figure 2** Global parameters.

- Smooth peak using Savitzky Golay 5 point algorithm : the original chromatograph will be smoothed using Savitzky Golay 5 point algorithm.
- Deduct base line for ratio calculation : all ion in scan will deduct baseline first, then be used to calculate the ratio. Also, the linear regression model will be asked to pass the original point ([0,0]).
- Calculate ratio by area: the ratio will be calculated by area. Otherwise, the ratio from linear regression will be used.
- Calculate base line (noise) from the lowest X percent of whole chromatograph.

<a name="sdpp">
####2.2 Peak Picking
  
![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/peakpicking.png)
    **Figure 3** Peak picking parameters.
  
- By baseline (noise) : A scan is initialized as valid whose product ion intensity is larger than X folds of base line.
- By highest peak : For the data without consistent base line, a scan is initialized as valid whose product ion intensity is larger than X percentage of highest ion.

<a name="sdgrouping">
####2.3 Transition Grouping

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/grouping.png)
    **Figure 4** Transition groups parameters.

- Precursor/Product ion m/z tolerance (da) : The tolerance used to match actual precursor/product ion to predefined precursor/product ion.
- Maximum light/heavy precursor m/z distance (da) : It was used to limit the light/heavy transition lookup procedure when grouping by real data.
- Grouping by pre-defined SRM transition file: Matching actual data with predefined transition file. Currently ATAQS format is recommended, sample.
- Retention time tolerance: the tolerance used to match actual transition with predefined transition.
- Decoy pattern: the decoy pattern defined at object name in predefined file, which indecates that corresponding transition entry is decoy transition.
- Grouping by real data: if user doesn't know the predefinition of transitions, user can try this option to pair/assemble transitions/compounds automatically.

<a name="sdfilter">
####2.4 Filter criteria

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/filter.png)
    **Figure 5** Filter parameters.

- minimum signal to noise: only the transition whose S/N of both light and heavy transitions are larger than tolerance is valid.
- linear regression correlation coefficient tolerance: a valid transition pair should have high correlation coefficient
- minimum valid scan count: the minimum scan count that a valid transition should contain.
- minimum valid transition pair : for large scale transition experimental, one compound may contains multiple transitions. The tolerance is used to validate the compound.

<a name="SRMValidator">
###3 SRMValidator

<a name="svfilemode">
####3.1 File Mode

It is used to validate transitions/compounds in each file. Based on chromatograph, user can easier distinglish the correct elution time window from noise. Even wrong elution time window is selected, user can manually adjust the elution time window by selecting correct range in chromatograph using mouse left button, clicking "Set Selected Scans Valid" at popup menu. All other transitions in same compound will be synthesized simultaneously.

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/validator_filemode.png)

**Figure 6** Interface of SRMValidator file mode. 

<a name="svtransitionmode">
####3.2 Transition Mode

It is used to validate individual transition by chromatograph and linear correlation image. The elution time window can be adjustment in this chromatograph. And all other transitions in same compound will be synthesized simultaneously too.

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/validator_filemode_transition.png)

**Figure 7** Interface of SRMValidator transition mode. 

<a name="svcompoundmode">
####3.3 Compound Mode

It is used to validate compound/transition cross multiple samples. Based on elution time windows of same transition in multiple samples, user may determinate correct elution time window and correct the wrong identifications. Also, user can select correct compound quantification result and output them only.

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/srmbuilder/validator_compoundmode.png)

**Figure 8** Interface of SRMValidator compound mode. 