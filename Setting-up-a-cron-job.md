Type, `crontab -e`, and inside the editor, type

`*/5 * * * * curl http://localhost:8080/wildbook/tweetFind.jsp >> log.txt 2>> error_log.txt`

where `localhost:8080` is of course going to reflect your URL.