  1. Make sure your R version is at least the version under which the binary was compiled. If not, install the latest version of R.
  2. Install the dependent packages by executing the install GitHub function within R as below. The installation may fail to install the entire package, but dependencies will be installed.
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge", dependencies = T)
  ```
   3. Download the binary from `https://github.com/wgmao/RERconverge/tree/master/OS`.
   4. Open the Terminal application and change directory to that in which the binary is located. Then, execute the following command in the Terminal:
```R CMD INSTALL RERconverge_0.1.0_Mac.tgz```