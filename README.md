GSU 2026 Workshop on Biostatistics and Bioinformatics: Empowering Your Study Through Federated Learning: PDA and the New MOSAiC Framework
==============================================
   
Privacy-preserving Distributed Algorithms (PDA) is a federated learning framework for statistical analyses using multi-site data. In this demo session we will use synthetic data to run PDA example projects. 

1. Install R (v4.4.3 or later) and Rstudio:
  - https://posit.co/download/rstudio-desktop/
  
2. Install R packages in Rstudio using the script:
```r
install.packages(c('data.table', 'table1', 'lme4', 'ggplot2', 'jsonlite', 'minqa', 'numDeriv')) 
require(jsonlite)
require(minqa)
require(numDeriv)
require(data.table)
require(table1) 
require(lme4)
require(ggplot2)
```

3. Download practice R code to your folder (Code -> Download ZIP): 
- https://github.com/chongliang-luo/GSU_workshop/
  
4. Install the `pda` package. 
For this workshop we will use the pda package. We can install it from CRAN or GitHub. 
```r
# Install PDA from CRAN:
install.packages("pda")
library(pda)

# Or you can install the latest version from GitHub:
install.packages("devtools")
library(devtools)
devtools::install_github("penncil/pda")
library(pda)
```
You can also directly source the functions we will be using from Github (no need to install the whole package).
```r
source('https://github.com/Penncil/pda/raw/master/R/pda.R')
source('https://github.com/Penncil/pda/raw/master/R/DLM.R')
source('https://github.com/Penncil/pda/raw/master/R/dlmm.R')
source('https://github.com/Penncil/pda/raw/master/R/ODAL.R')
```
 
5. We will use the online whiteboard "Canva" for discussion during the demo session. Link here:
- https://canva.link/iz2gi6dnu3074j2
