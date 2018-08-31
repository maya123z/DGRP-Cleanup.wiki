Welcome to the DGRP wiki!

I created the DGRP package so that Drosophila scientists without a programming background can still make use of the powerful GWAS tools provided by the DGRP. While the website performs the primary analysis for you, it can still be difficult to parse the results that it outputs. This wiki serves as a foolproof guide for scientists to use the DGRP package regardless of their experience level with R.

**Step 1: Install R**

This program runs on R. I'd recommend also installing RStudio, which provides a nicer user interface. Click [here](https://courses.edx.org/courses/UTAustinX/UT.7.01x/3T2014/56c5437b88fa43cf828bff5371c6a924/) for instructions on how to install both these programs on your computer.

**Step 2: Install the DGRP Package**

First, open the RStudio program. In the Console, type the following:

`install.packages("devtools")`

This will install another package that you need to access GitHub. Once the package is installed you need to load it:

`library(devtools)`

Finally, use the following command to install the DGRP package:

`install_github("maya123z/DGRP")`

To begin using the package, just load it with this command:

`library(DGRP)`