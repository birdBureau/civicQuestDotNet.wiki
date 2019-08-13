## GetTimesheets(long userId)
Return all timesheets that have the same userId as the argument provided.

## GetTimesheet(long id, long userId)
Return the timesheet with the specified id and userId.

## PostTimesheet(long userId, Timesheet sheet)
Add a new timesheet to [TimesheetsContext](/birdBureau/civicQuestDotNet/wiki/TimesheetsContext). Returns the timesheet that was submitted.

## PutTimesheet(long id, long userId, Timesheet sheet)
Replace a timesheet with a new timesheet with the specified id and userId.

## DeleteTimesheet(long id, long userId)
Remove a timesheet from [TimesheetsContext](/birdBureau/civicQuestDotNet/wiki/TimesheetsContext) using the specified id and userId.