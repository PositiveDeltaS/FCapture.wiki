To import a function into Example.ps1, with the directory layout:


    c:\Example.ps1
    c:\functionFile.ps1

Where functionFile.ps1 is:

    function exFunc
    {
        ... Function Body ...
    }

Add to Example.ps1:

    # This is the import
    . .\functionFile.ps1  
    # and run the function with
    exFunc





