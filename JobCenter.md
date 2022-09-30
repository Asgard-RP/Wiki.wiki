# esx_joblisting


Das JobCenter greift aus den Tabellen `jobs` und `jobs_grades` die Informationen der Jobs inkl. der Verfügbaren Ränge ab.

***
### Job im Jobcenter Anzeigen lassen.

Mit `jobs.jobcenter` wird angegeben ob der Job im Jobcenter angezeigt werden soll.  
| | |
|-|--------|
|0|Nich gelistet|
|1|gelistet|  

***
### Vollzeit/Teilzeit

Mit `jobs.fulltime` wird angegeben ob der Job im Jobcenter als "Vollzeit-Job" angezeigt werden soll.  
| | |
|-|--------|
|0|Teilzeit|
|1|Vollzeit|

Es werden bei jedem Job nur der Rang mit der Level 0 angezeigt.