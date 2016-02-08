If you want to contribute, clone this repository and do a pull request.

Localize ConsoleZ can be done in few steps:

1. Create the language folder:
    + create a directory, named with the three-letter code (ISO 639-2/B) of the language, in `/l10n/` folder

      ![create AAA folder](localize001.png)

    + copy the file **console.lws** from any other language

      ![copy console.lws](localize002.png)

2. Use the program [LocalizeRC](https://github.com/cbucher/LocalizeRC/releases) to generate ini file. This file contains all string resources to translate.
    + launch [LocalizeRC](https://github.com/cbucher/LocalizeRC/releases) and open the file **console.lws** in your language folder

      ![create AAA folder](localize003.png)

    + create the ini file

      ![create AAA folder](localize004.png)

3. Translate the string resources in ini file. For this, you only need a text editor (like notepad.exe).
    + edit the ini file (you can press the `Open INI file for Edit` button); you must replace the text at the right

      ![create AAA folder](localize005.png)

4. Create the localized RC file.
    + press the `Create Output RC with INI`button
    + if RC file is new, you will have the following message; otherwise [LocalizeRC](https://github.com/cbucher/LocalizeRC/releases) keeps previous positions and sizes modifications. Never modify a string in the RC files, it will be replaced by the string from ini file!

      ![create AAA folder](localize006.png)

    + Most controls are large sized and can go to the line. Labels cannot be configured to be vertically centered. So if you want to go to line, you must re-size them. To help, [LocalizeRC](https://github.com/cbucher/LocalizeRC/releases) warns for labels that could be truncated and provides a recommended rectangle.

      ![create AAA folder](localize007.png)

5. Build and verify that each message is not truncated.

6. Commit the new files (only **console.lws**, **console.ini** and **console.rc**).

7. Do a pull request.
