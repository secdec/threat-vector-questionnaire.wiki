## Threat-Vector-Questionnaire Environment Installation
### Environment Pre-requisites
#### System Requirements:
* Ubuntu Server 16.04.03 (Will Not Work on Ubuntu Desktop. Do not install a desktop on Server)
* 2GB Memory
* 10GB Storage
#### Software Requirements
* Apache Tomcat 8
* MySQL 5.7.20 or later
* OpenJDK 8 JRE
* OpenSSH
#### Useful Tools(optional)
* WinScp 
  - This tool is useful to transfer files from your Windows machine to your Ubuntu Server VM

### Enviorment Setup
1. Install open ssh, default java runtime environment, tomcat8 server, and my sql server 
   - `sudo apt-get install default-jre tomcat8 mysql-server openssh-server`
2. Create Threat-Vector-Questionnaire Database
   - `sudo mysql -u root -p`
   - mysql> `CREATE DATABASE threatVectordb;`
3. Create an admin user for this database
   - mysql> `CREATE USER 'threatVectorAdmin'@'localhost' IDENTIFIED BY '<password>';`
   - mysql> `GRANT ALL PRIVILEGES ON threatVectordb.* TO 'threatVectorAdmin'@'localhost';`
4. Edit the /var/lib/tomcat8/conf/server.xml file
   - `sudo nano path/server.xml`
     - Add the following to the <GlobalNamingResources> body
       - `<Resource name="jdbc/ThreatVectorDatabase" auth="Container" type="javax.sql.DataSource" driverClassName="com.mysql.jdbc.Driver" url="jdbc:mysql://localhost:3306/threatVectordb " username="threatVectorAdmin” password="'<password>" maxActive="-1" maxIdle="-1" />` 
5. Create a file called threat-vector-questionnaire.xml located at /var/lib/tomcat8/conf/Catalina/localhost/threat-vector-questionnaire.xml
   - sudo touch <path>/var/lib/tomcat8/conf/Catalina/localhost/threat-vector-questionnaire.xml
   - sudo nano <path>/var/lib/tomcat8/conf/Catalina/localhost/threat-vector-questionnaire.xml
     - Add the following to the file:
       - `<Context path=""> <ResourceLink name="jdbc/ThreatVectorDatabase" global="jdbc/ThreatVectorDatabase" type="javax.sql.DataSource"/> </Context>`
6. In order to complete the connection to the database, the mysql-connector jar dependency needs to be fulfilled. 
   - Download the mysql-connector from https://dev.mysql.com/downloads/connector/j/.
   - Extract the Archive
   - Locate the jar file and copy it to /usr/share/tomcat8/lib
     - sudo cp <path>/<mysqlConnectorJar> <path>/usr/share/tomcat8/lib/ 
7. Restart tomcat8
   - sudo service tomcat8 restart
