## A note about IDEs
Eclipse is a nice editor to work with the syntax in, but it's not unexpected to see errors if you try to run from eclipse.
Instead, run maven itself to get the war file and deploy that war file: `mvn clean install`.

## Copy the twitter properties file into the wildbook_data_dir directory, so that a mvn install doesn't re-write it every time. Note that in tomcat v.7, it knows to look for .properties files in this directory first. In tomcat v.8, it doesn't.
`cp /usr/local/apache-tomcat-7.0.79/webapps/wildbook/WEB-INF/classes/bundles/twitter.properties /usr/local/apache-tomcat-7.0.79/webapps/wildbook_data_dir/WEB-INF/classes/bundles/`

## Edit the jsp
src/main/webapp/tweetFind.jsp

better yet, work on the one in /usr/local/apache-tomcat-7.0.79/webapps/