#### Current status

This project has reached **step 3** in the [AViDD hit confirmation cascade](https://openlabnotebooks.org/avidd-filters-compound-filtering-sop-for-hit-to-lead/). 



***

## Library selection and initial screening efforts
**2023-10-25**  
This series was initiated by a high-throughput screen (HTS) on an [Enamine 6K covalent library](https://enamine.net/compound-libraries/covalent-libraries).The assay used was a DENV2 Rdrp [picogreen assay], looking at single-point % inhibition. The compounds that fulfilled the criteria: > Average inhibition HTS + 3×SD, looking only at values between 0-100%, were included in the selection. The cut-off using this calculation was 60% inhibition, generating 123 compounds for selection. These compounds were grouped into 62 clusters based on similarity and one compound was selected from each cluster; these were submitted for DENV2 Rdrp IC<sub>50</sub> in the picogreen assay. 

The compounds represented 4 different covalent warheads outlined below. Warhead one was present in 33 of the tested compounds, warhead two in 8, warhead three in 5, and warhead four in 16.   

<p align="left">
  <img width="600" height="120" src="https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/bd3346bb-26bb-4336-9fe6-6ee4df493e97">
</p>  



Of the 62 compounds tested for DENV2 Rdrp IC<sub>50</sub>, 22 compounds showed an IC<sub>50</sub> below 100 μM; 16 compounds with IC<sub>50</sub> below 30 μM. The most hits were with warhead 1 (10 compounds), while warhead 4 only produced 3 hits. As the prevalence seems to be for warhead 1 and 2 these will be the focus of further development. Notable for all hits are that they are all more fragment-like and an expansion should probably focus on expanding the compounds to try and probe the size-limitation of binding pocket.

![image](https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/0df53725-046f-4e45-8b50-820ff23dfd40)



***

**2023-11-01**  
Initial expansion of the two top warheads (1 and 2) was done by analyzing the HTS results in DataWarrior and looking for general trends in the data to guide expansion of the preliminary hits. The results are summarized below:  


![image](https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/99082866-3477-4dc4-b73e-57581445bf1b)
  

![image](https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/dad52d80-d0f5-4e31-858e-ffd1e21b7998)



***
**2023-11-15**  
Assay interference checks in the DENV2 Rdrp picogreen assay confirmed that a significant number of the original hits were not true hits. This reduced the number of hits from the assay to 6 compounds with an IC<sub>50</sub> below 30 μM. Furher checks in computational filters flagged catechol 3109 as a possible PAIN (false positive). With this reduction in data points a new expansion analysis was started. 

![image](https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/ac338a82-72cb-4d99-982c-3b3460316d55)
  

## Expansion efforts
**2023-12-12**  

The Enamine 6K covalent library used in the HTS for this series, has been screened against multiple of our proteins (one CHIKV protein and two SARS proteins). RA-2478 and RA-3118 are active on several of these proteins. Comparing the HTS data for the various proteins it because apparent that warhead 4 seems to be favored in the DENV Rdrp screen over the other warheads. 

<p align="left">
  <img width="880" height="540" src="https://github.com/StructuralGenomicsConsortium/CNP17-DENVRdrp-EnamineCovalent/assets/135242493/53de2fea-6894-41c1-b26d-6b488a772e26">
</p>  


