# Introduction
#### IP4M: An integrated platform for mass spectrometry-based metabolomics data analysis
IP4M is an integrated platform for mass spectrometry-based metabolomics data analysis. It contains 60 independent tools which cover almost all the basic and advanced demands of computational metabolomics, including raw data visualization and peak picking, peak identification, peak table preprocessing, difference analysis, correlation analysis, cluster and sub-cluster analysis, linear regression analysis, pathway and enrichment analysis, ROC analysis, Venn analysis, sample size and power analysis, and many others (figure 1).<br> <br>
The strengths of IP4M are comprehensive functions and useful tools, rich knowledgebase, and options for customizable operations and integrated workflows. In the near future, some of the modules will be moved to an online platform. Comparing with existing non-commercial tools, IP4M made a step forward in 3 aspects. 1) Some ratio variables (intensity of product / intensity of substrate) will be generated and be involved in differential and correlation analysis. These ratios, which may reflect partially the acivity of metabolic enzymes and reactions, provided broader information than that of original metabolomics data. 2) A new method (GRaMM), which was designed and developed recently for the inter-correlation detection between metabolome and microbiome has been embedded. 3) The pathway analysis module with rich knowledgebase and extended algorithms is beneficial to data interpretation. Some demo outputs are shown as figure 2.<br> <br>


