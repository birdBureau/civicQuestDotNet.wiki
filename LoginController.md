# LoginController
Extends [ControllerBase](), depends on [AuthenticationService]()

## ToLogin()
HTTP Method:
```
GET api/login
```
No Authentication required, returns OK (200) response.

## CreateToken([FromBody]User attempt)
HTTP Method:
```
POST api/login
body: { userName, password }
```
No Authentication required, calls [AuthenticationService]() to validate the user that is found in the body. Returns OK (200) response with session token, or Validation Problem (400) response.