# Mac
### 1. Incompatible library version: RERconverge.so requires version 3.5.0 or later, but libRlapack.dylib provides version 3.4.0 ###
- This problem occurs on Mac system and it happens when you successfully install the package and try to load the package in R. This is because our binary package is compiled using the latest R (3.5.0, spring 2019) and your R version is 3.4.0 or earlier. There are two solutions to this problem and **the first solution is highly recommended**.
  - Install latest version of R.
  - You can download https://github.com/wgmao/RERconverge/blob/master/Solution/libRlapack.dylib and put it in the corresponding directory **/Library/Frameworks/R.framework/Versions/3.5/Resources/lib/**. If the folder doesn't exist, you may need to create it accordingly.

# Win
### 1. ERROR: loading failed for 'i386'
- Try to reinstall RTools **https://cran.r-project.org/bin/windows/Rtools/** with the latest version.