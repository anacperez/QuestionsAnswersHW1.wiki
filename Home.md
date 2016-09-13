Anas-MBP:QuestionsAnswers anaperez$ mvn -DQuestionsAnswers jetty:run
Anas-MBP:QuestionsAnswers anaperez$ curl -v -s 'http://localhost:8080/rest/randomquestion'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/randomquestion HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 01:19:47 GMT
< Content-Type: text/plain
< Content-Length: 26
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
what is my favorite hobby?




QuestionsAnswers anaperez$ curl -v -s 'http://localhost:8080/rest/testanswer?question=what%20color%20is%20the%20sky?&answer=blue'
*   Trying ::1...
* Connected to localhost (::1) port 8080 (#0)
> GET /rest/testanswer?question=what%20color%20is%20the%20sky?&answer=blue HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.43.0
> Accept: */*
> 
< HTTP/1.1 200 OK
< Date: Tue, 13 Sep 2016 01:44:23 GMT
< Content-Type: text/plain
< Content-Length: 8
< Server: Jetty(9.3.11.v20160721)
< 
* Connection #0 to host localhost left intact
Correct!