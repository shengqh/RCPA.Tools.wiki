* [Abstract](#Abstract)
* [Citation](#Citation)
* [Usage](#Usage)
* [Paper Cited BuildSummary](#Papers)

<a name="Abstract"/>
# Abstract #
The target-decoy database search strategy is widely accepted as a standard method for estimating the false discovery rate (FDR) of peptide identification, based on which peptide-spectrum matches (PSMs) from the target database are filtered. To improve the sensitivity of protein identification given a fixed accuracy (frequently defined by a protein FDR threshold), a post-processing procedure is often used that integrates results from different peptide search engines that had assayed the same dataset. In this work, we show that PSMs that are grouped by the precursor charge, the number of missed internal cleavage sites, the modification state, the numbers of protease termini and the proteins grouped by their unique peptide count should be filtered separately according to the given FDR. We also develop an iterative procedure to filter the PSMs and proteins simultaneously, according to the given FDR. Finally, we present a general framework to integrate the results from different peptide search engines using the same FDR threshold. Our method was tested with several shotgun proteomics datasets that were acquired by multiple LC/MS instruments from two different biological samples. The results showed a satisfactory performance. 

<a name="Citation">
# Citation #
Sheng Q, Dai J, Wu Y, Tang H, Zeng R: BuildSummary: Using a Group-Based Approach To Improve the Sensitivity of Peptide/Protein Identification in Shotgun Proteomics. J Proteome Res 2012, 11(3):1494-1502. [[pubmed](http://www.ncbi.nlm.nih.gov/pubmed/22217156)]

<a name="Usage">
# Usage #
ProteomicsTools -> Summary -> BuildSummary-A general framework for assembling protein identifications

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/buildsummary/overview.png)

1. Filtering peptide/protein identification result by False Discovery Rate
2. FDR Level : Protein / Peptide / Unique Peptide
3. If FDR Level is protein, then set the maximum peptide FDR
4. False discovery rate calculation formula : global/target
  * Global FDR = 2 * N(decoy) / (N(decoy) + N(target))
  * Target FDR = N(decoy) / N(target)
5. Grouping PSMs by precursor charge before FDR filtering (PSM : peptide-spectrum match)
6. Grouping PSMs by number of missed internal cleavage sites before FDR filtering
7. Grouping PSMs by modification state before FDR filtering
8. The PSM will be considered as modified if its peptide sequence contains user-defined amino acid and that amino acid is modified
9. Filtering PSMs with minmum peptide sequence length limitation.
10. Protein database file (in fasta format)
11. Access number format, used to parse protein name from both searching result and protein database. The definition is located in MiscOptions.xml.
12. Decoy database pattern. The decoy database can be built from : ProteomicsTools -> Database -> Reversed Database Builder
13. Contaminant pattern. The contaminant protein name pattern. Those proteins will be removed after FDR filtering.
14. Remove all entries from decoy database.
15. When combining searching results from multiple search engines, how to resolve conflict PSMs. Lowest Qvalue : keep the PSM with lowest Q-Value. DiscardAll : drop all PSMs.
16. Enabled : including this dataset in final result
17. Name : dataset name
18. Filter by precursor tolerance : when searching high-resolution data using large mass tolerance (such like 3da), filtering PSMs with narrow precursor tolerance to increase peptide identification sensitivity and accuracy.
19. Consider isotopic peaks : when searching high-resolution data using large mass tolerance (such like 3da),  filtering PSMs considering the observed precursor ion as second/third isotopic peaks.
20. Using dynamic precursor tolerance : using PSMs passed strict filtering parameters as references to generate the precursor difference distribution and calculate dynamic ppm tolerance for mono/second/third isotopic peaks.
21. Filtering PSM by XCorr before FDR filtering
22. Filtering PSM by DeltaCn before FDR filtering
23. Filtering PSM by spRank before FDR filtering
24. Sequest result directory list or zipped directory/outs file list
25. Add : add Sequest search result directory which contains dta/out files or dtas/outs files.
26. Remove : remove selected entries
27. Add subdirs : browse harddisk, select the root directory of search result and add sub directories into directory/file list.
28. Load : load directory/file list from saved list file.
29. Save : save directory/file list into list file.
30. Add zip files : browse and add zipped dta/out directories or zipped outs files into list.
31. Go : run program with current setting.
32. Cancel : cancel build procedure.
33. Load param : load parameters from parameter file.
34. Save param : save parameters to parameter file.
35. Close : close current program.

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/buildsummary/DatasetSettingMascot.png)

36. Filtering PSMs by score before FDR filtering
37. Filtering PSMs by expect value before FDR filtering
38. Mascot dat file list
39. Source spectrum file used to do database searching
40. Find MGF : parse source spectrum file name from mascot dat file.
41. Rename Dat : rename mascot dat file by corresponding source spectrum file.
42. Title format : the format of title in Mascot Generic Format file which contains experimental file name, scan, rentention time, charge etc. informations. The definition is located in MiscOptions.xml.

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/buildsummary/DatasetSettingXTandem.png)

43. Ignore anticipated cleavage site : if the number of internal miss cleavage sites of the PSM is larger than user-defined search parameter, the PSM will be assumpted as anticipated and be removed.
44. Find Source : find the spectrum file used to do database searching from xml file.
45. Rename Xml : rename the xml file based on source file.

