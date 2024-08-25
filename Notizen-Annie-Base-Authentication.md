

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
> domain of the host the cookies will be sent to
* expires-av: "Expires=[sane cookie date]
> some browser do not support Max-Age, in this case the expires-av counts. It is the date when the cookie expires.
* httponly-av: "HttpOnly"
> will be sent over http or https
* max-age-av: "Max-Age=[non zero digit]
> number of seconds until the cookie expires
* path-av: "Path=/"
> cookie will only be sent if the path of the uri-request matches or is a subdirectory
* SameSite=Strict
> cookie will only be sent when requests come from the same domain.
> this is not supported by all browser - so CSRF builtin protection from Django is still needed.
* Secure
> will only be sent over secured connection (in our cases https and not http)


The front end sends then in every other request to all APIs (registration, user_management, game) the access cookie.
When the access cookie is expired, a request with refresh cookie is sent to the registration API and the response is a new access token as well as a new refresh token 

# 3. JSON Web Tokens (JWT)

[RFC 7519 - JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
