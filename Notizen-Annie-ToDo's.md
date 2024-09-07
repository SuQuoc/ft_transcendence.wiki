should we ask the user to accept cookies and else what should we do

logout/delete/change password: check wie wir am besten tun
- blacklist actuelle token + delete cookies in der response
- neue token und cookies mit gültigkeit in der vergangenheit erstellen (alte JWT werden automatisch blacklistet)

django cron job um die blacklist zu bereinigen

change the path of the cookie for refresh - should be /registration/ ??

Is our algorithm for JWT the best choice - see JWS [here](https://codecurated.com/blog/introduction-to-jwt-jws-jwe-jwa-jwk/)
Are we allowed to use simple JWT????

verify email by signup / change email adress

password verification rules
bei username gross und klein erlauben

nginx error pages show "nginx" which we should avoid because it gives info the the attackers

signup with the same user when not restarting the server does not work correctly

cookies: should i sign the cookies on top of the signed JWT, to make sure that the other attributes are not changed?

do we need to use 2fa for change_password if enabled?

endpoint for Fiona that gives back all users details

https://docs.djangoproject.com/en/5.1/howto/deployment/checklist/