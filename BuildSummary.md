* [Abstract](#Abstract)
* [Citation](#Citation)
* [Usage](#Usage)
* [Papers Referred BuildSummary](#Papers)

<a name="Abstract"/>
#Abstract

The target-decoy database search strategy is widely accepted as a standard method for estimating the false discovery rate (FDR) of peptide identification, based on which peptide-spectrum matches (PSMs) from the target database are filtered. To improve the sensitivity of protein identification given a fixed accuracy (frequently defined by a protein FDR threshold), a post-processing procedure is often used that integrates results from different peptide search engines that had assayed the same dataset. In this work, we show that PSMs that are grouped by the precursor charge, the number of missed internal cleavage sites, the modification state, the numbers of protease termini and the proteins grouped by their unique peptide count should be filtered separately according to the given FDR. We also develop an iterative procedure to filter the PSMs and proteins simultaneously, according to the given FDR. Finally, we present a general framework to integrate the results from different peptide search engines using the same FDR threshold. Our method was tested with several shotgun proteomics datasets that were acquired by multiple LC/MS instruments from two different biological samples. The results showed a satisfactory performance. 

<a name="Citation">
#Citation

Sheng Q, Dai J, Wu Y, Tang H, Zeng R: BuildSummary: Using a Group-Based Approach To Improve the Sensitivity of Peptide/Protein Identification in Shotgun Proteomics. J Proteome Res 2012, 11(3):1494-1502. [[pubmed](http://www.ncbi.nlm.nih.gov/pubmed/22217156)]

<a name="Usage">
#Usage

###1 Tool Location
ProteomicsTools -> Summary -> BuildSummary-A general framework for assembling protein identifications

###2 Main Interface

![](https://raw.github.com/wiki/shengqh/RCPA.Tools/buildsummary/overview.png)

**Figure 1** Overview of BuildSummary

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
    **Figure 2** Mascot configuration

36. Filtering PSMs by score before FDR filtering
37. Filtering PSMs by expect value before FDR filtering
38. Mascot dat file list
39. Source spectrum file used to do database searching
40. Find MGF : parse source spectrum file name from mascot dat file.
41. Rename Dat : rename mascot dat file by corresponding source spectrum file.
42. Title format : the format of title in Mascot Generic Format file which contains experimental file name, scan, rentention time, charge etc. informations. The definition is located in MiscOptions.xml.

    ![](https://raw.github.com/wiki/shengqh/RCPA.Tools/buildsummary/DatasetSettingXTandem.png)
    **Figure 3** XTandem configuration

43. Ignore anticipated cleavage site : if the number of internal miss cleavage sites of the PSM is larger than user-defined search parameter, the PSM will be assumpted as anticipated and be removed.
44. Find Source : find the spectrum file used to do database searching from xml file.
45. Rename Xml : rename the xml file based on source file.

<a name="Papers"/>
#Papers Referred BuildSummary

1.	Zhou J, Zhang Y, Qi J, Chi Y, Fan B, Yu JQ, Chen Z: E3 Ubiquitin Ligase CHIP and NBR1-Mediated Selective Autophagy Protect Additively against Proteotoxicity in Plant Stress Responses. PLoS Genet 2014, 10(1):e1004116.
2.	Zhang WJ, Zhang WG, Zhang PY, Cao XM, He AL, Chen YX, Gu LF: The expression and functional characterization associated with cell apoptosis and proteomic analysis of the novel gene MLAA-34 in U937 cells. Oncology reports 2013, 29(2):491-506.
3.	Sun D, Zhang H, Guo D, Sun A, Wang H: Shotgun proteomic analysis of plasma from dairy cattle suffering from footrot: characterization of potential disease-associated factors. PLoS One 2013, 8(2):e55973.
4.	Jiang F, Wang C, Li R, Sheng Q, Hu C, Zhang R, Fang Q, Bao Y, Xiang K, Zeng R et al: Serum Proteome Changes in Healthy Subjects with Different Genotypes of NOS1AP in the Chinese Population. J Diabetes Res 2013, 2013:357630.
5.	Han C, Yin X, He D, Yang P: Analysis of proteome profile in germinating soybean seed, and its comparison with rice showing the styles of reserves mobilization in different crops. PLoS One 2013, 8(2):e56947.
6.	Tang K, Jiao N, Liu K, Zhang Y, Li S: Distribution and functions of TonB-dependent transporters in marine bacteria and environments: implications for dissolved organic matter utilization. PLoS One 2012, 7(7):e41204.
7.	Liu Y, Luo X, Hu H, Wang R, Sun Y, Zeng R, Chen H: Integrative proteomics and tissue microarray profiling indicate the association between overexpressed serum proteins and non-small cell lung cancer. PLoS One 2012, 7(12):e51748.
8.	Li R, Yu H, Xing R, Liu S, Qing Y, Li K, Li B, Meng X, Cui J, Li P: Application of nanoLC-MS/MS to the shotgun proteomic analysis of the nematocyst proteins from jellyfish Stomolophus meleagris. J Chromatogr B Analyt Technol Biomed Life Sci 2012, 899:86-95.
9.	Ding Y, Wu Y, Zeng R, Liao K: Proteomic profiling of lipid droplet-associated proteins in primary adipocytes of normal and obese mouse. Acta Biochim Biophys Sin (Shanghai) 2012, 44(5):394-406.
10.	Chang L, Villacorta L, Li R, Hamblin M, Xu W, Dou C, Zhang J, Wu J, Zeng R, Chen YE: Loss of perivascular adipose tissue on peroxisome proliferator-activated receptor-gamma deletion in smooth muscle cells impairs intravascular thermoregulation and enhances atherosclerosis. Circulation 2012, 126(9):1067-1078.
11.	Xue H, Lu B, Zhang J, Wu M, Huang Q, Wu Q, Sheng H, Wu D, Hu J, Lai M: Identification of serum biomarkers for colorectal cancer metastasis using a differential secretome approach. J Proteome Res 2010, 9(1):545-555.
12.	Wang X, Kuang T, He Y: Conservation between higher plants and the moss Physcomitrella patens in response to the phytohormone abscisic acid: a proteomics analysis. BMC Plant Biol 2010, 10:192.
13.	Song Y, Jiang Y, Ying W, Gong Y, Yan Y, Yang D, Ma J, Xue X, Zhong F, Wu S et al: Quantitative Proteomic Survey of Endoplasmic Reticulum in Mouse Liver. J Proteome Res 2010.
14.	Shao C, Liu Y, Ruan H, Li Y, Wang H, Kohl F, Goropashnaya AV, Fedorov VB, Zeng R, Barnes BM et al: Shotgun proteomics analysis of hibernating arctic ground squirrels. Mol Cell Proteomics 2010, 9(2):313-326.
15.	Liu J, Zheng S, Liu L, Li L, Feng Q: Protein profiles of the midgut of Spodoptera litura larvae at the sixth instar feeding stage by shotgun ESI-MS approach. J Proteome Res 2010, 9(5):2117-2147.
16.	Guo L, Ying W, Zhang J, Yuan Y, Qian X, Wang J, Yang X, He F: Tandem affinity purification and identification of the human TSC1 protein complex. Acta Biochim Biophys Sin (Shanghai) 2010, 42(4):266-273.
17.	Zhou H, Xiao Y, Li R, Hong S, Li S, Wang L, Zeng R, Liao K: Quantitative analysis of secretome from adipocytes regulated by insulin. Acta Biochim Biophys Sin (Shanghai) 2009, 41(11):910-921.
18.	Zhang XR, Xiang MH, Wu QQ, Li QS, Xu Y, Sun AG: [The tear proteomics analysis of conjunctivochalasis]. [Zhonghua yan ke za zhi] Chinese journal of ophthalmology 2009, 45(2):135-140.
19.	Yang G, Li Q, Ren S, Lu X, Fang L, Zhou W, Zhang F, Xu F, Zhang Z, Zeng R et al: Proteomic, functional and motif-based analysis of C-terminal Src kinase-interacting proteins. Proteomics 2009, 9(21):4944-4961.
20.	Ma DJ, Li SJ, Wang LS, Dai J, Zhao SL, Zeng R: Temporal and spatial profiling of nuclei-associated proteins upon TNF-alpha/NF-kappaB signaling. Cell Res 2009, 19(5):651-664.
21.	Li H, Xing X, Ding G, Li Q, Wang C, Xie L, Zeng R, Li Y: SysPTM: a systematic resource for proteomic research on post-translational modifications. Mol Cell Proteomics 2009, 8(8):1839-1849.
22.	Fu X, Fu N, Guo S, Yan Z, Xu Y, Hu H, Menzel C, Chen W, Li Y, Zeng R et al: Estimating accuracy of RNA-Seq and microarrays with proteomics. BMC Genomics 2009, 10:161.
23.	Sui S, Wang J, Yang B, Song L, Zhang J, Chen M, Liu J, Lu Z, Cai Y, Chen S et al: Phosphoproteome analysis of the human Chang liver cells using SCX and a complementary mass spectrometric strategy. Proteomics 2008, 8(10):2024-2034.
24.	Pan J, Chen HQ, Sun YH, Zhang JH, Luo XY: Comparative proteomic analysis of non-small-cell lung cancer and normal controls using serum label-free quantitative shotgun technology. Lung 2008, 186(4):255-261.
25.	Ning ZB, Li QR, Dai J, Li RX, Shieh CH, Zeng R: Fractionation of complex protein mixture by virtual three-dimensional liquid chromatography based on combined pH and salt steps. J Proteome Res 2008, 7(10):4525-4537.
26.	Liu GY, Nie P, Zhang J, Li N: Proteomic analysis of the sarcosine-insoluble outer membrane fraction of Flavobacterium columnare. J Fish Dis 2008, 31(4):269-276.
27.	Li RX, Chen HB, Tu K, Zhao SL, Zhou H, Li SJ, Dai J, Li QR, Nie S, Li YX et al: Localized-statistical quantification of human serum proteome associated with type 2 diabetes. PLoS One 2008, 3(9):e3224.
28.	Dong M, Ding G, Zhou J, Wang H, Zhao Y, Huang H: The effect of trophoblasts on T lymphocytes: possible regulatory effector molecules--a proteomic analysis. Cell Physiol Biochem 2008, 21(5-6):463-472.
29.	Zhang L, Zhu H, Lun Y, Yan D, Yu L, Du B, Zhu X: Proteomic analysis of macrophages: a potential way to identify novel proteins associated with activation of macrophages for tumor cell killing. Cellular & molecular immunology 2007, 4(5):359-367.
30.	Zhang L, Lun Y, Yan D, Yu L, Ma W, Du B, Zhu X: Proteomic analysis of macrophages: a new way to identify novel cell-surface antigens. J Immunol Methods 2007, 321(1-2):80-85.
31.	Chen P, Zhang L, Li X, Wang X, Cao R, Liu Z, Xiong J, Peng X, Wei Y, Ying X et al: Evaluation of strategy for analyzing mouse liver plasma membrane proteome. Sci China C Life Sci 2007, 50(6):731-738.
32.	Chen P, Zhang L, Li X, Wang X, Cao R, Liu Z, Xiong J, Peng X, Wei Y, Ying X et al: Evaluation of strategy for analyzing mouse liver plasma membrane proteome. Sci China C Life Sci 2007, 50(6):731-738.
33.	Chen M, Ying W, Song Y, Liu X, Yang B, Wu S, Jiang Y, Cai Y, He F, Qian X: Analysis of human liver proteome using replicate shotgun strategy. Proteomics 2007, 7(14):2479-2488.
34.	Chen P, Li X, Sun Y, Liu Z, Cao R, He Q, Wang M, Xiong J, Xie J, Wang X et al: Proteomic analysis of rat hippocampal plasma membrane: characterization of potential neuronal-specific plasma membrane proteins. J Neurochem 2006, 98(4):1126-1140.
35.	Jin WH, Dai J, Li SJ, Xia QC, Zou HF, Zeng R: Human plasma proteome analysis by multidimensional chromatography prefractionation and linear ion trap mass spectrometry identification. J Proteome Res 2005, 4(2):613-619.
36.	Dai J, Shieh CH, Sheng QH, Zhou H, Zeng R: Proteomic analysis with integrated multiple dimensional liquid chromatography/mass spectrometry based on elution of ion exchange column using pH steps. Anal Chem 2005, 77(18):5793-5799.
