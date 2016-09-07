Output of tests with curl -v -s when run with "mvn -Dhangman.word=cat jetty:run"

```
$ curl -v -s 'http://localhost:8080/rest/start'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/start HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Wed, 07 Sep 2016 17:00:38 GMT
< Content-Type: text/plain
< Content-Length: 3
< Server: Jetty(9.3.11.v20160721)
<
* Connection #0 to host localhost left intact
...
```

```
$ curl -v -s 'http://localhost:8080/rest/match?oldPattern=...&oldGuesses=&newGuesses=abc'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/match?oldPattern=...&oldGuesses=&newGuesses=abc HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Date: Wed, 07 Sep 2016 17:01:21 GMT
< Content-Type: text/plain
< Content-Length: 3
< Server: Jetty(9.3.11.v20160721)
<
* Connection #0 to host localhost left intact
ca.
```