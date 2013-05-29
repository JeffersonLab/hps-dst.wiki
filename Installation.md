## Preliminaries
Installation of LCIO and the HPS Event API will require the following packages:
* ROOT
* CMake
* git

## Installing LCIO
Writing analyses which read LCIO files directly requires installation of the LCIO C++ API.

## Installing the HPS Event API
All code used to write the DSTs along with the HPS Event API is available through github.  The code can be obtained by issuing the following command from a terminal  

`git clone https://github.com/omar-moreno/hps_dst/`  

This will copy all code to a users local machine.  Once the code has been acquired, the binaries along with the ROOT dictionaries can be built by issuing the following commands  

`cd hps_dst/`  

`make`  

This will create the binaries (in the bin/ directory) along with the shared library HpsEvent.so (in the lib/ directory) which contains the ROOT dictionary and HPS Event API.  Note that in order for the code to build correctly the environmental variables described during the installation of LCIO must be set correctly.