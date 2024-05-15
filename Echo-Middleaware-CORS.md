Introduction
I use [CORS Tester](https://cors-test.codehappy.dev/) prior to the implementation and it indicated that CORS is not supported:
```
Results
| :exclamation:  This URL will not work correctly with CORS.   |
|--------------------------------------------------------------|

| :exclamation:  Remember to run `go mod tidy` after adding a new package to the project.   |
|-------------------------------------------------------------------------------------------|



What's wrong?
It does not have the access-control-allow-origin header set to *. Without this header, requests from other domains cannot be made to it via a users browser.

How to fix it?
If you have access to the server for the URL, you'll need to modify it to add the access-control-allow-origin header. If you do not have access, you'll need to upload the file somewhere else.

Headers
These are the response headers received when making the request.

cache-control: private, max-age=0, no-store, no-cache, must-revalidate, post-check=0, pre-check=0
cf-connection-close: close
cf-ray: 8846bebce21ec391-SEA
connection: keep-alive
content-length: 16
content-type: text/plain; charset=UTF-8
date: Wed, 15 May 2024 23:00:35 GMT
expires: Thu, 01 Jan 1970 00:00:01 GMT
referrer-policy: same-origin
server: cloudflare
x-frame-options: SAMEORIGIN
```