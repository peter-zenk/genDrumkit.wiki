# Drum Kit Importer

## Hydrogen Importer

The Hydrogen drum kit format <some_kit>.h2drumkit basically is a (sometimes gzip'ed) tar archive containing the audio samples and a "drumkit.xml" file.

The proposed workflow is this.

1. Check the Hydrogen file. Convert with default values.

2. Run the tool to create the template map file.

3. Edit the template map file and assign the instruments to outputs.

4. Run the tool with the map file to create the drum kit.

5. Test the generated drum kit with the target plugin.