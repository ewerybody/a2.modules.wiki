## Rename multiple files or folders

#### Humans
##### Author
* Wolfgang Reszel
* Florian Schenk (Sonnenweg-Software.de)
* Michael

##### Maintainer
* Dirk Schwarzmann aka RobOtter

#### Version
1.9a1

#### Copyright
2008 Heise Zeitschriften Verlag GmbH & Co. KG

### Description
FileRenamer provides multiple possibilities to rename files and folders
automated. It is called inside Explorer by the hotkey and uses the previously
selected files.

### Features 
The dialog that is displayed provides multiple options to define the renaming
scheme. The following replacement characters are available for renaming.

\f - the original file name or folder name
\x - the original extension
\n - an automatic numbering
\d - the date (configured below)
\t - the time (configured below)
\c - content of clipboard or corresponding row of clipboard

The numbering can be configured as well as the date and the time. For date and
time different sources can be chosen. A manually entered time is possible as
well as the time of the last modification, the time of creation, the EXIF date
for images or the current time.

A combination of text and replacement characters is also possible.
"testimage.gif" using "Image \n.\x"     results in "Image 001.gif"
"Document.doc"  using "\f_Original.\x"  results in "Document_Original.doc".

The default setting for numbers automatically adds leading zeros. File number
5 would be numbered 005. To adjust the number of leading zeros, the starting
value has to be adjusted (e.g. 00001).

Replace can also be used with regular expressions, when the search value
starts with "RegEx:".
Example: Replace in filename (\f)     RegEx:(\w+)     with     '$1'
Result:  Every word is surrounded by a single quote

All filenames can be copied by clicking on the list and pressing Ctrl+C. These
can be pasted into a text editor and edited. After editing, all of them can be
copied to the clipboard again and assigned to the files by putting \c for "new
filename". This causes every row of the clipboard to be assigned as filename.
FileRenamer reloads the clipboard on changing the field "new filename" or on
pressing Ctrl+V

Using Alt+up/down and Alt+Home/End or using the context menu, entries can be
sorted manually.

Date format (case sensitive):
d     Day of the month without leading zero           (1 - 31)
dd    Day of the month with leading zero              (01 – 31)
ddd   Abbreviated name for the day of the week        (e.g. Mon)
dddd  Full name for the day of the week               (e.g. Monday)
M     Month without leading zero                      (1 – 12)
MM    Month with leading zero                         (01 – 12)
MMM   Abbreviated month name                          (e.g. Jan)
MMMM  Full month name                                 (e.g. January)
y     Year without century, without leading zero      (0 – 99)
yy    Year without century, with leading zero         (00 - 99)
yyyy  Year with century.                              (e.g. 2005)
gg    Period/era string for the current user's locale (blank if none)

Time format (case sensitive):
h     Hours without leading zero; 12-hour format      (1 - 12)
hh    Hours with leading zero; 12-hour format         (01 – 12)
H     Hours without leading zero; 24-hour format      (0 - 23)
HH    Hours with leading zero; 24-hour format         (00– 23)
m     Minutes without leading zero                    (0 – 59)
mm    Minutes with leading zero                       (00 – 59)
s     Seconds without leading zero                    (0 – 59)
ss    Seconds with leading zero                       (00 – 59)
t     Single character time marker, such as A or P    (depends on locale)
tt    Multi-character time marker, such as AM or PM   (depends on locale)

### Configuration/Settings

### Examples

### Important Links
