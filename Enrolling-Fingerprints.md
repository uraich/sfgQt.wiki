## Enrolling finger prints
When enrolling finger prints the following sequence of actions takes place
* A first finger print is taken
* The finger print is compressed and stored in one of the two _character file_ buffers
* A second finger print is taken
* The second fingerprint is compressed and stored in the second _character file_ buffer
* The two compressed images in the character file buffers are compared
* If the fingerprints match a _template file_ is created from the combined character files and stored in the template database.
This template file is later used to find a match of a new fingerprint taken with the fingerprints stored in the template database.
When you press the _Enroll_ button a dialog box will come up:

![Enroll Dialog Box](images/enrollDialog.png)

In the text box you enter a description of the finger print (max 32 chars) and in the number box you specify at which position in the template database the template will be stored. The dialog box will come up with the next free slot in the template database already set up in the number box.
With a successful enrolment you will see the finger print description come up in the list of templates.

The _Continuous Enrol_ button works the same way only enrolment does not stop when the finger is not seen on the reader in time but it will restart the reading procedure. Once a finger has been enrolled the enrolment dialog box will come up again for the next finger.
In case the _Preview_ checkbox is selected each fingerprint image will be downloaded and displayed.

![Fingerprint database](images/templateDB-1.png)

## Matching and searching finger prints
Next to the list of registered fingerprints you have a series of buttons used to compare new finger prints to those already known. 
To operate the _Match_ button you must first select one of the registered fingerprint by clicking on it followed by the selection of the _Match_ button itself. _sfgQt_ will then ask you to put a finger on the reader. This newly taken finger print is then compared to the stored one. If they correspond, a message _Fingerprints match" will be shown in the status messages and a score for the confidence level is displayed in the _Confidence Level_ text box.

The _Search_ and the _Quick Search_ buttons work in a similar fashion. Here the whole template database is searched for a corresponding finger print and the template position and name text are displayed if found.
While the _Quick Search_ button uses the _Search_ command built into the firmware of the ZFM-20, the _Search_ button tries to _match_ each finger print in the database one by one with the help of the ZFM-20 _match_ command.

## The Template Database buttons
The _Template Database_ box provides buttons to manage the template database. These are the actions:
* Empty: Deletes all templates in the database. This allows you to start enrolment from scratch
* Delete: Delete a single entry in the template database. A dialog box will come up in which you can select the slot number
* Upload template: Upload a template to the host computer and store it in a (ASCII) file. The following file selection dialog allows you to choose a target file:
![File selection](images/fileSelection.png)
* Download template: This will open a template file and download it the specified slot in the template database
* Upload DB: Uploads the entire template database. Of course only those slots which contain a valid template are uploaded.
* Download DB: Opens a template database file and downloads it to the fingerprint reader
* Verify Template: Verify if a slot in the database holds a valid template 

Similar to the templates any of the two character files can be up-or-downloaded. Templates and character files are stored in the templates folder, which can be modified and which is displayed in a similar fashion as the image folder. 