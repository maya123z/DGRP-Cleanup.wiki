Welcome to the DGRP-Cleanup wiki!

I created the DGRP-Cleanup package so that Drosophila scientists without a programming background can still make use of the powerful GWAS tools provided by the DGRP. While the website performs the primary analysis for you, it can still be difficult to parse the results that it outputs. This wiki serves as a foolproof guide for scientists to use the DGRP package regardless of their experience level with R.

NOTE: This is my very first R package, so if you have any suggestions for improvement, please don't hesitate to contact me using the Issues tab!

**Step 1: Install R**

This program runs on R. I'd recommend also installing RStudio, which provides a nicer user interface. Click [here](https://courses.edx.org/courses/UTAustinX/UT.7.01x/3T2014/56c5437b88fa43cf828bff5371c6a924/) for instructions on how to install both these programs on your computer.

If you're completely new to R, I'd recommend using free courses such as [DataCamp's Introduction to R](https://www.datacamp.com/courses/free-introduction-to-r) to get a handle on the basics. You definitely don't need to be an R expert to use this package, but it helps to have a basic understanding of syntax and usage.

**Step 2: Install the DGRP Package**

First, open the RStudio program. In the Console, type the following:

`install.packages("devtools")`

This will install another package that you need to access GitHub. Once the package is installed you need to load it:

`library(devtools)`

Finally, use the following command to install the DGRP package:

`install_github("maya123z/DGRP")`

To begin using the package, just load it with this command:

`library(DGRP)`

**Step 3: Load Your Data**

The [DGRP tool](http://dgrp2.gnets.ncsu.edu/) allows you to run GWAS by simply uploading your phenotypic data to their website. A few minutes later, they'll send you an email with a link to your results.

[in progress--more coming soon!]