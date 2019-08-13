Depends on [LoginContext](/birdBureau/civicQuestDotNet/wiki/LoginContext) and [UserContext](/birdBureau/civicQuestDotNet/wiki/UserContext)

## BuildToken(User user)
Builds a session token that lasts 30 minutes, using configuration settings from [appsettings.json](/birdBureau/civicQuestDotNet/blob/master/CivicQuestApi/appsettings.json), and returns the token.

## Authenticate(User attempt)
Queries the database for a User that has a matching user name and password to the attempt. Returns the user that was found, or null.