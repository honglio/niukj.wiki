### TortoiseGit icons not showing
1. Open regedit;
2. Navigate to HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Explorer\ShellIconOverlayIdentifiers;
3. Rename all entries under ShellIconOverlayIdentifiers that start with "Tortoise", so ShellIconOverlayIdentifiers start with "01_Tortoise";
4. Kill explorer.exe/tgitcache, restart explorer.

### TortoiseGit can't pull
http://blog.csdn.net/renfufei/article/details/41648061