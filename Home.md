Welcome to the wildBookSetUp wiki!

Follow the [manual](http://www.wildbook.org/doku.php?id=documentation) to install Java SE 7/8, Tomcat 7, ImageMajick, and Postgres.

Create a WildbookScheduleQueue directory: `sudo mkdir /var/spool/WildbookScheduledQueue`

In one session, exectute postgres: `sudo -u postgres psql`

Then, set up a wildbook database as follows:

```
DROP DATABASE wildbook;
DROP USER wildbook;
CREATE USER wildbook WITH PASSWORD 'wildbook';
CREATE DATABASE wildbook WITH OWNER wildbook;
GRANT ALL PRIVILEGES ON DATABASE wildbook to wildbook;
```

In another terminal session (without closing the first), execute tomcat.
If tomcat7 is installed in, say, "/var/lib/tomcat7/bin", navigate there and execute `.startup.sh`.

It might be helpful to monitor the Catalina.out file to look for errors. You can find this in: /var/lib/tomcat7/logs/catalina.out. 

Try: 
`tail -f /var/lib/tomcat7/logs/catalina.out`