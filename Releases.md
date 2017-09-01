# v0.1.0
 
**Fixed Bugs**
 
* Slowness when completing a task
** Thanks to Rocky, this is now significantly improved. Tasks now complete almost instantaneously.
* Expand arrow disappears when row is highlighted
** The expand arrow is now much bigger and a different color than the row highlight.
* Start Date now formatted properly.
* TalentEd now updates automatically again
** The TalentEd import will never overwrite any data, only add new records.
 
**New Features**
 
* Tasks now appear at the top of the Workflow expanded dashboard.
* E-mail notifications now include the Employee/Contractor’s name
* Workflow search/filter boxes.
** You can now search and filter workflows by any column, just like you can with the New Hires grid.
* Version numbers
** The Tandem version number now appears at the top of the app. The current version is 0.1.0
 
**Known Issues**
 
* “Trouble connecting to API” error message
** Sometimes the system will time out your login, even if you’ve been actively working in the system.
** WORKAROUND: Either close the browser and reopen or log out of Tandem and back in to resolve.
* Records won’t update if Start Date is blank
** When updating employee demographic information, Start Date is a required field and the system should warn you if it is blank. Instead, nothing happens if you try to update an employee without a start date.
** WORKAROUND: Always enter a start date if an employee doesn’t have one. This can be updated at any point in the process, so use an estimation if a firm start date hasn’t been set.