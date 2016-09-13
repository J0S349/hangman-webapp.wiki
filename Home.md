Output of tests with curl -v -s when run with "mvn -Dhangman.word=cat jetty:run"

```
$ curl -v -s 'http://localhost:8080/rest/randomquestion'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/randomquestion HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Mon, 12 Sep 2016 23:27:01 GMT
< Content-Type: text/plain
< Content-Length: 36
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
What company is named after a fruit? #sample question
```

```
$ curl -v -s 'http://localhost:8080/rest/testanswer?question=What%20color%20is%20the%20sun&answer=yellow'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=What%20color%20is%20the%20sun&answer=yellow HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 00:01:59 GMT
< Content-Type: text/plain
< Content-Length: 57
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
'yellow' is the correct answer to 'What color is the sun' #sample output
```