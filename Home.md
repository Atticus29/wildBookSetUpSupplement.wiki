# Welcome to the wildBookSetUp wiki!

1. Follow the [manual](http://www.wildbook.org/doku.php?id=documentation) to install Java SE 7/8, Tomcat 7, ImageMajick [from source if linux](https://www.imagemagick.org/script/install-source.php), and Postgres.

1. Clone the wildbook repo `git clone https://github.com/WildbookOrg/Wildbook`.

2. For the twitter project, generate a twitter.properties file in the repo's main directory. Fill it with the following:

>debug = null; #Not sure what to put here

>consumerKey = [GET_YOUR_KEYS_FROM_TWITTER_DEV_APP](https://apps.twitter.com/app/new)

>consumerSecret = GET_YOUR_KEYS_FROM_TWITTER_DEV_APP

>accessToken = GET_YOUR_KEYS_FROM_TWITTER_DEV_APP

>accessTokenSecret = GET_YOUR_KEYS_FROM_TWITTER_DEV_APP

1. Once you have the repo cloned (), run mavenBuild.sh. This will generate a .war file called, "./Wildbook/target/wildbook-6.0.0-EXPERIMENTAL.war". NOTE that you may have to change permissions of the mavenBuild.sh file (`chomd 777 mavenBuild.sh`) and also have Java installed (see below) and a variable JAVA_HOME defined in the .bashrc file.

2. Copy this file over to the tomcat directory's webapps subdirectory (e.g., /opt/tomcat/webapps) RENAMED as wildbook.war

1. Create a WildbookScheduleQueue directory: `sudo mkdir /var/spool/WildbookScheduledQueue` OR, depending on which branch of the repo you're setting up, you may need to create /tmp/ScheduledQueue instead (`sudo mkdir /tmp/ScheduledQueue`).

2. In one session, exectute postgres: `sudo -u postgres psql` (`-h localhost`?)

3. Then, set up a wildbook database as follows:

```
SELECT pg_terminate_backend(pg_stat_activity.pid) FROM pg_stat_activity WHERE pg_stat_activity.datname = 'wildbook'  AND pid <> pg_backend_pid();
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

If you want to remove all of them at once, type `SELECT pg_terminate_backend(pg_stat_activity.pid) FROM pg_stat_activity WHERE pg_stat_activity.datname = 'wildbook'  AND pid <> pg_backend_pid();`

4. In another terminal session (without closing the first), execute tomcat.
If tomcat7 is installed in, say, "/opt/tomcat/bin", navigate there and execute `.startup.sh`.

5. It might be helpful to monitor the Catalina.out file to look for errors. You can find this in: /opt/tomcat/logs/catalina.out. 

Try: 
`tail -f /opt/tomcat/logs/catalina.out`

6. Visit the url (e.g. http://localhost:8080 locally).
Note: you may need to hit the reload button for all of the content to appear (it's not clear to us why)

# Setting up wildbook in an EC2 instance:

## General set up
1. Create the instance (I found [this video](https://www.youtube.com/watch?v=26bajyD4fLg&list=PLRqwX-V7Uu6atTSxoRiVnSuOn6JHnq2yV&index=9) helpful).
2. Start the instance.
3. On your EC2 console, navigate in the left menu to Security Groups. 
4. Click on your security group of interest (likely the one that contains the word, "wizard").
5. Click the actions button, and select "edit inbound rules".
6. Click "Add rule" and add a custom TCP rule with port range 8080. Click save.

## Install java
1. `sudo apt-get update`.
2. `sudo apt-get install default-jre`.
3. Check with `java -version`.

*Better version
1. `sudo apt-get install openjdk-8-jdk`
2. Add the line `JAVA_HOME=/usr/lib/jvm/java-8-openjdk` to your .bashrc or .bash_profile
3. Logout and ssh in again (or source the .bashrc or .bash_profile again).

## Install postgres
1. `sudo apt install postgresql`

## Install tomcat
1. You might need to download Cyberduck to transfer the tar file over to EC2. You won't have a username or password, so you'll need to use public key authentication and provide your .pem file that you get from EC2. [Tutorial here](https://www.youtube.com/watch?v=26bajyD4fLg&list=PLRqwX-V7Uu6atTSxoRiVnSuOn6JHnq2yV&index=9).
2. `tar -xvf apache-tomcat-7.0.79(OR_WHICHEVER_VERSION_YOU_HAVE).tar.gz`
2. `sudo -i`
3. `mv apache-tomcat-7.0.79 /opt/tomcat`
5. `chmod -R 777 tomcat`
5. `sudo groupadd tomcat`
5. `sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat`
5. `cd /opt/tomcat`
5. `sudo chgrp -R tomcat *`
5. `sudo chmod g+rwx *` Probably overkill
5. `sudo chown -R tomcat *`
5. Following [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-apache-tomcat-8-on-ubuntu-14-04) may be helpful as well, but be aware that it doesn't fully fix the tomcat ownership issues
6. You should be able to cd to bin/ now and execute `./startup.sh`.
Output should be:

>Using CATALINA_BASE:   /opt/tomcat
>Using CATALINA_HOME:   /opt/tomcat
>Using CATALINA_TMPDIR: /opt/tomcat/temp
>Using JRE_HOME:        /usr
>Using CLASSPATH:       /opt/tomcat/bin/bootstrap.jar:/opt/tomcat/bin/tomcat-juli.jar
>Tomcat started.

## Install ImageMagick
1. Download the unix tar from [here](https://www.imagemagick.org/script/install-source.php).
2. Transfer it to the EC2 instance (say, using Cyberduck).
3. `tar xvzf ImageMagick.tar.gz`
3. `sudo apt-get install build-essential`
3. `sudo apt-get install make`
5. `./configure`
6. `make`
7. `sudo make install`

## Install maven
1. `sudo apt-get install maven`

## Loading URL
3. SSH in to the instance from commandline (Note: you'll need the .pem file handy to do this; e.g., `ssh -i "flukebot_test.pem" ubuntu@ec2-35-166-169-17.us-west-2.compute.amazonaws.com`). From there, launch postgres and psql (`sudo -u postgres psql`), and tomcat as described above (note: you may have to ssh in with separate terminal sessions for postgres and tomcat).
5. Navigate to something like http://YOURIP:8080/wildbook in your browser, where YOURIP can be retrieved in the Instances tab of EC2, in the IPv4 column (that EC2 setup video above will help you with this as well).
6. If the page isn't loading, check that port is "80" in the Connector tag (the one with connectionTimeout) in /opt/tomcat/conf/server.xml: 
![connector xml tag](https://github.com/Atticus29/wildBookSetUpSupplement/blob/master/connector.png)
7. You may also want to change the "path" in the Context tag to "" and the docBase in the same tag to "wildbook":
![context tag xml](https://github.com/Atticus29/wildBookSetUpSupplement/blob/master/context.png)

# Other useful commands and URLs
[Take a look here](https://www.evernote.com/l/ADKuOFumwpFD1bkQwx2jl6ItQ2PBSMCiw8w) Note that these commands are specific to the ami instance hosting the twitterbot (so don't use that IP address for other things; replace with your own IP address)
