<details open>
  <summary><h2>Heimdall Heroku Database Maintenances</h2></summary>
Heimdall is hosted in Heroku, there are two instances, one for staging, and another for production. Both instances use the Heroku Postgres add-on where Heimdall Server stores its contents. If there is a need to do any database maintenances, it can be accomplished locally using the appropriate Heroku Postgres credentials.

### Database Exceeds Size Limit
If Heroku notifies that the database size limit (based on the PLAN being used - we are using essential-0, it has a limit of 1GB storage) is or has been exceeded, follow these procedures to reduce its size.

* [Backup the Database](https://devcenter.heroku.com/articles/heroku-postgres-backups#manual-backups)
* Delete data from the database as needed - [Use pgAdmin4 to Connect to Heimdall Heroku Postgres Instances](#use-pgAdmin4-to-connect-to-heimdall-heroku-postgres-instances) or
* [Reset the Database](#reset-the-database)


>_**NOTES:**_<br>
>PGBackups stores backups in a [compressed binary format](https://www.postgresql.org/docs/current/app-pgdump.html). The backups include commands to recreate indexes instead of storing the indexes themselves.<br>
>The backups are store in Heroku Datastores for the database. The mitre-heimdall datastore is located [here](https://data.heroku.com/datastores/f740da1d-4f71-4d51-b92e-2699c8ed8ba7#durability)<br>
>_Reset Database_ - resets the database to its originally-provisioned state, deleting all data inside it. This action may require that the session table be created manually, see [How to Create the `session` Table](#how-to-create-the-session-table)


### How to get Heimdall Heroku Postgres Credentials
Credentials for Heroku-Postgres can be retrieved as follows:
* From the [Heroku Hosting Site](#get-heroku-postgres-credentials-from-hosting-site)
* Using the [Heroku CLI](#get-heroku-postgres-credentials-from-heroku-cli)

#### Get Heroku-Postgres Credentials from Hosting Site 
Connect to the Heroku hosting site, [navigate to the appropriate project](https://dashboard.heroku.com/teams/mitre-saf/apps), select the appropriate deployed instance (e.g., staging or prod), on the provided dashboard select (click) on the Heroku-Postgres link (
![image](https://github.com/user-attachments/assets/ec6454c7-ab64-4656-a87c-2e00fb8b0409)) to open the Datastore dashboard.
On the Datastore dashboard select the settings link and click on the View Credentials button 

![image](https://github.com/user-attachments/assets/fa291deb-2d9d-45ac-b01e-1a33d11c3755)

The provided values from the following fields are used to establish a connection to the database: `Host`, `Database`, `User`, `Port`, `Password`

See [Use pgAdmin4 to Connect to Heimdall Heroku Postgres Instances](#use-pgAdmin4-to-connect-to-heimdall-heroku-postgres-instances) for establishing a connection to the database.

#### Get Heroku-Postgres Credentials from Heroku CLI
To retrieve the database credentials we need to install [The Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) and [Connect to Heroku via Heroku CLI](connect-to-heroku-via-heroku-cli).

Next use the Heroku CLI to retrieve the connection information for a hosting Heroku-Postgres database.

To get the credential for the `mitre-heimdall` staging instance use:
  `heroku pg:credentials:url DATABASE -a mitre-heimdall-staging`

To get the credential for the `mitre-staging` production instance use:
  `heroku pg:credentials:url DATABASE -a mitre-heimdall`

See [Connecting to Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres) for additional information

### Connect to Heroku via Heroku CLI
If operating within a restrictive network environment an organization chain certificate may be needed.
After obtaining the necessary certificate create an environment variable called NODE_EXTRA_CA_CERTS and set it to point to the certificate

Test the connection by using the CLI: `heroku login`

For additional information see [Quick Start: Heroku Connect CLI](https://devcenter.heroku.com/articles/quick-start-heroku-connect-cli)

### Reset the Database
Connect to the Heroku hosting site, [navigate to the appropriate project](https://dashboard.heroku.com/teams/mitre-saf/apps), select the appropriate deployed instance (e.g., staging or prod), on the provided dashboard select (click) on the Heroku-Postgres link (
![image](https://github.com/user-attachments/assets/ec6454c7-ab64-4656-a87c-2e00fb8b0409)) to open the Datastore dashboard.
On the Datastore dashboard select the settings link and click on the Reset Database button.
![image](https://github.com/user-attachments/assets/60a8a43f-e830-431a-999d-fc7fe98b7b9e)

### How to Create the `session` Table
To manually create the `session` table connect to the database using [pgAdmin4](#use-pgAdmin4-to-connect-to-heimdall-heroku-postgres-instances) open a `Query Tool` panel and invoke this `SQL` command:

`CREATE TABLE public."session"(
  sid character varying(255) NOT NULL,
  sess json NOT NULL,
  expire timestamp with time zone NOT NULL,
  CONSTRAINT session_pkey PRIMARY KEY(sid)
);`

***
### Use pgAdmin4 to Connect to Heimdall Heroku Postgres Instances 
The pgAdmin4 from PostgreSQL Tools can be use to establish a connection to the Heimdall Heroku Database. Use the output of the `heroku pg:credentials:url` CLI command to obtain the necessary information to add a server to pgAdmin4.

Follow the instruction below to setup a connection to a Heroku Postgres.
<div align="center">

![image](https://github.com/user-attachments/assets/4892b550-2800-4dfc-8380-52504861369c)

![image](https://github.com/user-attachments/assets/13f8b673-1329-4d06-a944-146809c159a5)

![image](https://github.com/user-attachments/assets/e4f9cfbb-5bc8-4698-8be3-791ac94ffe10)

![image](https://github.com/user-attachments/assets/b9a1684c-5a35-4655-9d41-95879b89e69f)

</div>
</details>
