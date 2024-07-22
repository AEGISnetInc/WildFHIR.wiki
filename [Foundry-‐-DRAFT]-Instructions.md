(Modeled after HAPI's "Instructions" page on Foundry):

# Running WildFHIR CE with MySQL

WildFHIR CE connects to a MySQL Server instance running in a separate container.

## Manually Connecting to MySQL

To manually connect to the database when running on Docker Desktop, use the following command or similar:

`docker run -it --rm --network <platform_network_name_from_yml_file> mysql/mysql-server -h mysql-server -U root`

The default password is **password**.d

**WAIT:** See Exec tab to run MySQL commands directly from that.
mysql -u root 
(no password)

NOTE: Need to run Docker compose ... (or use Docker desktop)
 
docker compose up -d (in the compose.yml folder) ... will create a default compose project name without having to naming the project (provides a nonsensical name)...
