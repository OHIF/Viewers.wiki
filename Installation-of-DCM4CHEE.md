OHIF Viewer DCM4CHEE Server is built on Linux operating system with MySQL database. You can find the installation steps for different databases and Windows at [dcm4chee-arc-light Installation](https://github.com/dcm4che/dcm4chee-arc-light/wiki/Installation).   


## Requirements   
* [Java SE 8 or later](http://openjdk.java.net/)
* [dcm4chee-arc-5.11.0-mysql](https://sourceforge.net/projects/dcm4che/files/dcm4chee-arc-light5/5.11.0/)
* [Wildfly 11.0.0.Final](http://wildfly.org/downloads/)
* [MySQL](https://dev.mysql.com/downloads/mysql/)
* [JDBC Driver for MySQL](https://www.mysql.com/products/connector/)
* OpenLDAP
* LDAP Browser: [Apache Directory Studio 2.0.0-M9](https://directory.apache.org/studio/downloads.html)

## Environment Variables   
* **$DCM4CHEE_ARC** should point the path of dcm4chee-arc-5.11.0-mysql
* **$WILDFLY_HOME** should point the path of Wildfly 11.0.0

## Initialize MySQL Database   
1. Create database and grant access to user:    
```
> mysql -u root -p<root-password>
 mysql> create database <database-name>;
 mysql> create user '<user-name>'@localhost identified by '<user-name>'
 mysql> grant all on <database-name>.* to '<user-name>' identified by '<user-password>';
 mysql> quit
```

2. Create tables and indexes:   
```
> mysql -u <user-name> -p<user-password> <database-name> < $DCM4CHEE_ARC/sql/create-mysql.sql
```

## Setup LDAP Server   

### OpenLDAP with dynamic runtime configuration  
1. To install and start OpenLDAP:   

```
> sudo su
> yum -y install openldap-servers openldap-clients
> cp /usr/share/openldap-servers/DB_CONFIG.example /var/lib/ldap/DB_CONFIG
> chown ldap. /var/lib/ldap/DB_CONFIG
> /etc/rc.d/init.d/slapd start
> chkconfig slapd on 
```

2. Set OpenLDAP root password.

* Generate encrypted root password
```
> slappasswd

New password:
Re-enter new password:
{SSHA}xxxROOT_PASSWORDxxx 
```

* Specify the password generated above for root

```
> vi chrootpw.ldif 

dn: olcDatabase={0}config,cn=config
changetype: modify
add: olcRootPW
olcRootPW: {SSHA}xxxROOT_PASSWORDxxx
```

* Add authentication

```
> ldapadd -Y EXTERNAL -H ldapi:/// -f chrootpw.ldif   

SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "olcDatabase={0}config,cn=config"
```

2. Set dcm4che domain on LDAP DB. 

* Generate encrypted password for admin

```
> slappasswd

New password:
Re-enter new password:
{SSHA}xxxADMIN_PASSWORDxxx 
```

* Specify the password generated for 'dcm4che' domain

```
> vi chdomain.ldif 
```

```
dn: olcDatabase={1}monitor,cn=config
changetype: modify
replace: olcAccess
olcAccess: {0}to * by dn.base="gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth"
  read by dn.base="cn=admin,dc=dcm4che,dc=org" read by * none

dn: olcDatabase={2}bdb,cn=config
changetype: modify
replace: olcSuffix
olcSuffix: dc=dcm4che,dc=org

dn: olcDatabase={2}bdb,cn=config
changetype: modify
replace: olcRootDN
olcRootDN: cn=admin,dc=dcm4che,dc=org

dn: olcDatabase={2}bdb,cn=config
changetype: modify
add: olcRootPW
olcRootPW: {SSHA}xxxADMIN_PASSWORDxxx  

dn: olcDatabase={2}bdb,cn=config
changetype: modify
add: olcAccess
olcAccess: {0}to attrs=userPassword,shadowLastChange by
  dn="cn=admin,dc=dcm4che,dc=org" write by anonymous auth by self write by * none
olcAccess: {1}to dn.base="" by * read
olcAccess: {2}to * by dn="cn=admin,dc=dcm4che,dc=org" write by * read
```

* Add authentication

```
> ldapmodify -Y EXTERNAL -H ldapi:/// -f chdomain.ldif   

SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "olcDatabase={1}monitor,cn=config"

modifying entry "olcDatabase={2}bdb,cn=config"

modifying entry "olcDatabase={2}bdb,cn=config"

modifying entry "olcDatabase={2}bdb,cn=config"
```

```
> vi basedomain.ldif 

dn: cn=admin,dc=dcm4che,dc=org
changetype: add
objectClass: simpleSecurityObject
objectClass: organizationalRole
cn: admin
description: LDAP administrator
userPassword: {SSHA}xxxADMIN_PASSWORDxxx 

```

```
> ldapadd -x -D cn=admin,dc=dcm4che,dc=org -W -f basedomain.ldif 

Enter LDAP Password:     # admin password

adding new entry "dc=dcm4che,dc=org"

adding new entry "cn=admin,dc=dcm4che,dc=org"

adding new entry "ou=People,dc=dcm4che,dc=org"

adding new entry "ou=Group,dc=dcm4che,dc=org"

```

### Apache DS 2.0.0   

1. Install Apache DS 2.0.0-M20 on the system and start Apache DS.   

2. Install Apache Directory Studio 2.0.0-M9 and create a new LDAP Connection with:  

```
Network Parameter:
    Hostname: localhost
    Port:     10389
Authentication Parameter:
    Bind DN or user: uid=admin,ou=system
    Bind password:   secret

```

3. Import LDAP schema files for Apache DS:   

```
$DCM4CHEE_ARC/ldap/apacheds/dicom.ldif
$DCM4CHEE_ARC/ldap/apacheds/dcm4che.ldif
$DCM4CHEE_ARC/ldap/apacheds/dcm4chee-archive.ldif
```

## Setup Non-secured Wildfly   
1. Copy configuration files into the WildFly installation:   
```
cp -r $DCM4CHEE_ARC/configuration/dcm4chee-arc $WILDFLY_HOME/standalone/configuration
```

Note: Beside LDAP Connection configuration dcm4chee-arc/ldap.properties, the private key dcm4chee-arc/key.jks used in TLS connections are not stored in LDAP. Ensure that one's LDAP specific values are present in the file $WILDFLY_HOME/standalone/configuration/dcm4chee-arc/ldap.properties.   

2. The Java EE 7 Full Profile configuration can be used as base configuration. To preserve the original WildFly configuration one may copy the original configuration file for JavaEE 7 Full Profile:   

```
> cd $WILDFLY_HOME/standalone/configuration/   
> cp standalone-full.xml dcm4chee-arc.xml
```   

3. Install DCM4CHE libraries as JBoss modules:
```
> cd  $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/dcm4che-jboss-modules-5.11.0.zip
```

4. Install JAI Image IO 1.2 libraries as JBoss module   
```
> cd  $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/jai_imageio-jboss-modules-1.2-pre-dr-b04.zip
```

5. Install QueryDSL 4.1.4 libraries as JBoss module:   
```
> cd  $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/querydsl-jboss-modules-4.1.4-noguava.zip
```

6. Install jclouds 2.0.2 libraries as JBoss modules:   
```
> cd  $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/jclouds-jboss-modules-2.0.2-noguava.zip
```

7. Install ecs-object-client 3.0.0 libraries as JBoss modules:   
```
> cd  $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/ecs-object-client-jboss-modules-3.0.0.zip
```

8. Install JDBC Driver for MySQL

```
> cd $WILDFLY_HOME
> unzip $DCM4CHEE_ARC/jboss-modules/jdbc-jboss-modules-1.0.0-mysql.zip
> cp mysql-connector-java-5.1.45/mysql-connector-java-5.1.45-bin.jar modules/com/mysql/main/
```

Verify, that the actual JDBC Driver file name matches the path in the provided module.xml, e.g.:

```
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.1" name="com.mysql">
    <resources>
        <resource-root path="mysql-connector-java-5.1.45-bin.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
```

9. Start WildFly in standalone mode with the correct configuration file:   
```
$WILDFLY_HOME/bin/standalone.sh -c dcm4chee-arc.xml
```

Verify, that JBoss started successfully.   

```

=========================================================================

  JBoss Bootstrap Environment

  JBOSS_HOME: wildfly-11.0.0.Final

  JAVA: java

  JAVA_OPTS:  -server -Xms64m -Xmx512m -XX:MetaspaceSize=96M -XX:MaxMetaspaceSize=256m -Djava.net.preferIPv4Stack=true -Djboss.modules.system.pkgs=org.jboss.byteman -Djava.awt.headless=true

=========================================================================

:


09:22:54,094 INFO  [org.jboss.as] (Controller Boot Thread) WFLYSRV0025: WildFly Full 11.0.0.Final (WildFly Core 3.0.8.Final) started in 28397ms - Started 1839 of 2270 services (683 services are lazy, passive or on-demand)

```

10. Add JDBC Driver into the server configuration using JBoss CLI in a new console window:   
```
> $WILDFLY_HOME/bin/jboss-cli.sh -c   
[standalone@localhost:9990 /] /subsystem=datasources/jdbc-driver=mysql:add(driver-name=mysql,driver-module-name=com.mysql)
```

11. Create and enable a new Data Source bound to JNDI name java:/PacsDS using JBoss CLI:   
```
[standalone@localhost:9990 /] data-source add --name=PacsDS \
>     --driver-name=mysql \
>     --connection-url=jdbc:mysql://<host>:3306/<database-name>\
>     --jndi-name=java:/PacsDS \
>     --user-name=<user-name> \
>     --password=<user-password>
[standalone@localhost:9990 /] data-source enable --name=PacsDS
```

12. Create JMS Queues using JBoss CLI:   
```
[standalone@localhost:9990 /] jms-queue add --queue-address=StgCmtSCP --entries=java:/jms/queue/StgCmtSCP
[standalone@localhost:9990 /] jms-queue add --queue-address=StgCmtSCU --entries=java:/jms/queue/StgCmtSCU
[standalone@localhost:9990 /] jms-queue add --queue-address=MPPSSCU --entries=java:/jms/queue/MPPSSCU
[standalone@localhost:9990 /] jms-queue add --queue-address=IANSCU --entries=java:/jms/queue/IANSCU
[standalone@localhost:9990 /] jms-queue add --queue-address=Export1 --entries=java:/jms/queue/Export1
[standalone@localhost:9990 /] jms-queue add --queue-address=Export2 --entries=java:/jms/queue/Export2
[standalone@localhost:9990 /] jms-queue add --queue-address=Export3 --entries=java:/jms/queue/Export3
[standalone@localhost:9990 /] jms-queue add --queue-address=HL7Send --entries=java:/jms/queue/HL7Send
[standalone@localhost:9990 /] jms-queue add --queue-address=RSClient --entries=java:/jms/queue/RSClient
[standalone@localhost:9990 /] jms-queue add --queue-address=CMoveSCU --entries=java:/jms/queue/CMoveSCU
```

13. If you are using Wildfly 10(or higher), to make Wildfly 10(or higher) behave like default in Wildfly 9, adjust the managed-executor-services configuration using JBoss CLI as given below:   
```
[standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:undefine-attribute(name=hung-task-threshold)
[standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=long-running-tasks,value=true)
[standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=core-threads,value=2)
[standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=max-threads,value=100)
[standalone@localhost:9990 /] /subsystem=ee/managed-executor-service=default:write-attribute(name=queue-length,value=0)
```

14. Deploy DCM4CHEE Archive 5.x using JBoss CLI, e.g.:   
```
[standalone@localhost:9990 /] deploy $DCM4CHEE_ARC/deploy/ dcm4chee-arc-ear-5.11.0-mysql.ear
```

Verify that the Web UI is accessible at http://localhost:8080/dcm4chee-arc/ui2.   

One may undeploy DCM4CHEE Archive at any time using JBoss CLI, e.g.:   
```
[standalone@localhost:9990 /] undeploy dcm4chee-arc-ear-5.11.0-mysql.ear
```
## Setup Secured Wildfly
Follow the LDAP/Database and related configuration first.   

### Requirements
* Java 8
* [dcm4chee-5.11.0-mysql-secure-ui](https://sourceforge.net/projects/dcm4che/files/dcm4chee-arc-light5/5.11.0/)  
* [Wildfly 11.0.0](http://wildfly.org/downloads/)  
* [Keycloak-Overlay-3.4.3.Final and Keycloak Wildfly Client Adapter](http://www.keycloak.org/downloads.html)   
* [Maven](https://maven.apache.org/download.cgi)


### Environment Variables   
* **$DCM4CHEE_ARC** should point the path of dcm4chee-arc-5.11.0-mysql-secure-ui
* **$WILDFLY_HOME** should point the path of Wildfly 11.0.0   

1. Unzip the keycloak overlay and wildfly adapter zip files into Wildfly directory.  

2. Copy configuration files into the WildFly installation:   
```
cp -r $DCM4CHEE_ARC/configuration/dcm4chee-arc $WILDFLY_HOME/standalone/configuration
```

Note: Beside LDAP Connection configuration dcm4chee-arc/ldap.properties, the private key dcm4chee-arc/key.jks used in TLS connections are not stored in LDAP. Ensure that one's LDAP specific values are present in the file $WILDFLY_HOME/standalone/configuration/dcm4chee-arc/ldap.properties.   

The Java EE 8 Full Profile configuration can be used as base configuration. To preserve the original WildFly configuration one may copy the original configuration file for JavaEE 8 Full Profile:   
```
> cd $WILDFLY_HOME/standalone/configuration/
> cp standalone-full.xml dcm4chee-arc.xml
```  

3. Modify the $WILDFLY_HOME/bin/keycloak-install.cli   
```
    Change
    embed-server --server-config=standalone.xml
    To
    embed-server --server-config=dcm4chee-arc.xml
```

4. Run the below command from $WILDFLY_HOME/bin to add Keycloak to Wildfly server configuration  
```
jboss-cli.sh --file=keycloak-install.cli
```

5. In the dcm4chee-arc.xml, in the keycloak-server subsystem section add eventsListener and its provider, as shown below:  

```
     ...........
        <subsystem xmlns="urn:jboss:domain:keycloak-server:1.1">
          <web-context>auth</web-context>
            <providers>
               <provider>
                  module:org.dcm4che.audit-keycloak
               </provider>
            </providers>
            ............
            <spi name="eventsListener">
               <provider name="dcm4che-audit" enabled="true">
                   <properties>
                      <property name="include-events" value="[&quot;LOGIN&quot;, &quot;LOGIN_ERROR&quot;, &quot;LOGOUT&quot;, &quot;LOGOUT_ERROR&quot;]"/>
                   </properties>
                </provider>
             </spi>
             ...........
        </subsystem>
        ...........
```

6. Add following system properties just below the list of extensions in the dcm4chee-arc.xml: 

```
   <system-properties>
       <property name="auth-server-url" value="/auth"/>
       <property name="realm-name" value="dcm4che"/>
   </system-properties>
```

Also, one needs to change the value of spec-descriptor-property-replacement

change   

```
   <subsystem xmlns="urn:jboss:domain:ee:4.0">
               <spec-descriptor-property-replacement>false</spec-descriptor-property-replacement>
               ........
   </subsystem> 
```

to

```
   <subsystem xmlns="urn:jboss:domain:ee:4.0">
               <spec-descriptor-property-replacement>true</spec-descriptor-property-replacement>
               ........
   </subsystem>
```


7. Build the latest released dcm4chee-arc-light project using -Dsecure=all to have secure version of RESTful services.

```
    mvn clean
    mvn install -Dsecure=all
```

8. Update the DCM4CHE dcm4chee-arc-light libraries as JBoss modules:   

```
    > cd  $WILDFLY_HOME
    > unzip $DCM4CHEE_ARC/jboss-modules/dcm4che-jboss-modules-5.11.0.zip
```

9. Start Wildfly and run the below command to install Keycloak adapter
   
```
 > $WILDFLY_HOME/bin/jboss-cli.sh -c --file=adapter-elytron-install.cli
```

10. Login to the keycloak admin at http://localhost:8080/auth and create new Keycloak admin user

```
    http://localhost:8080/auth
    User/Password :  admin/admin
```

11. Add a new Realm and note down its Public key from the Keys tab (This will be required in Steps 19) 

```
    Name : dcm4che
```
12. Create a new Client 'dcm4chee-arc-ui' in 'dcm4che' realm. This configuration will only secure the archive UI.   

```
   Client Id : dcm4chee-arc-ui
   Valid Redirect UIs : /dcm4chee-arc/ui2/*
   Admin URL : http://localhost:8080/dcm4chee-arc/ui2
   Access Type : Confidential
   Note down its Secret-Key under the Credentials tab (This will be required in Step 19)  
```

13. Create a new Client 'dcm4chee-arc-rs' in 'dcm4che' realm   

```
    Client Id : dcm4chee-arc-rs
    Valid Redirect UIs : /dcm4chee-arc/*
    Access Type : Confidential
    Note down its Secret-Key under the Credentials tab (This will be required in Step 20) 

```  

14. Add a 3 new Roles   

```
   Role name : admin
   Role name : auditlog
   Role name : user
```

15. Add a 2 new Users   

```
   Username : user
   Under the Role Mappings tab, map the 'user' role to this newly created user. 
   Under the Credentials tab, set the Password for this user.

   Username : admin
   Under the Role Mappings tab, map the 'user', 'auditlog' and 'admin' roles to this newly created user. 
   Under the Credentials tab, set the Password for this user.
```   

16. In the Events section, under the Config tab in Events Config, add an Event Listener '**dcm4che-audit**' and save it.   

17. Log out and stop the Wildfly and do rest of the Installation steps for Wildfly as given here : Step nos. 3-13  

18. Restart Wildfly and deploy secured version of DCM4CHEE archive   

```
    [standalone@localhost:9999 /] deploy $DCM4CHEE_ARC/deploy/dcm4chee-arc-ear-5.11.0-mysql-secure-ui.ear   
```

19. To configure Keycloak settings (done in steps above) in Wildfly configuration for secure UI   

```
  /subsystem=keycloak/secure-deployment=dcm4chee-arc-ui2-5.11.0-secure.war/:add(realm=dcm4che,resource=dcm4chee-arc-ui,realm-public-key=<Public-Key>,auth-server-url=/auth)
  /subsystem=keycloak/secure-deployment=dcm4chee-arc-ui2-5.11.0-secure.war/credential=secret:add(value=<Secret-Key>)
```

20. To configure Keycloak settings (done in steps above) in Wildfly configuration for secure RESTful services

```
/subsystem=keycloak/secure-deployment=dcm4chee-arc-war-5.11.0-secure.war/:add(realm=dcm4che,resource=dcm4chee-arc-rs,realm-public-key=<Public-Key>,auth-server-url=/auth)
/subsystem=keycloak/secure-deployment=dcm4chee-arc-war-5.11.0-secure.war/credential=secret:add(value=<Secret-Key>)
```

21. Access Keycloak user login page to start using secured archive at http://localhost:8080/dcm4chee-arc/ui2.  