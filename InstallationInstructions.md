# Installation Instructions
## Table of Contents
- [Installation Instructions](#installation-instructions)
  - [Containers](#containers)
  - [Frontend](#frontend)
  - [Backend](#backend)
  - [Keycloak](#keycloak)
  - [Database](#database)
## Containers
Both the API server and website runs inside of containers and because of this the host machines that run these containers need a container runtime. All runtimes should handle these containers in a generic manner, so as long as the machine is able to run containers the ones provided as part of this application should function as well.

Most cloud providers have container instance resources available which are how the containers were hosted during development, Azure Web Apps to be more precise. The environment in which you run the containers will vary depending on your needs, this should be evaluated before the application is deployed.
## Frontend
The frontend container comes with all dependencies baked in, and should simply start to function when the container has been started and the internal port 80 has been forwarded to an appropriate endpoint. The only configuration needed is that two environment variables need to be set inside the container. 

```REACT_APP_SERVER_URL``` specifies the endpoint for the API server with which the website will communicate to gain access to the database and the Keycloak server. This environment variable needs to be set to a valid endpoint on which the API server is running (eg. ```https://somewebsite.reg```).
```REACT_APP_NODE_ENV``` needs to be set to ```production``` to tell node that it's running in a production environment.

The frontend container is available inside of our registry and can be downloaded using a CRI (Container Runtime Interface) with the URL mefitexperisregistry.azurecr.io/frontend:latest. For instance, with docker, you can run this command to download the container: ```docker pull mefitexperisregistry.azurecr.io/frontend:latest```. This requires you to be authenticated to the registry, contact our support for further instructions and access.
## Backend
The backend container runs the API server, which leverages .NET to provide endpoints for both authentication and access to the data stored in the database. Just like with the frontend container this requires a container runtime to be installed on the host machine that runs the server, many cloud providers have resources that can be used to run container instances if an on-premise solution doesn't fit your use case.

Several environmental variables need to be set for the API server to function correctly, below is a table showing each of them

| Variable                         | Description 
| -------------------------------- | --------------- 
| Keycloak__ApiClientId            | This is the id of the client registered in Keycloak which the API server uses to authenticate users and fetch auth tokens. This needs to be set to the id of the client you registered for the API server on Keycloak.
| Keycloak__ApiClientSecret        | This is the secret the API server uses to verify its identity to the Keycloak server for user authentication operations, this value should be available in the API client that was registered on Keycloak. See Keycloak documentation for more info.
| Keycloak__ApiClientTokenEndpoint | The URL the API server uses to fetch a token from Keycloak to authenticate users. Should be set to: ```https://<Keycloak-server-address>/auth/realms/<mefit-realm>/protocol/openid-connect/token```
| Keycloak__BaseAddress            | The address to the Keycloak server. Used by the API server to build requests.
| Keycloak__CliClientId            | This is the client id of the admin CLI client in Keycloak, the default value here is "admin-cli"
| Keycloak__CliClientSecret        | This is the secret used to verify the identity of the admin CLI client and the value can be found in the admin CLI client on the Keycloak server.
| Keycloak__CliClientTokenEndpoint | This is the URL the admin CLI token uses to fetch an admin auth token which it needs to add, delete and update users in the Keycloak realm. This should point to the master realms token endpoint, the default is: ```https://<Keycloak-server-address>/auth/realms/master/protocol/openid-connect/token```
| Keycloak__UserEndpoint           | This variable contains the URI to the MeFit realms user administration endpoint. This should be set to ```/auth/admin/realms/<mefit-realm>/users/```
| Server__ConnectionString         | This is the connection string to the database, refer to the documentation of the SQL server you're using to find this.
| TokenSecrets__IssuerURI          | This is the URL to the realm which the server accepts as a valid token issuer. This should point to ```https://<keycloak-server-url>/auth/realms/<mefit-realm>```
| TokenSecrets__KeyURI             | This is the URL that the API server uses to fetch certs to set up secure communication with the Keycloak server. This should be set to ```https://<keycloak-server-url>/auth/realms/<mefit-realm>/protocol/openid-connect/certs```
| UsernameQueryEndpoint            | This is the URI the API server will use to query Keycloak for the usernames that are already in use inside of the realm. This should be set to ```/auth/admin/realms/<mefit-realm>/users?username=```

The backend container is available inside of our registry and can be downloaded using a CRI (Container Runtime Interface) with the URL mefitexperisregistry.azurecr.io/mefitapi:latest. For instance, with docker, you can run this command to download the container: ```docker pull mefitexperisregistry.azurecr.io/mefitapi:latest```. This requires you to be authenticated to the registry, contact our support for further instructions and access.
## Keycloak
MeFit uses a Keycloak server to authenticate users and store privacy-sensitive user information. Because of this, the application requires a Keycloak server to function correctly. This server can also be run as a container on any machine or cloud resource that supports it.

The Keycloak server should have a new realm created for the application, along with a new client used by the API server. The admin-cli client in the master realm also needs to be configured to allow for ```Direct Acess Grants```, which can be enabled in the ```Clients ---> admin-cli``` section in the realm configuration on the Keycloak server administration page.

Keycloak can be downloaded here: https://www.keycloak.org/downloads. The version used by MeFit is Keycloak 15.02
## Database
MeFit uses a Microsoft SQL Server to persist data. The API server makes use of Entity Framework which means that any instance of the API server needs to have access to an instance of Microsoft SQL Server. The database also needs to be initialized with a schema matching the one below. Setting up security and backups are up to the operator's discretion, depending on the needs of their business.

![Database Diagram](https://github.com/RobinHellgren/MeFitExperis/blob/main/meFitDB_Model.jpeg)