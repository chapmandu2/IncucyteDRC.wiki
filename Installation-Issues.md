### Basic Installation
In principle the `IncucyteDRC` package should be able to be installed using the following command in R:

`install.packages('IncucyteDRC)`

This will install the latest version of the package from CRAN and associated dependencies.  However, you may wish to install the development version from github which can be done as follows:

`devtools::install_github('chapmandu2/IncucyteDRC')`

### Installing the right version of the `DT` package
The DT package from RStudio is responsible for generating the nice looking tables in the IncucyteDRC shiny app.  However the version on CRAN that will be installed automatically is version 0.1 which contains some bugs.  The fix is to install version 0.1.3 from Github using the following command:
`devtools::install_github('rstudio/DT@014bdf7')`

### Problems with dependencies
You may get errors that some packages that `IncucyteDRC` depends on haven't installed correctly, in particular the `drc` package and some of its dependencies don't install correctly.  The way to resolve this is to look at the errors and determine at each point which package is causing the issue, then try to install this package on its own.  You can then drill down and find the actual package that is causing the issue.  

For example, `IncucyteDRC` depends on `drc` which depends on `car` which depends on `pbkrtest` which depends on `lme4`.  In principle R should figure all of this out and install what needs to be installed for you, but if the `lme4` package hasn't been updated for your version of R then it won't install and every other package that depends on it also won't install.  A common fix for the problem package is to install from source like so:

`install.packages('lme4', type='source')`

If this still doesn't work, it might be because your computer doesn't have the tools to compile the code of other languages that may be in the package.  At this point it becomes hard to give advice as it depends on the language and your computer's operating system, but on Mac OSX at least installing the Mac OSX Developer Tools from Apple should install the relevant compilers.
