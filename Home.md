# Welcome to the LIONirs wiki! 

To get an overview of the LIONirs toolbox please refer to paper: [Tremblay, J., Martínez-Montes, E., Hüsser, A., Caron-Desrochers, L., Lepage, C., Pouliot, P., Vannasing, P., Gallagher, A., 2022. LIONirs: flexible Matlab toolbox for fNIRS data analysis. J Neurosci Methods 370, 109487. https://doi.org/10.1016/j.jneumeth.2022.109487](https://pubmed.ncbi.nlm.nih.gov/35090901/)

[Hands on sessions NIRx workshop Montréal, 2026](https://drive.google.com/drive/folders/1pjAOIDghhh6xL9eQ4aVL-suu1IiHzeF_?usp=sharing)

Here you can find a quick tutorial on how to [set up](https://docs.google.com/presentation/d/1kWCITPu62xIepZABLoQmXD_V_u11wpBs/edit?usp=sharing&ouid=106381737618325688521&rtpof=true&sd=true).

Development is currently done under windows, it is compatible with Matlab versions from 2014 to 2024. Matlab 2025 is not supported yet due to major change in the interface. However, we try to support compatibility as much as possible. If an error occurs with your installation, please post the issue.

Refer to the main [documentation](https://drive.google.com/file/d/1yj86FlxmSt-NE_ngpEg9LSGlNkyb_sRy/view?usp=sharing) for a more detailed description of the different functions. 

A [tutorial](https://drive.google.com/drive/folders/1uKvqUuVujiCpgYOE7u6KNcdSoEdbEN7m?usp=sharing) shows how to read .nirs or .snirf format. LIONirs needs the function developed in Homer3 to write and read .snirf format. To use .snirf format, please download the latest version of [Homer3](https://github.com/BUNPC/Homer3/commits/master/) to use the snirf class definition.  

A [tutorial ](https://drive.google.com/drive/folders/1f2NTUQe_3L7UILX1nB_udw9wCk2gwHVD?usp=sharing) introduces 3dMTG project construction with a template MRI. 

A [tutorial](https://drive.google.com/drive/folders/1N9dmRj9je7ZZVQvm4Erw2M2Ozn_sHuEg?usp=sharing) introduces how to read multimodal data using NIRScout equipment (NIRx).

A [tutorial](https://drive.google.com/drive/folders/19ddVBS_pOEb6SsC0K2b6hZHc0Xta8xNx?usp=sharing) introduces semi-automatic artifact rejection and manual revision in the displayGUI.

[Tutorial](https://drive.google.com/drive/folders/1MX8FFEt3dzxuvbt53o1cPXv5ZKUCp8uR?usp=sharing) to introduces task-based analysis. To show how to
read data and convert them in hemodynamic concentration HbO, HbR. Perform data average and GLM and apply statistics (One sample, unpaired t-test, ANOVA)

A [tutorial](https://drive.google.com/drive/folders/1TLh-hNeSdCaDT-CVMl_m41S6NXCD0yNO?usp=sharing) explores resting-state coherence. 

A [tutorial](https://drive.google.com/drive/folders/1Vl3ee_FXCp8CxReubUBbAfzbEqGBHa7H?usp=sharing) shows how to create an automated batch pipeline. 
These external tutorials about how to use the SPM batch editor could also be usefull:  
https://en.wikibooks.org/wiki/SPM/Batch
https://andysbrainbook.readthedocs.io/en/stable/SPM/SPM_Short_Course/SPM_06_Scripting.html

Some additional [examples](https://drive.google.com/drive/folders/1GVFAR2u0jAogV92Djtw4iTzDS7jchaZr?usp=sharing).


# FAQ - Here some additional short tutorials on specific questions. 

[How to update the toolbox using github desktop ? ](https://github.com/JulieTremblay3/LIONirs/files/8879866/UpdateLIONirs.using.GITHUB.desktop.pptx)

[How To create ROI definition (.zone) ?](https://github.com/user-attachments/files/26637377/How.To.Create.ROI.definition.zone.pptx)

[How to average many subjects at the channel level ? ](https://github.com/user-attachments/files/26636205/How.to.average.many.subjects.pptx)


## MRI template segmented for 3DMTG

Cap digitalize example 
[CapScout_Digitalize.zip](https://github.com/JulieTremblay3/LIONirs/files/10922450/CapScout_Digitalize.zip)


MRI Template adult segmented [Adult_MNItemplate.zip](https://github.com/JulieTremblay3/LIONirs/files/10922426/Adult_MNItemplate.zip)

MRI Template 33 to 44 months segmented
[nihpd_asym_33-44m_segmented3dMTG.zip](https://github.com/JulieTremblay3/LIONirs/files/11031425/nihpd_asym_33-44m_segmented3dMTG.zip) see https://nist.mni.mcgill.ca/infant-atlases-0-4-5-years/ 

MRI Template 7-11 years segmented [nihpd_asym_07.0-11.0_segmented3dMTG.zip](https://github.com/JulieTremblay3/LIONirs/files/10924392/nihpd_asym_07.0-11.0_segmented3dMTG.zip) see https://nist.mni.mcgill.ca/pediatric-atlases-4-5-18-5y/

MRI Template 4.5-8.5 years segmented
[nihpd_asym_04.5-08.5_segmented3dMTG.zip](https://github.com/JulieTremblay3/LIONirs/files/10924397/nihpd_asym_04.5-08.5_segmented3dMTG.zip) see https://nist.mni.mcgill.ca/pediatric-atlases-4-5-18-5y/


## HRF

[How to do a grand average or average times courses from several data set.pptx](https://github.com/JulieTremblay3/LIONirs/files/10873964/How.to.do.a.grand.average.or.average.times.courses.from.severals.data.set.pptx)
[GrandAverageSpeech.zip](https://github.com/JulieTremblay3/LIONirs/files/10873976/GrandAverageSpeech.zip)



[How to create custom onset to model HRF.pptx](https://docs.google.com/presentation/d/1yuWa78HY3kjopatMcLy-TTzyCfHsumrk/edit?usp=sharing&ouid=106381737618325688521&rtpof=true&sd=true)

## Connectivity
[How to plot a connectivity cluster as a topography in DisplayGUI?](https://docs.google.com/presentation/d/12pmiQNDAJsPqe_CgDdJaBNeO_fhzb8yG/edit?usp=sharing&ouid=106381737618325688521&rtpof=true&sd=true)

[How to adjust the threshold to display only a percentage of the strongest link?](https://github.com/JulieTremblay3/LIONirs/files/9190756/How.to.adjust.threshold.to.display.only.the.pptx)

[How to define connectogram color for specific region?](https://github.com/JulieTremblay3/LIONirs/files/9190767/How.to.define.connectogram.color.for.specific.region.pptx)

## Others
[How to use target PCA to remove cardiac artifact in EEG without ECG ?](https://github.com/JulieTremblay3/LIONirs/files/9192044/How.to.use.target.PCA.to.remove.cardiac.artifact.without.ECG.pptx)

[How to use target PCA to remove blink artifact in EEG ?](https://github.com/JulieTremblay3/LIONirs/files/10179173/How.to.use.target.PCA.to.remove.blink.artifact.pptx)

[How to add a new function in the menu ?](https://github.com/JulieTremblay3/LIONirs/files/12291430/HowToAddANewFunction_LIONirs.pptx)

[How to create connection and index file for Neuronic 3D viewer ?](https://github.com/user-attachments/files/26907789/How.to.create.index.and.connection.file.for.neuronic.3d.viewer.pptx)
