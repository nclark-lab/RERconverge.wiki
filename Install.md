We provide three ways for you to use RERconverge package. 

## Install from the binary file


## Install from the Github repository


## 

you are highly recommended to install from the binary file, but you still need to install all R package dependencies separately excluding `devtools` in order to make it work.
   1. Make sure your R version is at least the version under which the binary was compiled. If not, install the latest version of R.
   2. Install the dependent packages by executing the install GitHub function within R as below. The installation may fail to install the entire package, but dependencies will be installed.
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge")
  ```
   3. Download the binary from `https://github.com/wgmao/RERconverge/tree/master/OS`.
   4. Open the Terminal application and change directory to that in which the binary is located. Then, execute the following command in the Terminal:
```R CMD INSTALL RERconverge_0.1.0_Mac.tgz```