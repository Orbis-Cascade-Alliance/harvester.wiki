The Harvester Github repository must be cloned onto the server and a symlink placed into the Orbeon apps folder in order to finally deploy the application.

1. [Install Git](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04) (It may be necessary to add SSH public keys for servers into user accounts in Github).
2. The repository may be cloned anywhere on the server, but I have always preferred to create `/usr/local/projects`
3. After creating /usr/local/projects, do a `git clone git@github.com:Orbis-Cascade-Alliance/harvester.git` to clone the repository within this location.
4. Navigate into harvester and edit config.xml to set the URL of the application (e.g., http://harvester.orbiscascade.org/ **Note: be sure to include the trailing slash**) and the URL of the NWDA respository RDF. The SPARQL endpoint URLs are unlikely to require modification if Fuseki is running on the same server as Orbeon.
5. Create a symlink within $TOMCAT_HOME/webapps/orbeon/WEB-INF/resources/apps/ to /usr/local/projects/harvester
6. Navigate to the Harvester folder and give write permission to the 'download' folder to all users so that the XForms Admin interface can write RDF/XML, TTL, and JSON-LD data dumps in this location.

After following these instructions, the home page of the public user interface will be available at http://servername:8080/orbeon/harvester/
    