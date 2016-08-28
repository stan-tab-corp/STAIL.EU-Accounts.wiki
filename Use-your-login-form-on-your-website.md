## Login

1. Make a form like this one : 
``` 
<form action="" method="POST">
    <input type="text" required pattern="[a-z][a-z0-9_\-]{3,24}" title="Entrer 3-25 caractères qui commence par une lettre. Vous pouvez utiliser: Lettres, Chiffres, Tirets, Tirets-Bas" name="user" />
    <input type="password" required name="pass" />
    <button>Login / Register</button>
</form>
```
2. When form submited call the php function `login($_POST['user'], $_POST['pass'])` it will return you `true` if the user can be connected and `false` if there is an error like Bad Username or password !

## Register

Do the exact same thing as Login but call the function `register()` instead `login()`

# **WARNING THE USERNAME MUST RESPECT THE PATTERN WHICH IS _"START WITH A LETTER, BETWEEN 3 AND 25 CHARACTERS WITH ONLY UNDERSCORE AND HYPHENS"_ ! IF YOU DO NOT RESPECT THE PATTERN THE ACCOUNTS WILL BE DELETED AND YOUR WEBSITE BANNED !**