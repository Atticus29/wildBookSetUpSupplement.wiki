# Welcome to the wildBookSetUp wiki!

* Follow the [manual](http://www.wildbook.org/doku.php?id=documentation) to install Java SE 7/8, Tomcat 7, ImageMajick, and Postgres.

1. Create a WildbookScheduleQueue directory: `sudo mkdir /var/spool/WildbookScheduledQueue`

2. In one session, exectute postgres: `sudo -u postgres psql` (`-h localhost`?)

3. Then, set up a wildbook database as follows:

```
DROP DATABASE wildbook;
DROP USER wildbook;
CREATE USER wildbook WITH PASSWORD 'wildbook';
CREATE DATABASE wildbook WITH OWNER wildbook;
GRANT ALL PRIVILEGES ON DATABASE wildbook to wildbook;
```

4. In another terminal session (without closing the first), execute tomcat.
If tomcat7 is installed in, say, "/var/lib/tomcat7/bin", navigate there and execute `.startup.sh`.

5. It might be helpful to monitor the Catalina.out file to look for errors. You can find this in: /var/lib/tomcat7/logs/catalina.out. 

Try: 
`tail -f /var/lib/tomcat7/logs/catalina.out`

6. Visit the url (e.g. http://localhost:8080 locally).
Note: you may need to hit the reload button for all of the content to appear (it's not clear to us why)

# Setting up wildbook in an EC2 instance:

1. Create the instance
2. Start the instance
3. Edit inbound rules?
4. Elastic IP?
5 Navigate to something like http://52.41.122.229/localhost:8080/wildbook (or maybe http://52.41.122.229:8080/wildbook ?) in browser.