How to checkout Solution and Wiki pages as SVN:

1. Create Folder C:\Projects\x360ce
2. Create _x360ce_clone_as_SVN.bat_ file inside this folder with this content:

```batchfile
::-------------------------------------------------------------
:: Checkout project as SVN
::-------------------------------------------------------------
SET company=x360ce
SET solution=x360ce
::-------------------------------------------------------------
SET prg="%ProgramFiles%\TortoiseSVN\bin\svn.exe"
IF NOT EXIST %prg% SET prg="%ProgramFiles(x86)%\TortoiseSVN\bin\svn.exe"
IF NOT EXIST %prg% SET prg="%ProgramW6432%\TortoiseSVN\bin\svn.exe"
:: Checkout Solution.
%prg% checkout https://github.com/%company%/%solution%.git/trunk ".\%solution%"
:: Checkout WIKI pages.
%prg% checkout https://github.com/%company%/%solution%.wiki.git/trunk "%solution%.wiki"
:: Checkout Externals.
%prg% checkout https://github.com/TsudaKageyu/minhook.git/trunk "%solution%\MinHook"
PAUSE
```

3. Start _x360ce_clone_as_SVN.bat_ file.