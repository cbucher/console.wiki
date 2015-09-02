Do not confuse forum and bug tracker. If you have questions, please use a question and answer web site, where people take time to help you, like stackoverflow or superuser.

# How to file a bug

1. Check if your **cannot** reproduce your problem **without** ConsoleZ. In this case this is not a ConsoleZ bug and so don't create an issue.
Keep in mind that:

  * ConsoleZ is not a shell. The shell is the one you configured in tabs settings.
  * ConsoleZ reads the UNICODE console buffer and draw it.
Console does not interpret, does not change, does not convert the characters.
You can show the hidden console to be sure.
![show console window](https://github.com/cbucher/console/wiki/console_window.png)


2. Go to ConsoleZ [download section](https://github.com/cbucher/console/wiki/Downloads)
3. Verify the lastest version (experimental, beta or release) doesn't fix your problem
4. Go to ConsoleZ [issue tracker on GitHub](https://github.com/cbucher/console/issues)
5. Search for existing issues using the search field at the top of the page
6. File a new issue including the info listed below

_**When filing a new bug, please include:**_

* **Descriptive title** - use keywords so others can find your bug (avoiding duplicates)
* **Steps** to trigger the problem that are specific, and repeatable
What happens when you follow the steps, and **what you expected to happen** instead.
Include the exact text of any error messages if applicable (or upload screenshots).
* **Diagnostic report** - Create a diagnostic report and post it as code (surrounded by triple backquotes)
![diagnose](https://github.com/cbucher/console/wiki/diagnose.png)
* Include **only one** problem per ticket
* If you report a **crash**, you must provide a **crash dump**. To generate a crash dump: create registry key `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps`. If you didn't install a post mortem debugger, you should find crash dump here: `%LOCALAPPDATA%\CrashDumps`. (If you need assistance, you can read [this documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181%28v=vs.85%29.aspx)).
**Zip it and upload it to Dropbox, Google Drive, or a similar service, then indicate the link in the issue.**