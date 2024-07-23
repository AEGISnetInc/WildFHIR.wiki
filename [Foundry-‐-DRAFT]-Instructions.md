(Modeled after HAPI's "Instructions" page on Foundry):

# Running WildFHIR CE with MySQL

WildFHIR CE connects to a MySQL Server instance running in a separate container. 
* Launching WildFHIR CE using the `docker compose up -d` command (from within the `docker` folder) ensures that WildFHIR CE connects to MySQL correctly.

## Manually Connecting to MySQL

To manually connect to the database when running on Docker Desktop, from the `wildfhircemysql` container view:
1. Click on the **Exec** tab
1. Type `mysql -u root` (there is no default password):


<img width="886" alt="Screenshot 2024-07-23 at 8 40 14 AM" src="https://github.com/user-attachments/assets/814d3532-1b06-42b9-9a18-e3d36c41ccf5">