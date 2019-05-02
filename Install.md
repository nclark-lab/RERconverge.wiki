# Ubuntu 14.04 (64 bit), Ubuntu 16.04 (64 bit)
1. Install R
   - add the following line to `/etc/apt/source.list`.
     - `deb https://cran.rstudio.com/bin/linux/ubuntu trusty/`
   - `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9`
   ```
   sudo apt-get update
   sudo apt-get install r-base
   ```
2. Install dependcies for `devtools`
   - `sudo apt-get install libssl-dev`
   - `sudo apt-get install libcurl4-openssl-dev`
3. Install R package dependcies
   ```
   devtools
   RColorBrewer
   gplots
   phytools
   ├──ape
   ├──maps
   ├──Rcpp
   geiger
   knitr
   RcppArmadillo   
   weights
   phangorn
   ```
4. Install from Github
   ```
   library(devtools)
   install_github("nclark-lab/RERconverge")
   ```


# CentOS 7 (64 bit)
1. Install R
   ```
   su
   yum install epel-release
   yum install R
   ```
2. Install dependcies for `devtools`
   ```
   su
   yum install openssl-devel.x86-64
   yum install libcurl-devel.x86_64
   ```
3. Install R package dependcies
   ```
   devtools
   RColorBrewer
   gplots
   phytools
   ├──ape
   ├──maps
   ├──Rcpp
   geiger
   knitr
   RcppArmadillo   
   weights
   phangorn
   ```
4. Install from Github
   ```
   library(devtools)
   install_github("nclark-lab/RERconverge")
   ```
   

# Win 7 (64 bit), Win 10 (64 bit)
1. Install R
   - `https://cran.r-project.org/bin/windows/base/`
2. Install Rtools
   - `https://cran.r-project.org/bin/windows/Rtools/`
   - add `Rtools\bin` to the `Path`
3. Install R package dependcies
   ```
   devtools
   RColorBrewer
   gplots
   phytools
   ├──ape
   ├──maps
   ├──Rcpp
   geiger
   knitr
   RcppArmadillo
   weights
   phangorn   
   ```
4. Install from Github
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge")
  ```
 
 
# Mac 10.13.1 (64 bit)
For Mac users, you are highly recommended to install from the binary file, but you still need to install all R package dependencies separately excluding `devtools` in order to make it work.
   - First, make sure your R version is at least the version under which the binary was compiled. If not, install the latest version of R.
   - Next, install the dependent packages by executing the install GitHub function within R as below. The installation may fail to install the entire package, but dependencies will be installed.
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge")
  ```
   - Download the binary from `https://github.com/wgmao/RERconverge/tree/master/OS`.
   - Finally, open the Terminal application and change directory to that in which the binary is located. Then, execute the following command in the Terminal:
   - `R CMD INSTALL RERconverge_0.1.0_Mac.tgz`
   - If you are interested in the development version of RERconverge, you need to install from the source.
   - If you find any installation/source issue, you can check [Install FAQ](./FAQ) for help. If you don't find a solution, submit an issue ticket.

If you are interested in installing from the source, please follow the steps shown below.
1. Install R
   - `https://cran.r-project.org/bin/macosx/`
2. Install dependcies for `devtools`
   - `https://www.xquartz.org/releases/XQuartz-2.7.11.html`
3. Install Xcode command line tools
   - `$ xcode-select --install`
4. Install `clang6` and `gfortran`
   - `https://cran.r-project.org/bin/macosx/tools/`
   - create `.bash_profile` in your home directory and add the following line 
     - `export PATH=/usr/local/clang6/bin:$PATH`
5. Install R package dependcies
   ```
   devtools
   RColorBrewer
   gplots
   phytools
   ├──ape
   ├──maps
   ├──Rcpp
   geiger
   knitr
   RcppArmadillo 
   weights
   phangorn  
   ```
6. **You are highly recommended to install the package in R command window and skip this step.** Rstudio has the problem to locate the `clang6` and `gfortran` compiler without extra configurations. We list a possible solution as follows but it may not work due to variations.

   - create `~/.R` folder
   - create `~/.R/Makevars` file
   - add the following lines to the file
   ```
   CC=/usr/local/clang6/bin/clang
   CXX=/usr/local/clang6/bin/clang++
   CXX11=/usr/local/clang6/bin/clang++
   ```
7. Install from Github in R/Rstudio 
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge")
  ```
