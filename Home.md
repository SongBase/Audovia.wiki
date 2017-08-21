If you are using LMMS to process the MIDI output from Audovia and there is a percussion channel you should select that percussion channel in LMMS and open the Soundfont Player window.  There you can set the bank to 128 and the patch to 0.  This should result in the percussion track playing properly.

If you are using Audovia on Microsoft Windows you may get the following message: WARNING: Could not open/create prefs root node Software\JavaSoft\Prefs at root 0x80000002. Windows RegCreateKeyEx(...) returned error code 5.
If this happens, Right click on the Audovia shortcut and run as administrator. After that, you should be able to run Audovia normally without this message appearing.

Here are the connection parameters for read-only access to our PostgreSQL shared database.  You will need to substitute your own ElephantSQL user name and password.

![PostgreSQL](https://lh3.googleusercontent.com/-rcs5O5JKn7g/VLKz9jDRRsI/AAAAAAAAC4c/xwMkR-FSRXk/s530-p/Postgres%2BConnection.png)