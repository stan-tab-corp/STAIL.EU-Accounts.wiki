To use STAIL.EU's login page you have two solutions:

1. First you do it without the library by redirecting your users to `https://accounts.stail.eu/` and you will need to add an parameter who is the redirection URL `?next=` with your url parsed by the php's function `urlencode()` You can add other parameters, they will be listed below.
2. You can use the library by calling the function `createUrl()` you will have to give an array as parameter. How to make this array is listed below !