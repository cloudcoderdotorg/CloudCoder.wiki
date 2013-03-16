This web page contains instructions for installing and configuring CloudCoder
on some variety of Linux or Unix other than Ubuntu or Debian.
(If you can use Ubuntu or Debian, use the [[Bootstrap]] instructions.)

Note that these instructions are a work in progress.

## Install required packages

You should install

* OpenJDK (1.6 or later)
* MySQL (version 5 or later)
* Apache (version 2 or later), with SSL

For example, if you are running a Linux distribution which uses the
`yum` package manager, the command might be something like:

```bash
sudo yum install java-1.6.0-openjdk.x86_64 mysql mysql-server httpd mod_ssl
```

(Note that in the command above `httpd` is Apache.)

You will need to
consult your distribution's documentation to determine exactly which packages
you need and how to install them.

You may need to start the MySQL server: one of the following commands
may work:

```bash
# Works on Amazon Linux
sudo /etc/init.d/mysqld start
```

```bash
# Works on Fedora?
sudo systemctl start mysqld.service
```

You may need to configure the system so that MySQL starts automatically.
For example, on Amazon Linux this is

```bash
sudo chkconfig mysqld on
```

You may also need to configure a password for the MySQL root user.

```bash
sudo /usr/bin/mysqladmin -u root password 'new-password'
```

(Replace `new-password` with the actual root user password.)

## Create CloudCoder database and database user

CloudCoder needs a database in which to store the exercises, user information,
submissions, etc.  It also needs a database user account with which to
access this database.

You should be able to use the following commands:

```bash
mysql --user=root --pass \
--execute="create user 'cloudcoder'@'localhost' identified by 'ccuserpassword'"
mysql --user=root --pass \
--execute="grant all on cloudcoderdb.* to 'cloudcoder'@'localhost'"
```

Replace `ccuserpassword` with the password you would like to use for the
MySQL `cloudcoder` user.  For each command, you will be prompted
to enter the password for the MySQL `root` user.

## Install the webapp

Log into the server you will use to host the web application.
Create a `cloud` user account, which is the user under which the
webapp will run.  For example, using the `useradd` command:

```bash
sudo useradd cloud
```
 Switch over to running as the `cloud` user:

```bash
sudo su cloud
cd /home/cloud
```

Create a `webapp` directory under the `cloud` user's home directory
and navigate into it:

```bash
mkdir -p webapp
cd webapp
```

Download the latest version of the CloudCoder webapp:

```bash
wget http://s3.amazonaws.com/cloudcoder-binaries/LATEST
wget http://s3.amazonaws.com/cloudcoder-binaries/cloudcoderApp-`cat LATEST`.jar
```

## Configure the webapp

Run the following command to configure CloudCoder:

```bash
java -jar cloudcoderApp-v*.jar configure
```