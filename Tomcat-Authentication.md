The administrative portion of the Harvester should be closed off to non-authenticated users. We will want to create an new administrative group and user(s) that can access the /harvester/admin portion of the application. The instructions follow Tomcat authentication.

## Create a Tomcat User
Edit `/var/lib/tomcat7/conf/tomcat-users.xml` and follow the commented out example in the file. Within the tomcat-users element, we want to create a new role `<role rolename="harvester-admin"/>` and at least one new user with a matching role, e.g., `<user username="admin" password="" roles="harvester-admin"/>`. By default, the passwords are stored in plain text within this file, but Tomcat authentication can be calibrated to use SHA-2 encoded passwords.

After creating the user and role, save and exit the file and restart Tomcat for the changes to take effect: `sudo service tomcat7 restart`

## Restrict Access to /harvester/admin in Orbeon
Now that we have created a new 'harvester-admin' role in Tomcat, we can now restrict access to the administrative backend of the Harvester through Orbeon's web.xml following the standard Tomcat protocol.

Edit `/var/lib/tomcat7/webapps/orbeon/WEB-INF/web.xml` and scroll to the bottom of the file. We will place authentication instructions above the session-config element. After saving web.xml, restart Tomcat.

    <security-constraint>
        <web-resource-collection>
            <web-resource-name>Harvester</web-resource-name>
            <url-pattern>/harvester/admin/*</url-pattern>
        </web-resource-collection>
        <auth-constraint>
            <role-name>harvester-admin</role-name>
        </auth-constraint>
    </security-constraint>
    <login-config>
        <auth-method>BASIC</auth-method>
    </login-config>
    <session-config>
        <session-timeout>720</session-timeout>
    </session-config>

In essence, this restricts anything in the /harvester/admin/* namespace to an authenticated user from the harvester-admin Tomcat role. The authentication method is BASIC (in contrast with FORM), so the login is performed through a browser popup window rather than a web page.

**Note** The XForms web form pages (admin and admin/import) do not function via Apache Proxypass, so you will have to access the administrative section through Orbeon directly at port 8080.