# Drum Kit Importer

## Dummy Importer

To create a default skeleton this ` dummy importer` exists that uses hard-coded settings.

Invocation:

`genDrumkit --impFmt DUMMY` 

`genDrumkit --impFmt DUMMY --kit_name ThisKit`


## Hydrogen Importer

This is the current default importer.

The Hydrogen drum kit format `<kit_name>.h2drumkit` basically is a (sometimes gzip'ed) tar archive containing the audio samples and a `drumkit.xml` file.

### Mapping from Instrument to Audio Channel
There are two options for generating the mapping from the instruments to the audio output channels.

By default the instruments will be generated with one internal output which can be connected to any of the (mono) audio channels.

If the source Hydrogen kit has stereo samples use option `-hg_stereo` and a left and a right internal will be created for each instrument. Each of the external output channels wil also be create as a left and a right output and the stereo instrument outputs  will be mapped to these external stereo audio outputs.

Please note that the number of audio outputs might be restricted depending on the target format (DrumGizmo supports 16 audio outputs which is 8 stereo audio outputs)

Please also see page [Map File](https://github.com/peter-zenk/genDrumkit/wiki/Map-File)

### Proposed Work Flow
The proposed workflow is this:

1. Check the Hydrogen file. Convert with default values.

2. Run the tool to create the template map file.

3. Edit the template map file and assign the instruments to outputs.

4. Run the tool with the map file to create the drum kit.

5. Test the generated drum kit with the target plugin (e.g. DrumGizmo).

### Example Invocations

#### Convert Hydrogen DB with default parameters:

`genDrumkit --hg_db <drum_kit>.h2drumkit`

#### Create map template CSV from  Hydrogen DB:

`genDrumkit --hg_db <drum_kit>.h2drumkit -hg_mode TPL`

This will create a `<drum_kit>.tmpl.csv` file.

#### Create map template CSV from  Hydrogen DB:

`genDrumkit --hg_db <drum_kit>.h2drumkit --channel_map <drum_kit>.csv`


Back to [Home](https://github.com/peter-zenk/genDrumkit/wiki)

