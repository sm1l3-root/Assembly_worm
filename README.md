this is a little side project of mine for studying the final exam of assembly lecture on my university, this software is an example worm POC written in assembly that affect windows systems by installing and starting ssh service and after program creates a backdoor user for in the future you can able to connect to the "victim" computer
and after if program detects a removable drive that plugged in to the computer then it copies itself on to this removeable drive and try to worm out itself :)

compiling command

  if ml64 is installed in your system then :

 ```ml64 /c worm.asm && cl worm.cpp worm.obj kernel32.lib && worm.exe ```

for future development features:
    file mitigation
    process injection
    network discovery
    smb password spray for jumping through network
    stegonographyc cloneing 
    
