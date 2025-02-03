We provide three ways for you to use RERconverge package. **We highly recommended to install from the binary file.** The binary file and Docker image are stable versions of RERconverge package and they may be not up to date. If you are interested in the latest version, you have to install from the Github repository. **If you meet any problem during the installation, you are welcome to create a new issue and we will help you to resolve it.**

## Install from the binary file
You are highly recommended to install from the binary file, but you still need to install all R package dependencies separately excluding `devtools` in order to make it work. See below for detailed instructions.

## Install from the Github repository
We provide instructions below for installation on **Ubuntu 14.04** (64 bit), **Ubuntu 16.04** (64 bit), **CentOS 7** (64 bit), **Win 7** (64 bit), **Win 10** (64 bit) and **Mac 10.13.1** (64 bit).

## Use the Docker image
If you have trobules with the installation and you're familiar with Docker, we provide a Docker image (Docker Hub:wem26/rerconverge) for you to use RERconverge. Also we provide a brief [instruction](./Docker) on how to set up Docker.


# PLATFORM-SPECIFIC INSTRUCTIONS

# Mac
### Install from the binary files
For Mac users, you are highly recommended to install from the binary file, but you still need to install all R package dependencies separately excluding `devtools` in order to make it work.
   1. Make sure your R version is at least the version under which the binary was compiled. If not, install the latest version of R.
   2. Install the dependent packages by executing the install GitHub function within R as below. The installation may fail to install the entire package, but dependencies will be installed.
  ```
  library(devtools)
  install_github("nclark-lab/RERconverge")
  ```
   3. Download the binary from the [release](https://github.com/nclark-lab/RERconverge/releases) page.
   4. Open the Terminal application and change directory to that in which the binary is located. Then, execute the following command in the Terminal:
```R CMD INSTALL Mac_Big_Sur_R_4.0.0.RERconverge_0.1.0.tgz```
   - If you are interested in the development version of RERconverge, you need to install from the source (see below).
   - If you find any installation/source issue, you can check [Install FAQ](./FAQ) for help. If you don't find a solution, submit an issue ticket.

### Install from source
If you are **interested in installing from the source** or **the binary file doesn't work for you**, please follow the steps shown blow to install from source. The instructions are mainly based on the following post and many thanks to @kjf319 for directing us to this great resource.
```
https://thecoatlessprofessor.com/programming/cpp/r-compiler-tools-for-rcpp-on-macos/
```

0. If you have troubles with previously installed `clang`, please follow the guidance above to remove old installation files.

1. Install R, Rstudio from the official website
  - `https://cran.r-project.org/bin/macosx/`

2. Install `Xcode command line tools` and appropriate `gfortran` based on the macOS version
  - You can install `Xcode command line tools` by typing `xcode-select --install` in the Terminal
  - You can find `gfortran` installation files from `https://github.com/fxcoudert/gfortran-for-macOS/releases`. You need to select the appropriate version based on your macOS and processors.
  - If this installation does not work, visit `https://cran.r-project.org/bin/macosx/tools/` to get the universal gfortran installer.
  - macOS may stop you from installing the `gfortran`. You can type `sudo spctl --master-disable` in the Terminal and try to install again. After installation, you can restore your setting by typing `sudo spctl --master-enable`,

3. Install `devtools` package.

4. Install the RERconverge from source
```
library(devtools)
install_github("nclark-lab/RERconverge")
```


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
 
 