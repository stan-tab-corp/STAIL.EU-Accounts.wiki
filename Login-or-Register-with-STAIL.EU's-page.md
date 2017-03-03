> Added in 2.0.2

To use the STAIL.EU Accounts' page you have to call two functions.

## Getting the login page URL

In order to get the URL call the function called `loginForm()` is which you have to specify the URL you want the user to be redirected after he logged in.
The url is **https://accounts.stail.eu/login?key=_YOUR PUBLIC APP KEY_&redir=_YOUR URL ENCODED_**.

## Verify the login

After the user logged in you will get a code in a get method named **c-sa**.
You will need to call the function `checkLogin()` and give the code.
This function will return you `true` or `false`

## Example

```
<?php

	session_start();
	require 'vendor/autoload.php';
	$stail = new STAILEUAccounts("YOUR APP PRIVATE KEY", "YOUR APP PUBLIC KEY");

	if(isset($_GET['c-sa'])){
		$uuid = $stail->checkLogin($_GET['c-sa']);
		if($uuid == false){
			$_SESSION['uuid'] = $uuid;
		}
	}

	if(!isset($_SESSION['uuid'])){
		header("Location: ".$stail->loginForm("YOUR URL"));
	}

```

### Notes

The codes are available only 60 seconds after that delay the code will be unusable!
The code can only be used one time.