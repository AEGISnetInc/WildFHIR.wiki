## Software Dependencies

### Download Links

* Oracle Java JDK 11 - https://www.oracle.com/java/technologies/javase/jdk11-archive-downloads.html
* Oracle MySQL 8.0.x Community Edition - https://dev.mysql.com/downloads/mysql
* Red Hat Wildfly 20.0.1.Final - https://download.jboss.org/wildfly/20.0.1.Final/wildfly-20.0.1.Final.zip

### Installation

Please following the download links to obtain the dependent software for your platform operating system.

The current dependent software versions that support the AEGIS WildFHIR Community Edition Test Server are:

#### Oracle Java JDK 11 - version 11.0.22

After installation of the Java JDK, set the following environment variables - JAVA_HOME values are examples and must be replaced with your actual installed location.

| Environment Variable | Value (Windows) | Value (Linux) |
| :------------------- | :-------------- | :------------ |
| JAVA_HOME | C:\Program Files\Java\jdk-11.0.22 | /opt/java/jdk-11.0.22 |
| JAVA_TOOL_OPTIONS | -Dfile.encoding=UTF8 | -Dfile.encoding=UTF8 |
| PATH | %PATH%;%JAVA_HOME%\bin | $PATH:$JAVA_HOME/bin |

#### Oracle MySQL Community Edition - version 8.0.31+

Install the following MySQL components

* MySQL Server
* MySQL Workbench
* Connector/J

#### Red Hat Wildfly Java EE Full & Web Edition - version 20.0.1.Final

Unzip the `wildfly-20.0.1.Final.zip` archive to an appropriate folder on your machine. For example,

| OS   | Folder / Directory |
| :--- | :----------------- |
| Windows | C:\Apps\RedHat\wildfly-20.0.1.Final |
| Linux | /opt/RedHat/wildfly-20.0.1.Final |

## AEGIS WildFHIR Server

### Download Release Artifacts

Download the AEGIS WildFHIR Community Edition current release artifacts - https://github.com/AEGISnetInc/WildFHIR/releases

* Server application WAR file - wildfhir_rest_server.war
* Database script files (currently only supporting the MySQL RDBMS) - mysql.zip

### Setup and Configuration

#### Oracle MySQL Community Edition - version 8.0.31+

The `mysql.zip` archive contains the SQL script files that create and populate the `wildfhirr4` database. Execute the script files in the following sequence either from the MySQL Workbench or the `mysql` command line interface.

| Seq  | Script File | Description |
| :--- | :---------- | :---------- |
| 1 | **wildfhirr4_DDL.sql** | Creates the database user `wildfhiruser`, tables and indexes |
| 2 | **calcDistanceKm_function.sql** | Creates the calcDistanceKm function used by the Location `near` search parameter |
| 3 | **calcDistanceMi_function.sql** | Creates the calcDistanceMi function used by the Location `near` search parameter |
| 4 | **code_insert.sql** | Inserts all the dynamic configuration code setting values |
| 5 | **conformance_insert.sql** | Inserts the placeholder rows for the WildFHIR CapablityStatement |
| 5a | **WildFHIRBaseCapabilityStatement.xml** | WildFHIR base CapabilityStatement contents used to generate the actual CapabilityStatement via the $capability-reload operation |

Or, import the `wildfhirr4` database from the script **wildfhirr4_MySQL8_export.sql** which is an export of the database with all of the above steps completed.

**IMPORTANT _the `wildfhiruser` user account must be manually created if importing from the export script file and then the `wildfhirr4` database assigned to the user._**

After the `wildfhirr4` database has been created and setup using either of the previous steps, ALL database permissions must be granted to the `wildfhiruser` user account for the `wildfhirr4` database. This includes the "GRANT OPTION" needed for the creation of temporary tables used in the FHIR search logic.

**PRE-POPULATING RESOURCE DATA** - The following SQL script files may be executed to pre-populate the `wildfhirr4` database with the FHIR R4 v4.0.1 specification example data.

| Seq  | Script File | Description |
| :--- | :---------- | :---------- |
| 1 | **resource_r4_insert.sql** | Inserts the FHIR R4 v4.0.1 example resources instance data |
| 2 | **resourcemetadata_r4_insert.sql** | Inserts the FHIR R4 v4.0.1 example resources search data |


#### Red Hat Wildfly Java EE Full & Web Edition - version 20.0.1.Final

Installation of the Red Hat Wildfly 20.0.1-Final software is simply unzipping the downloaded `wildfly-20.0.1.Final.zip` archive file to an appropriate folder on your machine. (See above)

The Wildfly installed folder will be referred to as `**WILDFLY_HOME**`.

Once installed, the following configuration steps are needed.

**JAVA_HOME** - Make sure your JAVA_HOME environment variable is correctly set to the installed Oracle Java JDK 11 folder. For example,

| OS   | JAVA_HOME |
| :--- | :-------- |
| Windows | C:\Program Files\Java\jdk-11.0.22 |
| Linux | /opt/Java/jdk-11.0.22 |

