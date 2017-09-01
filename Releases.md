# v0.3.0

## Release Notes

**Fixed Bugs**

* FIXED: Position Location not updating from Visions when linked to Visions Positions & Pay.
    * An employee's position location was not updating correctly after being linked to a position in Visions. This is now fixed.
* FIXED: Active Directory task completing if account existed but was inactive.
    * Tandem would allow MIS to complete the Active Directory task if an employee's AD account existed but was disabled. Now Tandem makes sure the account is active.
* FIXED: Active Directory task completing if account existed but was inactive.
    * Tandem would allow MIS to complete the Synergy task if an employee's Synergy account existed but was disabled. Now Tandem makes sure the account is active.

**New Features**

**Known Issues**

***

# v0.2.0

## Release Notes

**Fixed Bugs**
 
* FIXED: TCP ID check failing on certain employees with multiple positions or stipends
    * The TCP ID task wouldn’t complete for some employees with multiple records in Positions & Pay. This is now fixed.
* FIXED: Records won’t update if Start Date is blank
    * Start date is now properly marked as mandatory and the system won’t allow you to even attempt to save the record if it is blank.
 
**New Features**
 
* Change Logs!
    * There is now a change log per employee that will show a record any time any field is updated, with the old value, new value, date and who changed it (This works similarly to Vision’s change log).
    * NOTE: This is only going to record changed from today, forward.
    * To find this, you’ll see a Changelog panel on an Employee’s detail screen at the bottom. Click the arrow on the right to expand the changelog.
    * A workflow audit log is coming soon to track more information like when a task got completed and by whom.
* Employee Grid
    * There’s a new “Employee” menu option. This will show you information on every employee in Tandem, no matter if they have a workflow or not.
    * In the future, this will be the screen where you will be able to start Transfer and Terminate workflows.
The next update will include a one-time import from Visions into Tandem to get every employee into the system.
* Completed Workflows option
    * The Workflows screen now includes an option to see just completed Workflows
* Task Instructions
    * Instructions have been added to each task, giving more information about how to complete a task or find the information the task needs to complete.
* Mandatory fields
    * Mandatory fields are now marked with an asterisk(*).
* Badge Printed task removed
    * The “Badge Printed” task has been removed from the workflow as it was redundant with the “Employee Onboarded” task.
* New Synergy task option: Synergy Account Not Needed
    * MIS can now complete the Synergy task with a new option: Synergy Account Not Needed.
* Start Date added to Workflow grid
    * Start Date has been added to the main Workflow grid and the entire grid can be sorted or filtered by date.
Visions Employee Maintenance task now updates more fields
    * When an employee’s Visions Employee Maintenance task is completed, more information is now pulled in from Visions and into Tandem. It also will update the change log.
 
**Known Issues**
 
* “Trouble connecting to API” error message
    * Sometimes the system will time out your login, even if you’ve been actively working in the system.
    * WORKAROUND: Either close the browser and reopen or log out of Tandem and back in to resolve.
* Changing the main Workflow filters (My, Active, All, Complete) will sometimes display the wrong option
    * Sometimes if you click between Workflow options too quickly, the system will display the wrong grid.
    * WORKAROUND: Please be patient when changing Workflow options. The system has a lot of data it needs to pull down, so it is not instantaneous.


***


# v0.1.0

## Release Notes
 
**Fixed Bugs**
 
* Slowness when completing a task
    * Thanks to Rocky, this is now significantly improved. Tasks now complete almost instantaneously.
* Expand arrow disappears when row is highlighted
    * The expand arrow is now much bigger and a different color than the row highlight.
* Start Date now formatted properly.
* TalentEd now updates automatically again
    * The TalentEd import will never overwrite any data, only add new records.
 
**New Features**
 
* Tasks now appear at the top of the Workflow expanded dashboard.
* E-mail notifications now include the Employee/Contractor’s name
* Workflow search/filter boxes.
    * You can now search and filter workflows by any column, just like you can with the New Hires grid.
* Version numbers
    * The Tandem version number now appears at the top of the app. The current version is 0.1.0
 
**Known Issues**
 
* “Trouble connecting to API” error message
    * Sometimes the system will time out your login, even if you’ve been actively working in the system.
    * WORKAROUND: Either close the browser and reopen or log out of Tandem and back in to resolve.
* Records won’t update if Start Date is blank
    * When updating employee demographic information, Start Date is a required field and the system should warn you if it is blank. Instead, nothing happens if you try to update an employee without a start date.
    * WORKAROUND: Always enter a start date if an employee doesn’t have one. This can be updated at any point in the process, so use an estimation if a firm start date hasn’t been set.