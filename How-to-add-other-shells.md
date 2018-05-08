## Steps
1. Got to _Edit_ -> _Settings_
1. Click the _Tabs_ label in the tree on the left
1. Use the settings from below

## Cygwin
Icon: _C:\cygwin64\Cygwin.ico_\
Shell: `C:\cygwin64\bin\bash.exe --login -i -c 'cd /cygdrive/c/Users/MyUser; exec bash'`\
or\
Icon: _C:\cygwin\Cygwin.ico_\
Shell: `C:\cygwin\bin\bash.exe --login -i -c 'cd /cygdrive/c/Users/MyUser; exec bash'`

Note that the startup directory setting has no effect on this shell, you need to change the cd in the shell command.


## Docker
Icon: _C:\Program Files\Docker Toolbox\docker-quickstart-terminal.ico_\
Shell: `"C:\Program Files\Git\bin\bash.exe" --login -i -c "cd \"/c/Program Files/Docker Toolbox/\";sh ./start.sh"`

Note that the startup directory setting has no effect on this shell, you need to change the cd in the shell command.


## Git Bash
Icon: _C:\Program Files\Git\git-bash.exe_\
Shell: `%windir%\system32\cmd.exe /c ""C:\Program Files\Git\bin\sh.exe" --login -i"`


## Git CMD
Icon: _Use shell icon_\
Shell: `"C:\Program Files\Git\git-cmd.exe"`


# MSYS2 MinGW32
Icon: _C:\msys64\mingw32.exe_\
Shell: `C:\msys64\usr\bin\bash.exe --login -i -c 'MSYSTEM=MINGW32 exec bash'`


# MSYS2 MinGW64
Icon: _C:\msys64\mingw64.exe_\
Shell: `C:\msys64\usr\bin\bash.exe --login -i -c 'MSYSTEM=MINGW64 exec bash'`


# MSYS2 MSYS
Icon: _C:\msys64\msys2.exe_\
Shell: `C:\msys64\usr\bin\bash.exe --login -i -c 'MSYSTEM=MSYS exec bash'`


## PowerShell
Icon: _Use shell icon_\
Shell: `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`


## PowerShell Core
Icon: _Use shell icon_\
Shell: `C:\Program Files\PowerShell\6.0.2\pwsh.exe`