**Wildfly /modules** - Wildfly does not include the MySQL Connector/J library by default.

- Create the following folder: WILDFLY_HOME/modules/system/layers/base/com/mysql/main
- Copy the MySQL Connector/J library file to this folder; for example `mysql-connector-j-8.0.31.jar`.
- Create a file named `module.xml` in this folder with the following contents.

```
<?xml version="1.0" encoding="UTF-8"?>
<module xmlns="urn:jboss:module:1.5" name="com.mysql">
  <resources>
    <resource-root path="mysql-connector-j-8.0.31.jar"/>
  </resources>
  <dependencies>
    <module name="javax.api"/>
    <module name="javax.transaction.api"/>
  </dependencies>
</module>
```

**Wildfly /bin** - The Wildfly `standalone` container is used for the deployed WildFHIR CE application. The following `WILDFLY_HOME/bin` start script and configuration files need to be modified.

| OS   | Start Files |
| :--- | :---------- |
| Windows | **standalone.bat**, **standalone.conf.bat** |
| Linux | **standalone.sh**, **standalone.conf** |

**standalone.bat** - Add the following start command option to allow use of standard ports 80 and 443.

```
      ...
      %SERVER_OPTS% ^
       -b 0.0.0.0
```

**standalone.conf.bat** - Update and add the following Java options.

Update:
```
rem # JVM memory allocation pool parameters - modify as appropriate.
set "JAVA_OPTS=-Xms2048M -Xmx8192M -XX:MaxMetaspaceSize=1024M -XX:+UseCompressedOops -XX:-UseParallelGC"
```

Add:
```
rem # Set UTF8 character encoding
set "JAVA_OPTS=%JAVA_OPTS% -Dfile.encoding=UTF8"

and

rem # Set log4j2 CVE-2021-44228 mitigation
set "JAVA_OPTS=%JAVA_OPTS% -Dlog4j2.formatMsgNoLookups=true"
```

**standalone.conf** - Update and add the following Java options.

Update:
```
   JAVA_OPTS="-Xms2048M -Xmx8192M -XX:MaxMetaspaceSize=1024M -XX:+UseCompressedOops -XX:-UseParallelGC -Djava.net.preferIPv4Stack=true"
```

Add:
```
# Set UTF8 character encoding
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=UTF8"

and

# Set log4j2 CVE-2021-44228 mitigation
JAVA_OPTS="$JAVA_OPTS -Dlog4j2.formatMsgNoLookups=true"
```

**standalone.conf** - Update and add the following Java options.

Update:
```
   JAVA_OPTS="-Xms2048M -Xmx8192M -XX:MaxMetaspaceSize=1024M -XX:+UseCompressedOops -XX:-UseParallelGC -Djava.net.preferIPv4Stack=true"
```

Add:
```
# Set UTF8 character encoding
JAVA_OPTS="$JAVA_OPTS -Dfile.encoding=UTF8"

and

# Set log4j2 CVE-2021-44228 mitigation
JAVA_OPTS="$JAVA_OPTS -Dlog4j2.formatMsgNoLookups=true"
```

**Wildfly /standalone/configuration** - The Wildfly `standalone` container is used for the deployed WildFHIR CE application. The `standalone.xml` configuration file needs to be modified.

**subsystem xmlns="urn:jboss:domain:datasources:6.0"** - Add the `wildfhirr4` datasource and MySQL driver configuration sections.

```
                <datasource jta="true" jndi-name="java:/wildfhirR4DS" pool-name="wildfhirR4DS" enabled="true" use-java-context="true">
                    <connection-url>jdbc:mysql://localhost:3306/wildfhirr4?useUnicode=yes&amp;useSSL=false&amp;verifyServerCertificate=false&amp;allowPublicKeyRetrieval=true</connection-url>
                    <driver>mysql</driver>
                    <transaction-isolation>TRANSACTION_READ_COMMITTED</transaction-isolation>
                    <pool>
                        <min-pool-size>20</min-pool-size>
                        <max-pool-size>100</max-pool-size>
                        <prefill>true</prefill>
                        <use-strict-min>false</use-strict-min>
                    </pool>
                    <security>
                        <user-name>wildfhiruser</user-name>
                        <password>wildfhiruser</password>
                    </security>
                    <validation>
                        <validate-on-match>false</validate-on-match>
                        <background-validation>false</background-validation>
                    </validation>
                    <statement>
                        <prepared-statement-cache-size>100</prepared-statement-cache-size>
                        <share-prepared-statements>true</share-prepared-statements>
                    </statement>
                </datasource>
```

```
                    <driver name="mysql" module="com.mysql">
                        <driver-class>com.mysql.cj.jdbc.Driver</driver-class>
                        <xa-datasource-class>com.mysql.cj.jdbc.MysqlXADataSource</xa-datasource-class>
                    </driver>
```

**socket-binding-group name="standard-sockets"** - (Optional) If the use of standard ports 80 and 443 are needed, update this section with the following.

```
        <socket-binding name="http" port="${jboss.http.port:80}"/>
        <socket-binding name="https" port="${jboss.https.port:443}"/>
```

