* [Abstract](#Abstract)
* [Usage](#Usage)

<a name="Abstract"/>
# Abstract #
Proteolytic 18O-labeling has been widely used in quantitative proteomics since it can uniformly label all peptides from different kind of proteins. There have been multiple algorithms and tools developed over the last few years to analyze high-resolution proteolytic 16O/18O labeled mass spectraanalyze high-resolution proteolytic 18O-labeled mass spectra. We have developed a software tool: O18Quant, which addresses two major issues in the previous developed tools.  First, O18Quant uses robust linear model (RLM) for peptide-to-protein ratio estimation. RLM can minimize the effect of outliers instead of iteratively removing them which is a common practice in other approaches. Second, the existing approaches lack applicable implementation which O18Quant is implemented using C# under Microsoft .net framework and R. It automatically calculates the peptide/protein relative ratio and provides a friendly graphic user interface (GUI) which allows the user to manually validate the quantification result at scan, peptide and protein levels. The intuitive GUI O18Quant can greatly enhance the user’s visualization and understanding of the data analysis. 

<a name="Usage">
# Usage #
ProteomicsTools -> Quantification -> O18

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/o18quant/Figure1.png)

**Figure 1** O18 Quantification calculator. The interface is used to calculate peptide/protein relative ratio automatically.
