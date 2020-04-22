# Miscellaneous functions
The ZFM-20 firmware provides a few miscellaneous functions like a random number generator creating a 32 bit random number:

![Random number generator](images/random.png)

or a _notepad_ in where you can save information in flash. The notepad memory provides 16 pages a 32 characters.
The 
* Read Notepad
* Write Notepad
* and Clear Notepad
buttons give you access to this notepad memory. Here is the dialog box that comes up if you read the notepad:

![Read Notepad](images/readNotepad.png)

and here the dialog box that allows you to write text to the notepad (32 characters max per line)

![Write Notepad](images/writeNotepad.png)

## Saving Image Files
The fingerprint is converted into 8 bit pixel values. The image is 256 pixels wide and 288 pixels high. When uploading the image via the serial port then 2 pixels are compressed into a single byte which results in a loss of resolution in the grey levels. With 4 bits per pixel only 16 grey levels can be encoded. 

For saving image files we have 3 options:
* Source: This writes the image data as the are uploaded onto a file in ASCII format. You can therefore look at the data e.g. with an editor
* Bin Image: Write the uploaded image as binary to a file
*Thin image: When converting the uploaded data to a format usable as a bitmap file we first must uncompress the pixel values. The high nibble represents pixel n and the low nibble pixel n+1. The pixel values are the copied into 3 successive bytes representing a 24 bit color coded pixel. The size of the file will therefore be 2*3=6 times bigger than the originally uploaded data. These "thin data" are save on a file. The following screen dumps show the first few lines of each of these files:

Source image file:

![Image Source](images/)imageSrc.png

Binary Image file as seen with_ ghex_:

![Image Binary](images/)imageBin.png

Thin image file:

![Thin Image](images/)imageThin.png
