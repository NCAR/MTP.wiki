# Software Repositories
* [MTP-VB6](https://github.com/NCAR/MTP-VB6) - the Visual Basic 6 (VB6) code written by MJ Mahoney (Private - must be logged in to view)
  * Documentation
    * [MJ's MTP website](https://archive.eol.ucar.edu/raf/instruments/MTP/www/index.html)
    * [Operating Instructions](https://archive.eol.ucar.edu/raf/instruments/MTP/www/notes/software/checklist/checklist.html)
    * [Additional information from Julie Haggerty](https://docs.google.com/document/d/1FFd02FoR4PCoDOZwmuVQvxK-S3BvfDJbR3EXiqKbrog) (under development)
* [MTP-LabView ](https://github.com/NCAR/MTP-LabView)- a LabView replacement for the VB6 MTPH_ctrl software written at DLR (Private - must be logged in to view)
* This repo - Python/Qt code currently being written at NCAR to replace all of the VB6 code. Currently contains replacements for MTPH_ctrl and the real-time viewing and processing parts of MTPbin (Private - must be logged in to view)

# [Instrument page on EOL website](https://www.eol.ucar.edu/instruments/microwave-temperature-profiler) 
Externally-available information on the MTP

# [Jenkins build server](http://jenkins.eol.ucar.edu/jenkins/job/MTP/)
(Only accessible from the EOL internal network) 

# Additional Documentation
Documentation related to MTP is spread across the EOL web presence and linked to from here. 

1. [Doxygen-generated documentation](https://www.eol.ucar.edu/raf/instruments/MTP/apidocs/root/html/index.html)n for the now defunct nimbus integration
    * To regenerate and redeploy Doxygen documentation, run "scons deploydox"
