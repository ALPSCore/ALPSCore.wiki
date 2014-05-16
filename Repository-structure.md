# Repository structure
The directory structure of the main repository is as follows:

    root
     | 
     --- import        Imported source code from svn.
     |    |            Files will be moved to the appropriate module once created
     |    |
     |    --- src
     |    --- test
     |
     --- common        Files that are common to all modules
     |
     --- <module1>     A module
     |    |
     |    --- include  Include files for the module
     |    --- src      Sources for the module
     |    --- test     Test sources for the module
     |
     --- <module2>
     .
     .
     .

