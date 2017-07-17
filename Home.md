# Welcome to the wildBookSetUp wiki!

* Follow the [manual](http://www.wildbook.org/doku.php?id=documentation) to install Java SE 7/8, Tomcat 7, ImageMajick [from source if linux](https://www.imagemagick.org/script/install-source.php), and Postgres.

1. Once you have the repo cloned (`git clone https://github.com/WildbookOrg/Wildbook`), run mavenBuild.sh. This will generate a .war file called, "./Wildbook/target/wildbook-6.0.0-EXPERIMENTAL.war"

2. Copy this file over to the tomcat directory's webapps subdirectory (e.g., /var/lib/tomcat7/webapps) RENAMED as wildbook.war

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
1. If you receive an error saying something like, 
>ERROR:  database "wildbook" is being accessed by other users

>DETAIL:  There are 10 other sessions using the database.

, you'll have to manually remove those. This can be accomplished by typing `SELECT pid FROM pg_stat_activity where pid <> pg_backend_pid();
` and then `SELECT pg_terminate_backend($1);`, where `$1` represents each ID.

4. In another terminal session (without closing the first), execute tomcat.
If tomcat7 is installed in, say, "/var/lib/tomcat7/bin", navigate there and execute `.startup.sh`.

5. It might be helpful to monitor the Catalina.out file to look for errors. You can find this in: /var/lib/tomcat7/logs/catalina.out. 

Try: 
`tail -f /var/lib/tomcat7/logs/catalina.out`

6. Visit the url (e.g. http://localhost:8080 locally).
Note: you may need to hit the reload button for all of the content to appear (it's not clear to us why)

# Setting up wildbook in an EC2 instance:

1. Create the instance (I found [this video](https://www.youtube.com/watch?v=26bajyD4fLg&list=PLRqwX-V7Uu6atTSxoRiVnSuOn6JHnq2yV&index=9) helpful).
2. Start the instance.
3. On your EC2 console, navigate in the left menu to Security Groups. 
4. Click on your security group of interest (likely the one that contains the word, "wizard").
5. Click the actions button, and select "edit inbound rules".
6. Click "Add rule" and add a custom TCP rule with port range 8080. Click save.
3. SSH in to the instance from commandline (Note: you'll need the .pem file handy to do this; e.g., `ssh -i "flukebot_test.pem" ubuntu@ec2-35-166-169-17.us-west-2.compute.amazonaws.com`). From there, launch postgres, psql, and tomcat as described above (note: you may have to ssh in with separate terminal sessions for postgres and tomcat).
5. Navigate to something like http://YOURIP:8080/wildbook in your browser, where YOURIP can be retrieved in the Instances tab of EC2, in the IPv4 column (that EC2 setup video above will help you with this as well).