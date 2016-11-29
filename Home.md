# Macros sets for TBSM
## Overview
This is project with m4 macros for create TBSM model. You are write config file by m4 syntax. m4 is parse this file and generate radshell. This radshell can be exports to TBSM software and creates service model for future used.

Version is alfa, but working. Can be running by any \*nix platform with **m4** packet. Windows can be used too, but **m4** for Win install needs.

## Use

1. Create the file `model-name.m4` with definitions your model
1. Launch m4 by commands: `m4 ../m4/radshell.m4 model-name.m4 > model-name.radsh`
1. Export radsh to TBSM: `cat model-name.radsh | rad_radshell`

## Syntax
Now support next commands:
