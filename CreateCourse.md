To create a course:

Use ssh to log into the webapp server.  Either log into the **cloud** account
directly, or log into an account that can execute the `sudo` command.

If you didn't log into the **cloud** account directly, switch to the
**cloud** account:

```bash
sudo su cloud
```

Once you are running as the **cloud** user, change directory to
the directory containing the web application jar file: if you
used the [[Bootstrap]] script, use the command:

```bash
cd /home/cloud/webapp
```
