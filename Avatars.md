## Get an user's avatar

It is very simple you just have to call the function `getAvatar("USERNAME", STAILEUAccounts::BASE64)`

## Change an user's avatar

In order to change an user's avatar you have to provide an reachable url to the user's avatar you can store it temporary
Just call the function `setAvatar("USERNANE", "URL TO AVATAR")` this function will return you `true` if the avatar has been changed or `false` if there is any error.