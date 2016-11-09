a2.modules **HotStrings** is a user interface for managing typing activated string replacements or more:

from [the original Autohotkey Hotstrings documentation](https://autohotkey.com/docs/Hotstrings.htm): 
> Although hotstrings are mainly used to expand abbreviations as you type them (auto-replace), they can also be used to launch any scripted action. In this respect, they are similar to hotkeys except that they are typically composed of more than one character (that is, a string).

This module is currently in development!

### unicode
http://unicode-table.com/en



#### Humans
##### Author
* Wolfgang Reszel

#### Version
1.41

#### Copyright
2008 Heise Zeitschriften Verlag GmbH & Co. KG

### Description
Automate the replacement of predefined strings.

Module to allow the user to define strings (such as `btw`) which will be replaced with other (such as `by the way`).

### Features 
It's best to explain the options on the basis of an example.
The abbreviation "Sy" is set to "Sincerely yours". The options have the
following results:

• default (no options)
  Sy is replaced after a space or a punctuation mark is typed before and after
  the abbreviation Sy.
  blah Sy blah = blah Sincerely yours blah
  blah sy blah = blah Sincerely yours blah
  blahsy blah  = blahsy blah
  blah syblah  = blah syblah
  "Sy"       = "Sincerely yours"
  sy,        = Sincerely yours,

• replace immediately (otherwise after Space, Enter ...)
  Sy is replaced directly after typing the letter y by the text module so it's
  not waited for space or punctuation mark. This option is useful to specify a
  chosen character for replacement. If all abbreviations and with < it is more
  unlikely to replace text unwillingly (for example "Sy<", "DSoM<", ...)

• ignore the character which causes the replacement
  This option causes the character that induces the replacement not to be
  typed. If you type a space after Sy it is not typed after "Sincerely yours".
  blah Sy blah = blah Sincerely yoursblah
  "Sy"         = "Sincerely yours
  Sy,          = Sincerely yours

• replace inside words
  The abbreviation is also replaced when typed inside a word.
  blasybla = blaSincerely yoursbla

• don't replace abbreviation but append the text
  sy = sySincerely yours

• case sensitivity
  • yes
    Sy = Sincerely yours
    sy = sy
    SY = SY

  • ignore case
    Sy = Sincerely yours
    sy = Sincerely yours
    SY = SINCERELY YOURS

  • ignore case and don't transpose case
    Sy = Sincerely yours
    sy = Sincerely yours
    SY = Sincerely yours

• output control-commands like {Enter}{Left} as plain text
  Normally control-commands like {Enter} are executed during replacement so
  {Enter} produces a new line. With this option active the text is typed as it
  is written.

• substitute !, +, ^, and # with Alt, Ctrl, Strg or Windows
  If checked, special single-character control-commands in the text are
  transformed to keyboard input that means ^a results in Ctrl+A, what results
  in the whole text marked in most applications.

Here you get a small overview of the available control-commands. A complete
list can be found in the documentation at:
http://www.autohotkey.com/docs/commands/Send.htm
Remark: ac'tivAid does not re-recognize controls it sends on its own!

{F1} - {F24}                function key
{!}                         !
{#}                         #
{+}                         +
{^}                         ^
{{}                         {
{}}                         }
{ENTER}                     Enter/Return
{ESCAPE}/{ESC}              Escape key
{SPACE}                     Space key
{TAB}                       Tabulator

{BACKSPACE}/{BS}            Backspace
{DELETE}/{DEL}              Delete
{INSERT}/{INS}              Insert
{UP}                        Cursor up
{DOWN}                      Cursor down
{LEFT}                      Cursor left
{RIGHT}                     Cursor right
{HOME}                      Home
{END}                       End
{PGUP}                      Page up
{PGDN}                      Page down

{CapsLock}                  Caps lock
{ScrollLock}                Scroll lock
{NumLock}                   Num

{CONTROL}/{CTRL}            Ctrl
{LCONTROL}/{LCTRL}          left Ctrl
{RCONTROL}/{RCTRL}          right Ctrl
{CONTROLDOWN}/{CtrlDown}    Presses Ctrl key, until released with {CtrlUp}

{ALT}                       Alt
{LALT}                      left Alt
{RALT}                      right Alt
{AltDown}                   Presses Alt key, until released with {AltUp}

{SHIFT}                     Shift
{LSHIFT}                    left Shift
{RSHIFT}                    right Shift
{ShiftDown}                 Presses Shift key, until released with {ShiftUp}

{LWIN}                      left Windows
{RWIN}                      right Windows
{LWinDown}                  Presses left  Win key,until released with {LWinUp}
{RWinDown}                  Presses right Win key,until released with {RWinUp}

{AppsKey}                   context menu
{SLEEP}                     Standby
{ASC nnnn}                  send ASCII code - Example: {ALT 0149} results in •

{PRINTSCREEN}               Print
{CTRLBREAK}                 Ctrl+Pause
{PAUSE}                     Pause

### Configuration/Settings


### Examples
replace **greeting** with `Dear Sir or Madam{Left 13}+{Right 13}`
replace **address** with `first name{Tab}last name{Tab}street{Tab}location`
replace **btw** with `By the way`

### Important Links
* http://www.autohotkey.com/docs/commands/Send.htm
* http://www.autohotkey.com/docs/commands/SendMode.htm
* http://tinyurl.com/43vbda (German)
* http://www.heise.de/software/download/special/activaid_forte/10_11 (German)