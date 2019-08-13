Extends [ControllerBase](), depends on [TimesheetsService](/birdBureau/civicQuestDotNet/wiki/TimesheetsService)

## GetTimesheets(long userId)
HTTP Method:
```
GET api/time/{userId}
```
Authentication required, calls [TimesheetsService's GetTimesheets()](/birdBureau/civicQuestDotNet/wiki/TimesheetsService). Returns OK (200) response with an array of timesheets that have the specified userId.

## GetTimesheet(long id, long userId)
HTTP Method:
```
GET api/time/{userId}/{id}
```
Authentication required, calls [TimesheetsService's GetTimesheet()](/birdBureau/civicQuestDotNet/wiki/TimesheetsService). Returns OK (200) response with a timesheet that has the specified userId and id.

## PostTimesheet(long userId, [FromBody]Timesheet sheet)
HTTP Method:
```
POST api/time/{userId}
body: { userId, start, end, notes }
```
Authentication required, calls [TimesheetsService's PostTimesheet()](/birdBureau/civicQuestDotNet/wiki/TimesheetsService). Returns CreatedAtAction (201) response with the timesheet that was created.

## PutTimesheet(long id, long userId, [FromBody]Timesheet sheet)
HTTP Method:
```
PUT api/time/{userId}/{id}
body: { id, userId, start, end, notes }
```
Authentication required, calls [TimesheetsService's PutTimesheet()](/birdBureau/civicQuestDotNet/wiki/TimesheetsService). Returns a NoContent response.

## DeleteTimesheet(long id, long userId)
HTTP Method:
```
DELETE api/time/{userId}/{id}
```
Authentication required, calls [TimesheetsService's DeleteTimesheet()](/birdBureau/civicQuestDotNet/wiki/TimesheetsService). Returns a NoContent response, or a NotFound (404) response if a timesheet couldn't be found.