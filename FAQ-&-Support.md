## How to use this app?
Enable bound connections if available, enter Username and Password, and enjoy. :-D

## I need to enter my Username and Password? Is that secure?
Your user information will NEVER be shared with anyone by this app or uploaded to anywhere except the portal servers to log in.

However that doesn't mean your user information is secure. The current portal server uses HTTP connection to handle incoming login requests. So it's totally possible that this app will leak your username and password automatically if someone MITM attacks. However we believe that doesn't occur often. So to minimize its damage...

>**ALWAYS USE A UNIQUE PASSWORD FOR LOGGING IN.**

And when someone has stolen your account, just go to [Network Information Center](tel:02589683791) to reset your
password. :wink:

## What's relogin delay?
See [this article](Relogin-delay-(experimental)).

## After enabling bound connections, the app tries to login even when there is Internet connection.
If bound connections are enabled, the app will use system's connection availability test. It won't work if the `captive_portal_server` isn't available (in which case an exclamation mark is always displayed next to the Wi-Fi icon) or system's connection availability test is disabled (in which case you will never see an exclamation mark). To make the app work properly, you need to enable the connection availability test and set a valid `captive_portal_server` like `mygod.tk`. [Read more](https://www.painso.com/android-l-exclamation-mark.html)

## When I click on *Balance*, it says *Coming soon...* How soon exactly?
[Submit a pull request now!](https://github.com/Mygod/nju-portal-login-android/pulls)

## But...
[Submit an issue now!](https://github.com/Mygod/nju-portal-login-android/issues)