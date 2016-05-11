# Video Protocol #

## Start of image ##

*At the start of each image one packet is sent containing data about the transfer*

* First byte is 0x01 representing the start of the header package.
* Second byte is 'V' representing that this is a video stream.
* Four bytes containing the image number as int32.
* One byte containing number of packets.
* Four bytes containing the number of bytes in the image as and in32.

## Each image packet ##

*At the start of each packet an header containing data about the packet*

* First byte is 0x02 representing the start of the header package.
* Four bytes containing the image number as int32.
* One byte containing which packet number this is.

*After the header the image data is contained.*

* Image data is contained in up to 8000 bytes.