![](https://github.com/IP4M/manual/blob/master/img/fig1.png)
Figure 1<br><br>
![](https://github.com/IP4M/manual/blob/master/img/fig2.png)<br>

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
1.	Download "[IP4M-2.0-windows64.zip](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-windows64.zip)" and unzip the archive. 
2.	Launch the program with "IP4M.exe".<br><br>
Note that:All the necessary third-party binaries and libraries have been integrated already. No installation is required. Administrator privilege is required. The program has been tested in Windows 7 and Windows 10.<br>

#### For Linux users:
1.	Download "[IP4M_Ubuntu_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Ubuntu_Config.tar.gz)" and decompress it.
2.	Download "[IP4M-2.0-Linux64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-Linux64.tar.gz)" and decompress the archive.
3.	Run "sh quick_install.sh" in the IP4M directory.
4.	Launch the program with "IP4M".<br><br>
Note that:The program has been tested in Ubuntu 16.04 and Ubuntu 18.04.<br>

#### For MacOS users:
1. 	Download "[IP4M_Mac_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Mac_Config.tar.gz)" and decompress it.  
2.	Download "[IP4M-2.0-macOS64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-macOS64.tar.gz)" and decompress the archive.
3.	Run "sh quick_install.sh" in the IP4M directory.  
4.	Launch the program with "IP4M".<br><br>
Note that:The program has been tested in macOS Catalina version 10.15.<br> 

# Download
1 . [IP4M-2.0-windows64.zip](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-windows64.zip)  
2 . [IP4M-2.0-Linux64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-Linux64.tar.gz)<br>
3 . [IP4M-2.0-macOS64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-macOS64.tar.gz)<br>
4 . [IP4M_Ubuntu_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Ubuntu_Config.tar.gz)  
5 . [IP4M_Mac_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Mac_Config.tar.gz)  
6 . [IP4M-2.0-Demo data.zip](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-demo%20data.rar)  
7 . [Brief introduction 2.0.ppt](http://119.136.25.134:9007/source/download?fileName=IP4M-intro_2.0-20200220.pdf)  
8 . [Manual 2.0.pdf](http://119.136.25.134:9007/source/download?fileName=IP4M.manual_2.0-20200220.pdf)  
9 . [How to use.mp4 (video)](http://119.136.25.134:9007/source/download?fileName=IP4M.vedio.mp4)  

# Brief Manual
## See a detailed manual (.pdf) here.
#### 1.Interface structure and workflow
The software interface includes four parts: tools window, main window, task window and file window.
Workflow (Fig. 3): select a tool in tools window–> Set parameters and execute in main window –> View running status in task window –> View results in main and file window.
![](https://github.com/IP4M/manual/blob/master/img/fig3.png)
Fig.3 Workflow of usage 

Specific steps:
1) In the tools window, double-click the tool you want to use and the parameters setting panel will pop up automatically (fig. 4).

![](https://github.com/IP4M/manual/blob/master/img/fig4.png)
Fig.4 Select a tool

2) Use the default parameters or edit them as you want. Click the “Execute” button to run and the corresponding task information will appear in the task window (fig. 5).
![](https://github.com/IP4M/manual/blob/master/img/fig5.png)
Fig.5 Execute the task

3) When the task is finished, double-click the task to view the list of result files in main window and file window (Fig.6). Click the files to view the specific results (Fig.7).
![](https://github.com/IP4M/manual/blob/master/img/fig6.png)
Fig.6 View the results 1
![](https://github.com/IP4M/manual/blob/master/img/fig7.png)
Fig.7 View the results 2

4) If the task has failed, you can double-click the task item to view the log information (fig. 8). 
![](https://github.com/IP4M/manual/blob/master/img/fig8.png)
Fig.8 View the log information

5) Right-click on the task item and select ‘Rerun’ to edit the inputs and/or parameters as the error messages and then re-run the task (fig. 9).
![](https://github.com/IP4M/manual/blob/master/img/fig9.png)
Fig.9 Rerun the task

#### 2.Input files and formats
Raw data of mzXML, mzML and NetCDF formats and other files (peak table, sample information, compound list etc.) of tab-delimited text format are supported. 
The free software msconvert of ProteoWizard (http://proteowizard.sourceforge.net/) is recommended for converting raw data files from various instrument vendors to mzXML, mzML format. 
Table 1 The input files and formats for the modules.
| Module                                  | Tool                                                 | Input file (example file)               |
| --------------------------------------- | ---------------------------------------------------- | --------------------------------------- |
| Raw data preprocessing                  | LC-MS preprocessing                                  | cdf / mzXML / mzML                      |
|                                         | GC-MS preprocessing                                  |                                         |
| Peak annotation                         | LC-MS peak annotation                                | Peak table (file1)                      |
|                                         | GC-MS peak annotation                                | Peak table (file1); msp (file3)         |
| Peak table operations                   | Variable expansion                                   | Peak table with compound name (file2)   |
|                                         | Outlier processing                                   | Peak table (file2)                      |
|                                         | Zero filling                                         |                                         |
|                                         | Normalization                                        | Peak table (file2);                     |
| Sample-to-QC design file (file4)        | Sample-to-QC design file (file4)                     | Sample-to-QC design file (file4)        |
|                                         | Basic statistics summary                             | Peak table (file2)                      |
|                                         | Retrieve rows from peak table                        | Peak table (file2);                     |
| One-column metabolite list file (file5) | One-column metabolite list file (file5)              | One-column metabolite list file (file5) |
|                                         | Row averages by gorups                               | Peak table (file2);                     |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |
|                                         | Transformation                                       | Peak table (file2)                      |
|                                         |                                                      |                                         |
|                                         | Merge tables                                         |                                         |
| Statistical analysis                    | Student T-test                                       | Peak table (file2);                     |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |
|                                         | Wilcoxon-test                                        |                                         |
|                                         | Analysis of variance                                 |                                         |
|                                         | Kruskal-Wallis rank sum test                         |                                         |
|                                         | PCA                                                  | Peak table (file2)                      |
|                                         | PLSDA                                                | Peak table (file2);                     |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |
|                                         | OPLSDA                                               |                                         |
|                                         | SVM                                                  |                                         |
|                                         | RF                                                   |                                         |
|                                         | Boruta                                               |                                         |
|                                         | Biosigner                                            |                                         |
| Pathway and enrichment analysis         | Compounds ID mapping                                 | One-column metabolite list file (file5) |
|                                         | Pathway analysis                                     | Compound ID mapping results (file7)     |
|                                         | Enrichment analysis                                  |                                         |
| workflow                                | GC-MS data preprocessing workflow                    | cdf / mzXML / mzML                      |
|                                         |                                                      |                                         |
|                                         | LC-MS data preprocessing                             |                                         |
| workflow                                |                                                      | workflow                                |
|                                         | Statistical analysis                                 | Peak table (file2);                     |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |
|                                         | Pathway and enrichment analysis                      | One-column metabolite list file (file5) |
| Other tools                             | GLM on two groups                                    | Peak table (file2);                     |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |
|                                         | ROC analysis                                         |                                         |
|                                         | Hierarchical cluster analysis                        | Peak table (file2)                      |
|                                         |                                                      |                                         |
|                                         | Plot heatmap                                         |                                         |
|                                         | Subcluster analysis                                  |                                         |
| Correlation ana distance analysis       | Intra features correlation                           | Peak table (file2)                      |
|                                         |                                                      |                                         |
|                                         | Inter features correlation                           |                                         |
|                                         | Inter features partial correlation                   |                                         |
|                                         | Intercorrelation between metabolomics and microbiome | Peak table (file2);                     |
| Microbiome table (file8)                | Microbiome table (file8)                             | Microbiome table (file8)                |
| Data of covariates (file9)              | Data of covariates (file9)                           | Data of covariates (file9)              |
|                                         | Generate distance matrix                             | Peak table (file2)                      |
|                                         | Make distance heatmap                                | Distance matrix (file10)                |
|                                         | Retrieve pairs for Cytoscape                         | Distance or correlation matrix (file10) |
| Plotting tools                          | Plot venn diagram                                    | Identifiers list file (file11)          |
|                                         | Pairwise scatter plot                                | Peak table (file2)                      |
|                                         | Box plot                                             |                                         |
|                                         | Line or bar chart                                    |                                         |
|                                         | Violin plot                                          | Peak table (file2)                      |
| Sample-to-group design file (file6)     | Sample-to-group design file (file6)                  | Sample-to-group design file (file6)     |



# Bug report (contact)

[wjia@sjtu.edu.cn](mailto:wjia@sjtu.edu.cn);  
[chentianlu@sjtu.edu.cn](mailto:chentianlu@sjtu.edu.cn);
