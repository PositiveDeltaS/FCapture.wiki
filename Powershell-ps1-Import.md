To import a function into Example.ps1, with the directory layout:
Current Dir:
    c:\Example.ps1
    c:\functionFile.ps1

Add to Example.ps1:
    # This is the import
    . .\functionFile.ps1  
    # and run the function with
    exFunc

Where functionFile.ps1 is:
    function exFunc
    {
        ... Function Body ...
    }



