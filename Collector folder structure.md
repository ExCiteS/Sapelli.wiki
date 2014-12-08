Sapelli Collector has the following folder structure:

All Sapelli project-related files are stored inside an Android application-specific folder. That folder is removed by the system when the application is uninstalled:<br/>
_i.e. /mnt/sdcard/Android/data/uk.ac.ucl.excites.sapelli.collector/files_

There we have:
* Folder for (media) attachments, files produced during data collection (e.g. photos, audio, video), grouped per project:<br/>
Attachments/<br/><br/>
* Folder in which stacktraces are placed:<br/>
Crashes/<br/><br/>
* Folder for (live, i.e. non-dumped/backed-up) databases and auxiliary files (e.g. journal file):<br/>
DB/<br/><br/>
* Folder for log files, both project-specific and general:<br/>
Logs/<br/><br/>
* Folder in which projects are installed:<br/>
Projects/<br/><br/>
* Folder for temporary files:<br/>
Temp/<br/><br/>

<br/>
Exported data and backup data, are saved into the default Android downloads folder, under a Sapelli directory:<br/>
_i.e. /mnt/sdcard/Download/Sapelli_

There we have:
* Folder for record exports:<br/>
Export/<br/><br/>
* File for backup:
<br/>Backup_timestamp.zip