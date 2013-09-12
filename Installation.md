## Overview
This guide will outline the steps required to analyze and generate HPS Data Summary Tapes (DSTs).  

## Preliminaries
Installation of LCIO and the HPS Event API will requires the following packages:
* ROOT
* CMake
* git

### Installing LCIO
The HPS DST Writer along with an example analysis described below will make use of the LCIO C++ API in order to read reconstructed LCIO files.  Instructions outlining the installation of LCIO along with an example analysis can be found [here](https://confluence.slac.stanford.edu/display/hpsg/Loading+LCIO+Files+into+ROOT).

### Building the HPS DST Writer and HPS Event API
All code used to write the DSTs along with the HPS Event API is available through github.  The code can be obtained by issuing the following command from a terminal,  

```
   git clone https://github.com/omar-moreno/hps_dst/
```

This will copy (clone) all code to a users local machine.  Once the code has been cloned, the binaries along with the ROOT dictionaries can be built by issuing the following commands  

```
    cd hps_dst/  
    make
```

This will create the binaries (in the bin/ directory) along with the shared library HpsEvent.so (in the lib/ directory) which contains the ROOT dictionary and HPS Event API.  Note that in order for the code to build correctly the environmental variables described during the installation of LCIO must be set correctly.

## The HPS DST Writer (Expert Only)
Generation of the HPS DSTs will be done as part of the data reconstruction process.

## DST Structure

## Basic Analysis