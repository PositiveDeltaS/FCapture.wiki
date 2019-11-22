# F-Capture Features
After executing F-Capture and clicking "Accept", you may perform many different actions. By default, the scan button has all features enabled. There is also an "Advanced" option button that allows users to customize their scan. This button describes what each checkbox does and the functions it triggers.

<img src="https://user-images.githubusercontent.com/32377243/69399902-b7709500-0ca4-11ea-870c-d7e286305c39.png"/>

# List of features
* [Active Processes](#Active-Processes)
* [AmCache](#Amcache)*
* [Autorun Items](#Autorun-items)
* [Browser Data](#Browser-Data)
* [DLLs](#DLLs)*
* [Drive Imaging](#Drive-Imaging)  
* [Event Logs](#Event-Logs)*
* [File Associations](#File-Associations)  
* [File System Info](#File-System-Info)
* [Image Scan](#Image-Scan)*
* [Installed Programs](#Installed-Programs)*
* [Jump Lists](#Jump-Lists)
* [Keyword Searches](#Keyword-Searches)
* [LNK Files](#LNK-Files)*
* [Memory Imaging](#Memory-Imaging)
* [MRU Lists](#MRU-Lists)
* [Network Interfaces](#Network-Interfaces)
* [Network Profiles](#Network-Profiles)*
* [Network Share Info](#Prefetch-File)
* [Packet Capture](#Packet-Capture)
* [Peripheral Devices](#Peripheral-Devices)
* [Prefetch Files](#Prefetch-Files)
* [RDP Cache](#RDP-Cache)
* [Recycle Bin](#Recycle-Bin)*
* [Registry](#Scan-Registry)
* [Scheduled Tasks](#Scheduled-Tasks)
* [Screenshot Windows](#Screenshot-Windows)
* [Shellbags](#Shellbags)
* [ShimCache](#ShimCache)*
* [SRUM Info](#SRUM-Info)
* [Startup Programs](#Startup-Programs)*
* [System Info](#System-Info)*
* [Swap Files](#Swap-Files)
* [Timezone Info](#Timezone-Info)*
* [UserAssist Info](#UserAssist-Info)
* [Windows Services](#Windows-Services)

-Note: Features with an asterisk next to them have not been fully documented yet-

Template
### <feature name >
Triggers functions >> xxxxxxxxx

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Active Processes
Triggers functions >> Active-Processes

Description:
>Gets the list of all active processes on the machine, along with a small amount of detail on each one, and then writes this list to a text file called ActiveProcesses.txt
---
### AmCache
Triggers functions >> AmCache

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Autorun Items
Triggers functions >> Autorun-Items

Description:
>Records registry keys associated with autorun items, or registry keys that launch programs or applications during the boot process. Some common autorun locations include: 
HKLM\Software\Microsoft\Windows\CurrentVersion\Runonce
HKLM\Software\Microsoft\Windows\CurrentVersion\policies\Explorer\Run
HKLM\Software\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows NT\CurrentVersion\Windows\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
(ProfilePath)\Start Menu\Programs\Startup
---
### Browser Data
Triggers functions >> Browser-Data-Retrieval

Description: 
>For each user that has the associated browser paths, copy all contents from the folders: 
*:\Users\*\AppData\Local\Packages\Microsoft.MicrosoftEdge_8wekyb3d8bbwe\AC\MicrosoftEdge\User\Default
*:\Users\*\AppData\Local\Google\Chrome\User Data\Default
*:\Users\*\AppData\Roaming\Mozilla\Firefox\Profiles
*:\Users\*\AppData\Roaming\Opera Software\Opera Stable
---
### DLLs
Triggers functions >> DLLs

Description:
> xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Drive Imaging
Triggers functions >> Set-Disks-List, Disk-Image

Description:
>Uses [wbAdmin start backup](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/wbadmin-start-backup) to make a backup image of the drives selected in the advanced menu imaging checklist.
---
### Event Logs
Triggers functions >> Event-Logs

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### File Associations
Triggers functions >> File-Associations

Description:
>Lists file extensions with the associated program id. Uses cmd's [assoc](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/assoc) and captures the output.
---
### File System Info
Triggers functions >> Filesystem-info

Description:
>Exports file system information to Filesystem-Info.csv
---
### Image Scan
Triggers functions >> Image-Scan

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Installed Programs
Triggers functions >> Installed-Programs

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Jump Lists
Triggers functions >> Jump-List

Description:
>For each user, locates and copies the jump list directory located at:  
%AppData%\Microsoft\Windows\Recent
---
### Keyword Searches
Triggers functions >> KeyWord-Search

Description:
>Locates and exports the WordWheelQuery registry key at:  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\WordWheelQuery
---
### LNK Files
Triggers functions >> LNK-Files

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Memory Imaging
Triggers functions >> PhysicalMemory-Image

Description:
>Uses [WinPmem](https://winpmem.velocidex.com/) to create a live image copy of the device's physical memory. Outputs to an AFF4 file. AFF4 is open forensic imaging format and can be opened by most zip software. See also Swap Files.
---
### MRU Lists
Triggers functions >> MRU

Description:
>Exports the following registry keys, for each user, (if they exist):  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\ComDlg32\OpenSavePidlMRU  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\ComDlg32\LastVisitedPidlMRU  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RecentDocs  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU  
HKCU\Software\Microsoft\Internet Explorer\TypedURLs  
---
### Network Interfaces
Triggers functions >> Network-Interfaces

Description:
>Records the ip and properties of visible and invisible net adapters. Uses [Get-NetAdapter](https://docs.microsoft.com/en-us/powershell/module/netadapter/get-netadapter) and [ipconfig](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig).
---
### Network Profiles
Triggers functions >> Network-Profiles

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Network Share Info
Triggers functions >> Network-Share-Info

Description:
>Exports the following registry keys, for each user, (if they exist):  
HKCU\Network  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\MountPounts2
---
### Packet Capture
Triggers functions >> Packet-Capture-Start, Packet-Capture-Stop

Description:
>Starts a Netsh Trace with the the scenarios InternetClient, InternetServer, NetConnection which captures packets to an etl file viewable in Microsoft Message Analyzer.
---
### Peripheral Devices
Triggers functions >> Peripheral-Devices

Description:
>Exports a CSV list of all peripheral devices installed to peripheral-devices.csv
---
### Prefetch Files
Triggers functions >> Prefetch

Description:
>Copies the Prefetch folder (located at *:\Windows\Prefetch) and all of its contents
---
### RDP Cache
Triggers functions >> Remote-Desktop

Description:
>For each user, locates and copies the folder (and all of its contents) located at:  
*:\Users\*\AppData\Local\Microsoft\Terminal Server Client\Cache
---
### Recycle Bin
Triggers functions >> Recycle-Bin

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Registry
Triggers functions >> Scan-Registry

Description:
>Opens [RegScanner](https://www.nirsoft.net/utils/regscanner.html) which allows one to scan the Registry.
---
### Scheduled Tasks
Triggers functions >> Scheduled-Tasks

Description:
>Extracts and copies the .xml files/directories that represent scheduled tasks from the "C:\Windows\System32\Tasks" folder.
---
### Screenshot Windows
Triggers functions >> Screenshot

Description:
>Calls a macro function to take screenshots of every current open windows/desktop and cycle through each of them, saving each screenshot as a jpg.  
---
### Shellbags
Triggers functions >> Shellbags

Description:
>Exports the following registry keys, for each user, (if they exist):  
HKCU\Software\Microsoft\Windows\Shell\BagMRU  
HKCU\Software\Microsoft\Windows\Shell\Bags
---
### ShimCache
Triggers functions >> ShimCache

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### SRUM Info
Triggers functions >> SRUM

Description:
>Gathers SRUM Information, (including Application resource usage, Energy usage (long term), Network connections, Network usage, and Push notification data) by locating and copying the SRUDB.dat file from:  
*:\Windows\System32\sru\
---
### Startup Programs
Triggers functions >> Startup-Programs

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### System Info
Triggers functions >> System-Info

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### Swap Files
Triggers functions >> Swap-Files

Description:
>Uses [WinPmem](https://winpmem.velocidex.com/) to create a live image copy of the device's physical memory and swap files. This can be enabled with or with the Memory Imaging checkbox as both memory and swap files are collected at the same time. See also Memory Imaging.
---
### Timezone Info
Triggers functions >> Timezone-Info

Description:
>xxxxxxxxxx xxxxx xxxxxx xxxxxx
---
### UserAssist Info
Triggers functions >> UserAssist

Description:
>Locates and exports the UserAssist registry key at:  
HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist
---
### Windows Services
Triggers functions >> Windows-Services

Description:
>Gets the list of all running Windows services on the machine, along with a small amount of detail on each one, and then writes this list to a text file called RunningServices.txt





