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

#### Red Hat Wildfly Java EE Full & Web Edition - version 20.0.1.Final


