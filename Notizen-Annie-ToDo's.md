should we ask the user to accept cookies and else what should we do

logout/delete/change password: check wie wir am besten tun
- blacklist actuelle token + delete cookies in der response
- neue token und cookies mit gültigkeit in der vergangenheit erstellen (alte JWT werden automatisch blacklistet)

django cron job um die blacklist zu bereinigen

change the path of the cookie for refresh - should be /registration/ ??