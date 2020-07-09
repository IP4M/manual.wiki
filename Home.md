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
2.	Launch the program with "IP4M.exe".<br>
Note that:All the necessary third-party binaries and libraries have been integrated already. No installation is required. Administrator privilege is required. The program has been tested in Windows 7 and Windows 10.<br>

#### For Linux users:
1.	Download "[IP4M_Ubuntu_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Ubuntu_Config.tar.gz)" and decompress it.
2.	Download "[IP4M-2.0-Linux64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-Linux64.tar.gz)" and decompress the archive.
3.	Run "sh quick_install.sh" in the IP4M directory.
4.	Launch the program with "IP4M".<br>
Note that:The program has been tested in Ubuntu 16.04 and Ubuntu 18.04.<br>

#### For MacOS users:
1. 	Download "[IP4M_Mac_Config.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M_Mac_Config.tar.gz)" and decompress it.  
2.	Download "[IP4M-2.0-macOS64.tar.gz](http://119.136.25.134:9007/source/download?fileName=IP4M-2.0-macOS64.tar.gz)" and decompress the archive.
3.	Run "sh quick_install.sh" in the IP4M directory.  
4.	Launch the program with "IP4M".<br>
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
## See a detailed manual (.pdf) [here](http://119.136.25.134:9007/source/download?fileName=IP4M.manual_2.0-20200220.pdf) .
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
<escape>
<table>
<thead>
  <tr>
    <th>Module</th>
    <th>Tool</th>
    <th>Input file (example file)</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">Raw data preprocessing</td>
    <td>LC-MS preprocessing</td>
    <td rowspan="2">cdf / mzXML / mzML</td>
  </tr>
  <tr>
    <td>GC-MS preprocessing</td>
  </tr>
  <tr>
    <td rowspan="2">Peak annotation</td>
    <td>LC-MS peak annotation</td>
    <td>Peak table (file1)</td>
  </tr>
  <tr>
    <td>GC-MS peak annotation</td>
    <td>Peak table (file1); msp (file3)</td>
  </tr>
  <tr>
    <td rowspan="9">Peak table operations</td>
    <td>Variable expansion</td>
    <td>Peak table with compound name (file2)</td>
  </tr>
  <tr>
    <td>Outlier processing</td>
    <td rowspan="2">Peak table (file2)</td>
  </tr>
  <tr>
    <td>Zero filling</td>
  </tr>
  <tr>
    <td>Normalization </td>
    <td>Peak table (file2);<br>Sample-to-QC design file (file4)</td>
  </tr>
  <tr>
    <td>Basic statistics summary</td>
    <td>Peak table (file2)</td>
  </tr>
  <tr>
    <td>Retrieve rows from peak table</td>
    <td>Peak table (file2);<br>One-column metabolite list file (file5)</td>
  </tr>
  <tr>
    <td>Row averages by gorups</td>
    <td>Peak table (file2);<br>Sample-to-group design file (file6)</td>
  </tr>
  <tr>
    <td>Transformation </td>
    <td rowspan="2">Peak table (file2)<br> </td>
  </tr>
  <tr>
    <td>Merge tables </td>
  </tr>
  <tr>
    <td rowspan="11">Statistical analysis</td>
    <td>Student T-test</td>
    <td rowspan="4">Peak table (file2);<br>Sample-to-group design file (file6)</td>
  </tr>
  <tr>
    <td>Wilcoxon-test</td>
  </tr>
  <tr>
    <td>Analysis of variance </td>
  </tr>
  <tr>
    <td>Kruskal-Wallis rank sum test</td>
  </tr>
  <tr>
    <td>PCA</td>
    <td>Peak table (file2)</td>
  </tr>
  <tr>
    <td>PLSDA</td>
    <td rowspan="6">Peak table (file2);<br>Sample-to-group design file (file6)</td>
  </tr>
  <tr>
    <td>OPLSDA</td>
  </tr>
  <tr>
    <td>SVM</td>
  </tr>
  <tr>
    <td>RF</td>
  </tr>
  <tr>
    <td>Boruta</td>
  </tr>
  <tr>
    <td>Biosigner </td>
  </tr>
  <tr>
    <td rowspan="3">Pathway and enrichment analysis</td>
    <td>Compounds ID mapping</td>
    <td>One-column metabolite list file (file5)</td>
  </tr>
  <tr>
    <td>Pathway analysis </td>
    <td rowspan="2">Compound ID mapping results (file7)</td>
  </tr>
  <tr>
    <td>Enrichment analysis</td>
  </tr>
  <tr>
    <td rowspan="4">workflow</td>
    <td>GC-MS data preprocessing workflow</td>
    <td rowspan="2">cdf / mzXML / mzML<br> </td>
  </tr>
  <tr>
    <td>LC-MS data preprocessing<br>workflow</td>
  </tr>
  <tr>
    <td>Statistical analysis</td>
    <td>Peak table (file2);<br>Sample-to-group design file (file6)</td>
  </tr>
  <tr>
    <td>Pathway and enrichment analysis</td>
    <td>One-column metabolite list file (file5)</td>
  </tr>
  <tr>
    <td rowspan="5">Other tools</td>
    <td>GLM on two groups</td>
    <td rowspan="2">Peak table (file2);<br>Sample-to-group design file (file6)</td>
  </tr>
  <tr>
    <td>ROC analysis</td>
  </tr>
  <tr>
    <td>Hierarchical cluster analysis</td>
    <td rowspan="3">Peak table (file2)<br> </td>
  </tr>
  <tr>
    <td>Plot heatmap </td>
  </tr>
  <tr>
    <td>Subcluster analysis</td>
  </tr>
  <tr>
    <td rowspan="7">Correlation ana distance analysis</td>
    <td>Intra features correlation</td>
    <td rowspan="3">Peak table (file2)<br> </td>
  </tr>
  <tr>
    <td>Inter features correlation</td>
  </tr>
  <tr>
    <td>Inter features partial correlation </td>
  </tr>
  <tr>
    <td>Intercorrelation between metabolomics and microbiome</td>
    <td>Peak table (file2);<br>Microbiome table (file8)<br>Data of covariates (file9)</td>
  </tr>
  <tr>
    <td>Generate distance matrix</td>
    <td>Peak table (file2)</td>
  </tr>
  <tr>
    <td>Make distance heatmap</td>
    <td>Distance matrix (file10)</td>
  </tr>
  <tr>
    <td>Retrieve pairs for Cytoscape</td>
    <td>Distance or correlation matrix (file10)</td>
  </tr>
  <tr>
    <td rowspan="5">Plotting tools</td>
    <td>Plot venn diagram </td>
    <td>Identifiers list file (file11)</td>
  </tr>
  <tr>
    <td>Pairwise scatter plot</td>
    <td rowspan="3">Peak table (file2)</td>
  </tr>
  <tr>
    <td>Box plot</td>
  </tr>
  <tr>
    <td>Line or bar chart</td>
  </tr>
  <tr>
    <td>Violin plot</td>
    <td>Peak table (file2)<br>Sample-to-group design file (file6)</td>
  </tr>
