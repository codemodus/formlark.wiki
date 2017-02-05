# Welcome to the formlark wiki!

As of 2017-02-03 @ 16:55 commit 3938d7f9f5bb09b32d7869f3b7013ca3be614af9...

## Startup

    Available flags:
        -front-fs
            run front using non-embedded assets
        -http string
            port to listen on for http requests (default ":54541")
        -prof-cpu string
            location to dump CPU profile
        -prof-mem string
            location to dump memory profile
        -stats-cyc duration
            report memory stats with cycle length

! For local front-end development run "formlark --front-fs" from the project root. This process can be left running while working. Any changes to front-end files will show up upon subsequent browser refresh calls.

## First Steps

1. Admin Authorization
 - A test auth token is printed to the console during application startup.

2. Claim a User
 - POST api.formlark.localhost/claim/user
 - Headers: typical (Content-Type, etc.)
 - Body: { "url": "https://www.formlark.localhost/try", "user": { "email": "test@test.example" } }
 - Returns: empty JSON - A temporary auth token and related email address will be printed to the console.
 - Notes: N/A

3. Confirm claimed User.
 - GET api.formlark.localhost/user?email=test@test.example
 - Headers: Temp-Authorization = {temp auth token}
 - Body: N/A
 - Returns: User
 - Notes:
   1. Zero time values show up as "0001-01-01T00:00:00Z".  There may be a resolution for this in Go 1.8 (due out any day now), but it may not come until 1.9.  For now, those values will need to be filtered out or treated as "null".
    2. Users cannot be searched without Authorization.  Claimed Users can only be searched with Temp-Authorization. Search via Authorization behavior may change in the future.

4. Send a message to a User.
 - POST api.formlark.localhost/user/{id}/message
 - Headers: typical (Content-Type, etc.)
 - Body: { "message": { "form": { "testing": "Testing this out.", "_replyto": "email@site.example" } } }
 - Returns: Message
 - Notes: 
   1. The intent is for a client to have their form POST to "www.formlark.example/send/{id}".  This must be handled server-side.  The subsequent interaction with the API will be handled server-side, then the user can be returned to the url which holds the form, or some custom location (see "B").
    2. Eventually, "_returnurl" field in the form will be used for the client-facing site to forward to.