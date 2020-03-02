# Introduction
#### IP4M: An integrated platform for mass spectrometry-based metabolomics data analysis
IP4M is an integrated platform for mass spectrometry-based metabolomics data analysis. It contains 58 independent tools which cover almost all the basic and advanced demands of computational metabolomics, including raw data visualization and peak picking, peak identification, peak table preprocessing, difference analysis, correlation analysis, cluster and sub-cluster analysis, linear regression analysis, pathway and enrichment analysis, ROC analysis, Venn analysis, sample size and power analysis, and many others (figure 1). <br> <br>
The strengths of IP4M are comprehensive functions and useful tools, rich knowledgebase, and options for customizable operations and integrated workflows. In the near future, some of the modules will be moved to an online platform. Comparing with existing non-commercial tools, IP4M made a step forward in 3 aspects. 1) Some ratio variables (intensity of metabolite1 / intensity of metabolite2) will be generated and be involved in differential and correlation analysis. These ratios, which may reflect partially the alterations of metabolic enzymes and reactions, provided broader information than that of traditional metabolomics data. 2) A new method (GRaMM), which was designed and developed recently for the inter-correlation detection between metabolome and microbiome has been embedded. 3) The pathway analysis module with rich knowledgebase and extended algorithms is beneficial to data interpretation. Some demo outputs are shown as figure 2.<br> <br>


![](https://github.com/IP4M/manual/blob/master/img/image1.png)
Figure 1<br><br>
![](https://github.com/IP4M/manual/blob/master/img/image2.png)<br>

Figure 2

# Availability and requirements
**Source code and manual:** [https://github.com/IP4M](https://github.com/IP4M)  
**Software:** [http://IP4M.cn](http://IP4M.cn)  
**Operating system(s) :** Windows 2007 or 2010; Ubuntu 16.04 or 18.04; macOS Catalina 10.15  
**Programming language :** Java, Perl, R, Eclipse RCP  
**License :** GNU GPL.V3  
**Restrictions to non-academic use :** licence needed

# Installations
#### For Windows users:
1.	Download "IP4M-2.0-windows64.zip" and unzip the archive. 
2.	Launch the program with "IP4M.exe".<br><br>
Note that:
All the necessary third-party binaries and libraries have been integrated already.
No installation is required. Administrator privilege is required.
The program has been tested in Windows 7 and Windows 10.<br>

#### For Linux users:
1.	Install "libwebkitgtk", execute command line "sudo apt-get install libwebkitgtk-dev" in terminal.
2.	Install Perl (>5.8) and Perl modules "File::Basename" "Try::Tiny" "Data::Dumper" "File::Path" "Scalar::Util" "Carp" "POSIX" "FindBin" "File::Copy" "File::Copy::Recursive" "Getopt::Long" "Cwd". Linux OS already has Perl installed and Perl modules can be installed from the Comprehensive Perl Archive Network (CPAN).
3.	Install R version 3.6.2 (Dark and Stormy Night) and R packages "ape" "biosigner" "Boruta" "Cairo" "car" "caret" "circlize" "ComplexHeatmap" "dplyr" "e1071" "erah" "forcats" "ggplot2" "ggpubr" "ggrepel" "gplots" "gramm4R" "gtools" "Hmisc" "KEGGgraph" "magrittr" "maptools" "metaMS" "mixOmics" "mzR" "pastecs" "pROC" "PRROC" "purrr" "pwr" "randomForest" "readr" "ropls" "stringr" "SummarizedExperiment" "tibble" "tidyr" "imputeLCMD" "ppcor" "tidyverse" "Rgraphviz" "RJSONIO". To download R from https://www.r-project.org/ and install packages from CRAN and Bioconductor.
4.	Download "IP4M-2.0-Linux64.tar.gz" and decompress the archive.
5.	Launch the program with "IP4M".<br><br>
Note that:
The program has been tested in Ubuntu 16.04 and Ubuntu 18.04.<br>

#### For MacOS users:
1.	Install Perl (>5.8) and Perl modules "File::Basename" "Try::Tiny" "Data::Dumper" "File::Path" "Scalar::Util" "Carp" "POSIX" "FindBin" "File::Copy" "File::Copy::Recursive" "Getopt::Long" "Cwd". Mac OS X already has Perl installed, while Perl modules can be installed from the Comprehensive Perl Archive Network (CPAN).
2.	Install R version 3.6.2 (Dark and Stormy Night) and R packages "ape" "biosigner" "Boruta" "Cairo" "car" "caret" "circlize" "ComplexHeatmap" "dplyr" "e1071" "erah" "forcats" "ggplot2" "ggpubr" "ggrepel" "gplots" "gramm4R" "gtools" "Hmisc" "KEGGgraph" "magrittr" "maptools" "metaMS" "mixOmics" "mzR" "pastecs" "pROC" "PRROC" "purrr" "pwr" "randomForest" "readr" "ropls" "stringr" "SummarizedExperiment" "tibble" "tidyr" "imputeLCMD" "ppcor" "tidyverse" "Rgraphviz" "RJSONIO". To download R from https://www.r-project.org/ and install packages from CRAN and Bioconductor.
3.	Download "IP4M-2.0-macOS64.tar.gz" and decompress the archive.
4.	Launch the program with "IP4M".<br><br>
Note that:
The program has been tested in macOS Catalina version 10.15.<br> 

# Download
1 . [IP4M-2.0-windows64.zip](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-windows64.zip)  
2 . [IP4M-2.0-Linux64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-Linux64.tar.gz)<br>
3 . [IP4M-2.0-macOS64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-macOS64.tar.gz)<br>
4 . [IP4M-2.0-Demo data.zip](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-demo%20data.rar)  
5 . [Brief introduction 2.0.ppt](http://119.136.25.134:9007/source/download?fileName=IP4M-intro_2.0-20200220.pdf)  
6 . [Manual 2.0.pdf](http://119.136.25.134:9007/source/download?fileName=IP4M.manual_2.0-20200220.pdf)  
7 . [How to use.mp4 (video)](http://119.136.25.134:9007/source/download?fileName=IP4M.vedio.mp4)  

# Bug report (contact)

[wjia@sjtu.edu.cn](mailto:wjia@sjtu.edu.cn);  
[chentianlu@sjtu.edu.cn](mailto:chentianlu@sjtu.edu.cn);
