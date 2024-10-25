## Software Repositories
* [MTP-VB6](https://github.com/NCAR/MTP-VB6) - the Visual Basic 6 (VB6) code written by MJ Mahoney (Private - must be logged in to view)
  * Documentation
    * [MJ's MTP website](https://wayback.archive-it.org/3544/20200921233637/https://archive.eol.ucar.edu/raf/instruments/MTP/www/index.html)
    * [Operating Instructions](https://wayback.archive-it.org/3544/20200921233637/https://archive.eol.ucar.edu/raf/instruments/MTP/www/notes/software/checklist/checklist.html)
    * Additional information from Julie Haggerty
      * [MTP Usage & Data Analysis Checklist (Julie’s version)](https://docs.google.com/document/d/1FFd02FoR4PCoDOZwmuVQvxK-S3BvfDJbR3EXiqKbrog) (under development)
      * [RaobMan Functionality (Julie's version)](https://docs.google.com/document/d/17flHZP07ctlwlleg2hQdlezEhkq-Ft7j3OS-V7FnS7A)
* [MTP-LabView ](https://github.com/NCAR/MTP-LabView)- a LabView replacement for the VB6 MTPH_ctrl software written at DLR (Private - must be logged in to view)
* This repo - Python/Qt code currently being written at NCAR to replace all of the VB6 code. Currently contains replacements for MTPH_ctrl and the real-time viewing and processing parts of MTPbin (Private - must be logged in to view)

## Documentation
* [Instrument page on EOL website](https://www.eol.ucar.edu/instruments/microwave-temperature-profiler) 
Externally-available information on the MTP
* [Doxygen-generated documentation](https://www.eol.ucar.edu/raf/instruments/MTP/apidocs/root/html/index.html) from the now defunct nimbus integration. _Should replace this link with python document_
  * A copy of the code and documentation can be found in barolo:/net/opt_lnx/local_el7/janine/MTP-ADS/mtpbin (Only accessible from the EOL internal network)
    ```
    > matlab -nodesktop -nosplash
    > run compare_<PROJ>_MTP.m
    ```
* Nomenclature
  * ATP = Atmospheric Temperature Profiles
  * FL_RC = flight level retrieval coefficients
  * MBTAvg = Measured brightness Temperature
  * REF = Random Everything File

## [Jenkins build server](http://jenkins.eol.ucar.edu/jenkins/job/MTP/)
(Only accessible from the EOL internal network) 
