# Welcome to the redshift-monitor wiki!

Create a PostgreSQL RDS instance in Redshift. Choose whatever instance size you’d like: it won’t be very active in terms of WRITE activity, and you’ll likely create a Tableau Data Extract against this dataset from Tableau Desktop anyway…so you can probably go “small”

![](https://cloud.githubusercontent.com/assets/4821360/19211707/592eec5a-8d75-11e6-970c-1067eca90bfb.png)

Connect to the database with psql or tool like pgadmin3 / pgadmin4. Create a new database named **redshift-data**:

![](https://cloud.githubusercontent.com/assets/4821360/19211708/592f55fa-8d75-11e6-8616-bdf4b84fd8d4.png) ![](https://cloud.githubusercontent.com/assets/4821360/19211706/592e561e-8d75-11e6-9c03-6550182b311e.png)

Connect to the redshift-database, and execute the **create-table.sql** script:

![](https://cloud.githubusercontent.com/assets/4821360/19211705/592d2654-8d75-11e6-91ea-7fcca4806bb8.png)

