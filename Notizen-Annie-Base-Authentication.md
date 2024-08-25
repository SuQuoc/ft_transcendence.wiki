

# 1. API Requests

[RFC 2616 - Hypertext Transfer Protocol -- HTTP/1.1](https://datatracker.ietf.org/doc/html/rfc2616)

# 2. Cookies

[RFC 6265 - HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/rfc6265)

[RFC 6265 - Draft includuing the SameSite attribute](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/)

**When the user is successfully signing or logging in, the registration API is sending back a Set-Cookie in the header of the response with two cookies seperated by a comma:**
- access
- refresh
Set-Cookie Headers can be ignored by the browser only if the response of the API is informational / 100 level .


**The access/refresh cookie contains the following information:**

one set-cookie-header: "Set-Cookie:"

one set-cookie-string that contains at least a name-value-pair value but can also contain other attributes value:pair , in our case:

* cookie-pair: "access=[JWT]" or "refresh=[JWT]"
> see next chapter
* domain-av: "Domain=[domain]"
> to which host it will be sent. Browser should reject cookies that do not have the same domain name.
* expires-av: "Expires=[sane cookie date]
> some browser do not support Max-Age, in this case the expires-av counts. It is the date when the cookie expires.
* httponly-av: "HttpOnly"
>
* max-age-av: "Max-Age=[non zero digit]
> number of seconds until the cookie expires
* path-av: "Path=/"
> browser will incluse the cookie in request only if the path of the uri-request matches or is a subdirectory
* SameSite=Strict
>
* Secure
>


The front end sends then in every other request to all APIs (registration, user_management, game) the access cookie.


# 3. JSON Web Tokens (JWT)
