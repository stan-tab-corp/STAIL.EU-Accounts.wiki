To use STAIL.EU's login page you have two solutions:

1. First you do it without the library by redirecting your users to `https://accounts.stail.eu/` and you will need to add an parameter who is the redirection URL `?next=` with your url parsed by the php's function `urlencode()` You can add other parameters, they will be listed below.
2. You can use the library by calling the function `createUrl()` you will have to give an array as parameter. How to make this array is listed below !

### The parameters 

1. `next` which is the url to redirect the user after login or register
2. `background` which is an url to an image who it will display has background
3. `backgroundColor` which is the back color of the login form
4. `logo` which is the url to your logo in 100x100
5. `btnColor` which is the color of the login / register button
6. `borderColor` which is the color of the border of the login / register button
7. `lang` is the language in that the page will be displayed ! **AVAILABLE :** _fr_ More soon !

### How to make the array

To make the array is very simple you just have to put the parameter name has a key and the value you want has a value !

**Example :** 
```
array(
    "next" => "https://example.com/",
    "background => "https://example.com/img/background_login.png",
    "backgroundColor" => "03a9f4",
    "logo" => "https://example.com/img/logo.png",
    "btnColor" => "4caf50",
    "borderColor" => "2e7d32",
    "lang" => "fr"
);
```
This values are just for the example !

## Verifying the connected user

When the user pressed the button login he will be redirected to your website with a code inserted in your url!
In order to get the user's username you will have to call the function `verifyLogin()` with the code (`?code=0246d56df31df86df1d46fd4df46d43f16d46d`) in parameter.

This function will return you the username of the user if everything is ok, if something gone wrong this function will throw you an error.

After verified your user you will can create him a session !
 