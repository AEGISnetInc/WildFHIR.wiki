**JH Note**: I **_believe_** Skycapp uses the ORAS (OCI Registry as Storage) CLI to interrogate the container manifest(s) to populate the information under the blue buttons on the "Configuration Wizard" Foundry product page tab (like shown in this example from the HAPI product page):

<img width="450" alt="Screenshot 2024-07-23 at 8 57 32 AM" src="https://github.com/user-attachments/assets/cf86ebad-546b-4546-b8eb-4f3dc78dd867">

From looking at HAPI and other Foundry product pages, I believe our values will be something like this:

## Select Build
Latest

## Configuration
r4-20.0.1.Final-mysql8.0   (For the wildfhirce-wildfly Docker repo)

r4-mysql8.0  (For the wildfhirce-mysql Docker repo) 


## Tasks

I don't know where this comes from. For HAPI, the same values appear, regardless of `Build` or `Configuration` choices made:
* 1  minimum instances
* 0 maximum instances (HUH?)
* 1500 MB minimum memory

## Default Runtime Settings

Currently, we cannot support this in this way.

WildFHIR CE allows for adjustments to runtime settings via the `Code` database table, as described here: https://github.com/AEGISnetInc/WildFHIR/wiki/Configuration-Managment#code-table-entries
