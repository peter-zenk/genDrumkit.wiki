# Architecture

##  Building Blocks

The tool consist of the following building blocks:

`genDrumkit` - the top level invocation script

`GDK` - top level package

`GDK/IMP`- the package containing the drum kit importers

`GDK/EXP`- the package containing the drum kit exporters

`GDK/DK`- the package containing classes for building the drum kit DB

`GDK/BLD`-  the package containig the builders. They are used by the importers after having read in the input data

## Flow of Operation

This is the main programm flow:

1. Read in command line, set parameters, configure importer and exporter

2. Import the source drum kit

3. Build the internal drum kit DB from the data read by the importer

4. Export the drum kit to the target format

Back [Home](https://github.com/peter-zenk/genDrumkit/wiki)
