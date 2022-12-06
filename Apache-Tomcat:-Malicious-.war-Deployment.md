When you are in tomcat manager, you can see the deployed apps

You can upload your own application by uploading a malicious .war file.
You can find premade .war files in `/usr/share/laudanum/jsp`
A useful RCE .war file is: `cmd.war`

Go to the deployment page in the management console and deploy the .war file under "WAR file to deploy"

Then you go to the main applications page and then deploy the "cmd" application.
Afterwards you should be able to browse to the following URL to run malicious commands
`http://<IP>/cmd/cmd.jsp`