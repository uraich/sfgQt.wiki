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

In the text box you enter a description of the finger print (max 32 chars) and in the number box you specify at which position in the template database the template will be stored.
With a successful enrolment you will see the finger print description come up in the list of templates.

![Fingerprint database](images/templateDB-1.png)

## Matching and searching finger prints