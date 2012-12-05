This page has information for people who are interested in hacking on CloudCoder.

Despite the length of the instructions below, getting CloudCoder running on a development machine is pretty easy.  The only external requirements are Eclipse, the Google Eclipse plugin, and MySQL.

# Getting started

**Step 1**. Visit the [project page](https://github.com/cloudcoderdotorg/CloudCoder) and fork the repository.

**Step 2**. Clone your fork to produce a development repository on your development computer.

**Step 3**. Import your local repository and the projects it contains into Eclipse.  (File &rarr; Import &rarr; Projects from Git &rarr; Local, select the repository directory, and import all projects from it).  Note that you will need to have the [Google Plugin for Eclipse](https://developers.google.com/eclipse/) installed.  Only GWT is required (you can leave out the Android and Google App Engine components.)

**Step 4**. Your development computer should have MySQL server running.  The "root" account should have username "root".  (This matches the default development configuration settings.)  On Ubuntu, just install **mysql-server** and **mysql-client**.  On a Mac, you can use MAMP.  (We have not tried running CloudCoder on Windows.)

**Step 5**. Create an initial **cloudcoder.properties** file by running the command **./configure.pl** in the top-level directory.  Here is an example run:

```text
Welcome to the CloudCoder configuration script!
Please enter the information needed to configure CloudCoder for your system.
You can just hit enter to accept the default value (if there is one).

Where is your GWT SDK installed (the directory with webAppCreator in it)?
==> /home/dhovemey/linux/java/gwt-2.5.0

########################################################################
 >>> Database configuration properties <<<
########################################################################

What MySQL username will the webapp use to connect to the database?
==> root

What MySQL password will the webapp use to connect to the database?
==> root

What MySQL database will contain the CloudCoder tables?
[default: cloudcoderdb] ==> 

What host will CloudCoder connect to to access the MySQL database?
[default: localhost] ==> 

If MySQL is running on a non-standard port, enter :XXXX (e.g, :8889 for MAMP).
Just hit enter if MySQL is running on the standard port.
==> 

########################################################################
 >>> Login service properties <<<
########################################################################

Which login service do you want to use (imap or database)?
[default: database] ==> 

########################################################################
 >>> Builder properties <<<
########################################################################

What host will the CloudCoder webapp be running on?
(This information is needed by the Builder so it knows how to connect
to the webapp.)
[default: localhost] ==> 

How many threads should the Builder use? (suggestion: 1 per core)
[default: 2] ==> 

What port will the CloudCoder webapp use to listen for connections from
Builders?
[default: 47374] ==> 

########################################################################
 >>> TLS/SSL (secure communication between webapp and builder(s) <<<
########################################################################

Do you want to use the default keystore
(Answer 'yes' for development, 'no' for production)
[default: no] ==> yes

########################################################################
 >>> Web server properties (webapp) <<<
########################################################################

What port will the CloudCoder web server listen on?
[default: 8081] ==> 

What context path should the webapp use?
[default: /cloudcoder] ==> 

Should the CloudCoder web server accept connections only from localhost?
(Set this to 'true' if using a reverse proxy, which is recommended)
[default: true] ==> 

Write configuration file (cloudcoder.properties)?
[default: yes] ==> 
Writing properties...Done!
```

**Step 6**. Create the webapp database by running the **CreateWebappDatabase** program as a Java application from the **CloudCoderModelObjectClassesPersistence** project.  You will enter some details about your CloudCoder account.  Example run:

```text
Please enter some information needed to configure the Cloudcoder
database.  (Hit enter to accept a default value, if there is one.)
Enter a username for your CloudCoder account: 
[default: ] ==> dhovemey
Enter a password for your CloudCoder account
[default: ] ==> muffin
What is your first name?
[default: ] ==> David
What is your last name?
[default: ] ==> Hovemeyer
What is your email address?
[default: ] ==> dhovemey@ycp.edu
What is your website URL?
[default: ] ==> http://faculty.ycp.edu/~dhovemey
What is your institution name (e.g, 'Unseen University')?
[default: ] ==> localhost
Enter the URL of the exercise repository
[default: https://cloudcoder.org/repo] ==> 
Warning: loading cloudcoder.properties from filesystem
Creating database
Creating schema version table...
Creating table cc_changes
Creating table cc_configuration_settings
Creating table cc_courses
Creating table cc_course_registrations
Creating table cc_events
Creating table cc_problems
Creating table cc_submission_receipts
Creating table cc_terms
Creating table cc_test_cases
Creating table cc_test_results
Creating table cc_users
Adding configuration settings...
Creating terms...
Creating demo course...
Creating initial user...
Registering initial user for demo course...
Creating hello, world problem in demo course...
Creating test case for hello, world problem...
Success!
```

**Step 7**. Start CloudCoder webapp and builder.  Run the program **Builder2** in the **CloudCoderBuilder2** project (it's in the package that ends with **.server**); this is the component that builds and tests submissions.  Then, right click on **CloudCoder.gwt.xml** in the **org.cloudcoder.app** package in the **CloudCoder** project, then choose Run As &rarr; Web Application; this starts the web application in development mode.  You should see a URL in the **Development Mode** tab.

**Step 8**. Copy the development mode URL into your web browser.  You will probably need to install the GWT development mode plugin.  When you see the login screen, enter your CloudCoder username and password and you should be in business.

# Overview of the projects

CloudCoder consists of a number of Eclipse projects.

**CloudCoder** - this is the webapp, which is implemented in GWT.  It includes both the client-side and server-side code.

**CloudCoderBuilder** - old implementation of the builder, which is the component that builds and tests submissions.  Obsolete, will be removed in the future.

**CloudCoderBuilder2** - new implementatino of the builder.

**CloudCoderJetty** - the [Jetty](http://www.eclipse.org/jetty/) web application server and support code.

**CloudCoderLogging** - jarfiles needed for logging by various projects.

**CloudCoderModelClasses** - the core model classes, shared by the client side (GWT) code, server side code, and other components (such as the builder).

**CloudCoderModelClassesJSON** - serialization and deserialization of model classes using the JSON format.

**CloudCoderModelClassesPersistence** - the persistence layer: support for storing model objects in the database, retrieving them, etc.

**CloudCoderModelClassesTest** - JUnit test cases for the model classes.

**CloudCoderRepository** - the exercise repository webapp.

**CloudCoderRepositoryWebServer** - support for building and deploying the exercise repository webapp as a single jarfile.

**CloudCoderTools** - obsolete, will be removed in the future.

**CloudCoderWebsServer** - support for building and deploying the CloudCoder webapp as a single jarfile.