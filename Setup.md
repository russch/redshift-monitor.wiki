 # Welcome to the redshift-monitor wiki!

## Setup Database

Create a PostgreSQL RDS instance in Redshift. Choose whatever instance size you’d like: it won’t be very active in terms of WRITE activity, and you’ll likely create a Tableau Data Extract against this dataset from Tableau Desktop anyway…so you can probably go “small”

![](https://cloud.githubusercontent.com/assets/4821360/19211707/592eec5a-8d75-11e6-970c-1067eca90bfb.png)

Connect to the database with psql or tool like pgadmin3 / pgadmin4. Create a new database named **redshift-data**:

![](https://cloud.githubusercontent.com/assets/4821360/19211759/d340e39e-8d76-11e6-9af6-527cbea4b25c.png) ![](https://cloud.githubusercontent.com/assets/4821360/19211706/592e561e-8d75-11e6-9c03-6550182b311e.png)

Connect to the **redshift-database**, and execute the **create-table.sql** script:

![](https://cloud.githubusercontent.com/assets/4821360/19211735/63ff7996-8d76-11e6-953c-49072cfb4eb9.png)

Note that this script assigns ownership of the sequence and table to a user who will not exist in your RDBMS. Before running the script, plug in a different user. 

## Modify connection properties for your databases

Open **redshift-monitor.zip** and extract redshiftmonitor.js to your desktop. 

![](https://cloud.githubusercontent.com/assets/4821360/19211792/99b690e6-8d77-11e6-8a24-2b663f571b87.png)

Open **redshiftmonitor.js** with a text and/or code editor and modify the following properties for both the Redshift and PostgreSQL connections: 

* **user**: A valid username with permissions to connect to the server and database
* **database**: The database to connect to. For Redshift, this will be the database which contains tables you wish to check for skew / distribution values. You must include a database name for this value, even if you don’t care about looking at database-specific characteristics. Keep the database property ‘redshift-data’ for pgConfig.
* password: The password for “user”.  Yeah, in plain text. Sorry. We’ll use AWS’s KMS to encrypt this value in a future build. But not yet.
* **Port**: The port your instance listens on
* **Host**: DNS hostname of your instance

![](https://cloud.githubusercontent.com/assets/4821360/19211790/99b28f28-8d77-11e6-92e4-e7e9de9f460c.png)

Optionally, update either the  **showDebug** or **hourToCollectLAstSevenDaysMetrics** properties:

![](https://cloud.githubusercontent.com/assets/4821360/19211791/99b2e220-8d77-11e6-9346-f4e3faed607c.png)


