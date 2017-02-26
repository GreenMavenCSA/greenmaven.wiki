This is an environment setup for the landing page. Most things you'll need (e.g. Tomcat, MySQL, Apache) can be downloaded and installed via yum, npm, etc. - but for my Windows environments I tend to just download the packages and install them directly.

The following instructions assume you've cloned/forked the greenmaven repository and have installed [JDK 1.8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and [Maven](http://maven.apache.org/install.html).

Database Installation:

* Install MySQL community edition. You can do this via download or yum on Linux.
* `cd <greenmaven_root>/database`
* `mvn clean install -Preset-db`
* Note: database updates are maintained with [Flyway](https://flywaydb.org/)
* [[Making changes to the database via Flyway]]

Services Installation:

* Install [Tomcat 8](https://tomcat.apache.org/download-80.cgi) or newer
* Add the minimal [CORS filter](https://tomcat.apache.org/tomcat-7.0-doc/config/filter.html#CORS_Filter) to <tomcat_install>/conf/server.xml
* `cd <greenmaven_root>/landing-page/landing-page-service`
* `mvn clean install`
* copy <greenmaven_root>/landing-page/landing-page-service/target/landing-page.war to <tomcat_install>/webapps
* Start tomcat

Externalized Properties ([Krausening](https://bitbucket.org/askllc/krausening))

* You'll need to create properties file/folders and update your Tomcat startup script. [See this Gist](https://gist.github.com/cnative100/136d344d63c211d775b7dfbe64a0b5db). Below is the quick and dirty:
* Create folders 'base' and 'localhost' in <tomcat_install>/conf/krausening
* Add a file farmhacker.properties to each folder
* Set the contents of that file as shown in the Gist
* Add `set JAVA_OPTS=-DKRAUSENING_BASE="C:/dev/tomcat8/conf/krausening/base" -DKRAUSENING_EXTENSION="C:/dev/tomcat8/conf/krausening/localhost"` to Tomcat's startup.[bat/sh] file, 

Web/UI Installation:

* Install Apache Web Server (this is a massive PITA on Windows; you can also deploy to Tomcat)
* If Tomcat is running on a port other than 8080 (or somewhere other than localhost) you'll need to update the global JS properties at <greenmaven_root>/landing-page/landing-page-ui/src/main/webapp/landing-page/properties_base/farmhacker-properties.js
* Copy everything in <greenmaven_root>/landing-page/landing-page-ui/src/main/webapp/landing-page to /var/www/html/ (for Apache WS) or <tomcat_install>/webapps/greenmaven/
* Note: since the release of the latest polymer-cli on or around 2/22/2017, our build has stopped working. There was a known [issue](https://github.com/Polymer/polymer-cli/issues/369) with building iron-ajax components that we resolved by moving to polymer-cli@next, but the latest release caused a conflict here as well.
* Even though we're not currently using the Polymer build, it might be helpful to have the cli installed. `npm install -g bower` and then `npm install -g polymer-cli`