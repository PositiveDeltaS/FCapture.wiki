# About Features
After executing F-Capture and clicking Accept, there is the option "Advanced" button.  This describes what each checkbox does and the functions it triggers.

Template
### <feature name >
Triggers functions >> xxxxxxxxx

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx

---
### Drive Imaging
Triggers functions >> Set-Disks-List, Disk-Image

Description:
>Uses [wbAdmin start backup](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-start-backup) to make a backup image of the drives selected in the advanced menu imaging checklist.
---
### File Associations
Triggers functions >> File-Associations

Description:
>Lists file extensions with the associated program id. Uses cmd's [assoc](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/assoc) and captures the output.
---
### Memory Imaging
Triggers functions >> PhysicalMemory-Image

Description:
>Uses [WinPmem](https://winpmem.velocidex.com/) to create a live image copy of the device's physical memory. Outputs to an AFF4 file. AFF4 is open forensic imaging format and can be opened by most zip software. See also Swap Files.
---
### Network Interfaces
Triggers functions >> Network-Interfaces

Description:
>Records the ip and properties of visible and invisible net adapters. Uses [Get-NetAdapter](https://docs.microsoft.com/en-us/powershell/module/netadapter/get-netadapter) and [ipconfig](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig).
---
### Packet Capture
Triggers functions >> Packet-Capture-Start, Packet-Capture-Stop

Description:
>Starts a Netsh Trace with the the scenarios InternetClient, InternetServer, NetConnection which captures packets to an etl file viewable in Microsoft Message Analyzer.
---
### Scan Registry
Triggers functions >> Scan-Registry

Description:
>Opens [RegScanner](https://www.nirsoft.net/utils/regscanner.html) which allows one to scan the Registry.
---
### Swap Files
Triggers functions >> Swap-Files

Description:
>Uses [WinPmem](https://winpmem.velocidex.com/) to create a live image copy of the device's physical memory and swap files. This can be enabled with or with the Memory Imaging checkbox as both memory and swap files are collected at the same time. See also Memory Imaging.
---