</tbody>
</table>
</escape>

# Example of input files
#### 1) Peak table (file1)
![](https://github.com/IP4M/manual/blob/master/img/example1.png)

#### 2) Peak table (file2)
![](https://github.com/IP4M/manual/blob/master/img/example2.png)

#### 3) msp file (file3)
![](https://github.com/IP4M/manual/blob/master/img/example3.png)

#### 4) Sample-to-QC design file (file4)
![](https://github.com/IP4M/manual/blob/master/img/example4.png)

#### 5) One-column metabolite list file (file5)
![](https://github.com/IP4M/manual/blob/master/img/example5.png)

#### 6) Sample-to-group design file (file6)
![](https://github.com/IP4M/manual/blob/master/img/example6.png)

#### 7) Compound ID mapping results (file7)
![](https://github.com/IP4M/manual/blob/master/img/example7.png)

#### 8) Microbiome table (file8)
![](https://github.com/IP4M/manual/blob/master/img/example8.png)

#### 9) Data of covariates (file9)
![](https://github.com/IP4M/manual/blob/master/img/example9.png)

#### 10)Distance matrix (file10)
![](https://github.com/IP4M/manual/blob/master/img/example10.png)

#### 11) Identifiers list file (file11)
![](https://github.com/IP4M/manual/blob/master/img/example11.png)

# 3.Demos of the outputs of main modules 
All the intermediate and final results are exported as .txt (data and tables) or .pdf (figures) files.

![](https://github.com/IP4M/manual/blob/master/img/fig10.png)
Figure10. Outputs of LC-MS preprocessing (peak identification)

![](https://github.com/IP4M/manual/blob/master/img/fig11.png)
Figure11. Outputs of GC-MS peak annotation with the identified peak table and detailed information files.

![](https://github.com/IP4M/manual/blob/master/img/fig12.png)
Figure12. Basic statistics computation.

![](https://github.com/IP4M/manual/blob/master/img/fig13.png)
Figure13. Results of t-test.

![](https://github.com/IP4M/manual/blob/master/img/fig14.png)
Figure14. The results by OPLSDA

![](https://github.com/IP4M/manual/blob/master/img/fig15.png)
Figure15. The results by SVM.

![](https://github.com/IP4M/manual/blob/master/img/fig16.png)
Figure16. The results by Boruta.

![](https://github.com/IP4M/manual/blob/master/img/fig17.png)
Figure17. The results by Biosgner.

![](https://github.com/IP4M/manual/blob/master/img/fig18.png)
Figure18. Compound ID mapping.

![](https://github.com/IP4M/manual/blob/master/img/fig19.png)
Figure19. Pathway bubble plot and pathway bar plot.

![](https://github.com/IP4M/manual/blob/master/img/fig20.png)
Figure20. Outputs of LC-MS preprocessing workflow.

![](https://github.com/IP4M/manual/blob/master/img/fig21.png)
Figure21. outputs of statistical analysis workflow.

![](https://github.com/IP4M/manual/blob/master/img/fig21.png)
Figure22. outputs of other tools.

# Bug report (contact)

[wjia@sjtu.edu.cn](mailto:wjia@sjtu.edu.cn);  
[chentianlu@sjtu.edu.cn](mailto:chentianlu@sjtu.edu.cn);
