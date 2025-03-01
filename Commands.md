Poweshell Commands:

### Deployment Image Servicing and Management tool 

🔹 Check System Health: `dism.exe /online /cleanup-image /scanhealth` #Scans your system for corruption but doesn’t fix anything.  

🔹 Repair Corrupt System Files: `dism.exe /online /cleanup-image /restorehealth` Finds and fixes system corruption by downloading missing/corrupt files from Windows Update.  

🔹 Clean Up System Files: `dism.exe /online /cleanup-image /startcomponentcleanup` Removes old Windows update files and reduces disk usage.  

