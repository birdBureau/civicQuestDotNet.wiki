Extends [ControllerBase](), depends on [AuthenticateService](/birdBureau/civicQuestDotNet/wiki/AuthenticateService)

## ToLogin()
HTTP Method:
```
GET api/login
```
No authentication required, returns OK (200) response.

## CreateToken([FromBody]User attempt)
HTTP Method:
```
POST api/login
body: { userName, password }
```
No authentication required, calls [AuthenticateService](/birdBureau/civicQuestDotNet/wiki/AuthenticateService) to validate the user that is found in the body. Returns OK (200) response with session token, or Validation Problem (400) response.