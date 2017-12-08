Many protocols entail checksums to indicate transmission errors. With the __checksum feature__ of URH you can take advantage of that and see if you demodulated and decoded your messages correctly. Furthermore, URH takes care of recalculating checksums when generating manipulated data.

## Configure Field Types
Before we can work with checksums we need to ensure, that we have at least one CHECKSUM Fieldtype (``` Edit ``` -> ``` Options ``` -> ``` Fieldtypes ```). By default there is one CHECKSUM Fieldtype called _checksum_. If you previously installed a version of URH less or equal to 1.6.6 this Fieldtype is called _crc_.

![Fieldtypes](https://github.com/jopohl/urh/blob/master/data/screenshots/fieldtypes_checksum.png)

If you do not have a CHECKSUM Fieldtype simply add one using the :heavy_plus_sign: button on the right.

## Working with Checksums in Analysis
### Assign Label
Next, we need a protocol and assign a label to it with the caption of the CHECKSUM Fieldtypes configured before. Consider this example:
![Checksum protocol](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_1.png)

Note, that a default checksum is already calculated and compared to the actual content of the label for the selected message. In this case, the checksum does not match -- we need to configure it first!

### Configure Checksum Label
To enter the configuration dialog you can either
* use the right click menu in protocol label list view on bottom left and choose ``` Edit Protocol Label ``` 
* select the label in the central table, right click and choose ``` Edit Protocol Label [label name] ```

The following dialog will show up:
![Checksum dialog](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_dialog.png)

In the above table you can configure your labels. As we have a label with type CHECKSUM the advanced settings on the bottom show up. Here we can set the options for the checksum. First you need to choose the __category__ of your checksum. The default is generic, where you can configure a CRC polynomial. If you have a protocol using [Wireless Short Packet Standard](http://hes-standards.org/doc/SC25_WG1_N1493.pdf) you can switch category to __Wireless Short Packet (WSP)__ and the checksum configuration becomes this:

![Checksum dialog wsp](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_dialog_wsp.png)

This is mostly self-explanatory, so we take a deeper look at the __generic__ category, shown a bit larger in this picture:

![Checksum dialog generic](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_dialog_generic.png)

In this example we use the predefined CC1101 CRC function. When selecting a CRC function, the CRC polynomial, start value and final XOR will get updated accordingly. Of course, you can edit these values manually if no predefined CRC fits to your protocol.

Last thing we need to configure are the data ranges over which the CRC gets calculated. Often, you will get away with one range. When creating a new label with field type CHECKSUM the start value of the first range will be intially set to:
1. End of synchronization label (if any) + 1
2. End of preamble label (if no synchroniation label present) + 1
3. 0 (otherwise)

The end of the data range will be intially set to the start of the checksum label increased by one.

In this case, the range 17-24 is correct, as it starts behind the synchronization and stops before the checksum label.

Let's close the dialog and see what we get:

![Checksum match](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_match.png)

The checksum for the first message matches! This is indicated by a green background in the label table at the bottom. If we select a message with a wrong checksum, this is indicated as well:

![Checksum mismatch](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_not_match.png)

Note the red background and the calculated "should be 73c6" value.

## Working with Checksums in Generator
If you configured CHECKSUM labels in Analysis and drop the according protocol to Generator, it will look like this:

![Checksum generator](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_generator.png)

The data inside the checksum is drawn italic. This indicates, that the checksum gets __recalculated__ if you __edit data__ from inside the data range of the checksum label. If we edit nibble 22 of message 4, the checksum gets updated:

![Checksum generator](https://github.com/jopohl/urh/blob/master/data/screenshots/checksum_generator_edited.png)