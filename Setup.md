# Welcome to the redshift-monitor wiki!


1. Create a PostgreSQL RDS instance in Redshift. Choose whatever instance size you’d like: it won’t be very active in terms of WRITE activity, and you’ll likely create a Tableau Data Extract against this dataset from Tableau Desktop anyway…so you can probably go “small”

![](http://imgur.com/0WxdlYg)


2. Connect to the database with psql or tool like pgadmin3 / pgadmin4. Create a new database named **redshift-data**:

![](http://imgur.com/DvYdH9F)![](http://imgur.com/GsmOMSs)

3. Connect to the redshift-database, and execute the **create-table.sql** script:

![](http://imgur.com/8oRIhKW)![](http://imgur.com/1RlZqO7)

