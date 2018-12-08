How to checkout Solution and Wiki pages as SVN:

1. Create Folder C:\Projects\x360ce
2. Create _x360ce_clone_as_SVN.bat_ file inside this folder with this content:

    `:: Checkout as SVN`  
    `::-------------------------------------------------------------`  
    `SET prg="%ProgramFiles%\TortoiseSVN\bin\svn.exe"`  
    `IF NOT EXIST %prg% SET prg="%ProgramFiles(x86)%\TortoiseSVN\bin\svn.exe"`  
    `IF NOT EXIST %prg% SET prg="%ProgramW6432%\TortoiseSVN\bin\svn.exe"`  
    `:: Chekout Solution.`  
    `%prg% checkout https://github.com/x360ce/x360ce.git/trunk "x360ce"`  
    `%prg% checkout https://github.com/TsudaKageyu/minhook.git/trunk "x360ce\MinHook"`  
    `:: Checkout Wiki pages.`  
    `%prg% checkout https://github.com/x360ce/x360ce.wiki.git/trunk "x360ce.wiki"`  
    `pause`  


3. Start _x360ce_clone_as_SVN.bat_ file.