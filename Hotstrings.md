<kbd>WIP!</kbd> a2.modules **HotStrings** is a user interface for managing typing activated string replacements or command triggering:

from [the original Autohotkey Hotstrings documentation](https://autohotkey.com/docs/Hotstrings.htm): 
> Although hotstrings are mainly used to expand abbreviations as you type them (auto-replace), they can also be used to launch any scripted action. In this respect, they are similar to hotkeys except that they are typically composed of more than one character (that is, a string).

In the **simplest form** a replacement is triggered by typing a new abbreviation word and "ending" it.<br>
That's usually a press of <kbd>Space</kbd> or <kbd>Enter</kbd> but also by any punctuation.

### Options:

Pretty much whats [documented for the original functionality](https://autohotkey.com/docs/Hotstrings.htm#Options):

* The **Triggered Immediately** option will make the replacement appear as soon as the last letter of the abbreviation was typed. `*`

* **Ignore Characters Causing Replacement** will make the triggering keys like the bespoke "press of <kbd>Space</kbd> or <kbd>Enter</kbd> but also any puntuation" to not be actually written. They will cause the activation but they will not be visible. `O`

* **Replace Inside Words** will make the replacement appear although you did not type a new word. Usually when you're typing along it will make Hotstrings stop looking for matches and kick back in as soon as you start a new word. `?`

* **Don't Replace Abbreviation, Just append** turns off "automatic backspacing". The abbreviation is usually erased and replaced with the replacement text. With this the replacement will be just typed right after the abbreviation. `B0`

* **Mode**
  * **a2 default** escape "!+^#"' - To type more easily in the Hotstrings user interface [these modifier symbols](https://autohotkey.com/docs/commands/Send.htm#specialchars) are escaped for you in the background but commands like `{Enter}` will still work.
  * **Execute as Autohotkey code** - Will run the replacement string as Autohotkey script. Can also be multiple lines.<br>
    **Be careful!** Invalid code will prevent the reloading of the a2 runtime!<br>
    But you'll be back online as soon as your code is fixed!
  * **Let !+^# press Alt, Shift, Ctrl, Win** - The actual original mode of Hotstrings.
  * **Raw - Control-Characters as Plain Text** - Will cause nothing than writing the raw replacement.
  * **Text - new. Similar to raw mode** - See the [send documentation](https://autohotkey.com/docs/commands/Send.htm#SendText) for more.

* **Case**
  * **Forward to text** - A kind of smart case handling. Will keep the replacement written lower case if abbreviation is lower case/Capitalize the first letter of the replacement if abbreviation is typed with first letters upper case/Makes the replacement ALL CAPS if abbreviation is typed all upper case.
  * **Sensitive** makes the Hotstring ONLY work if the exact cased abbreviation is typed.
  * **Keep Original** is triggered by any casing of the abbreviation but always writes the replacement as is.

* **Send Method**
  * **Default** does not specify the send method for the Hotstring
  * **SendInput**, **SendPlay**, **SendEvent** will make the Hotstring use the specified Send method.<br>
Please see [the documentation](https://autohotkey.com/docs/Hotstrings.htm#SendMode) about these.

* **Scope** <kbd>WIP!</kbd> will be done with the new Scope widget.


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

### More Links
* http://www.autohotkey.com/docs/commands/Send.htm
* http://www.autohotkey.com/docs/commands/SendMode.htm