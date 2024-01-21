TODO:
- setting up the environment
- creating and connecting to the database
- how to run the code for ETL

placeholder

First of all, please download `database_utils.py`, `data_extractor.py`, `data_cleaning.py` and `database_schema`.

It is important that you have the following python packages installed in your current environment: `yaml`, `SQLAlchemy`, `requests`, `validators`, `pandas`, `tabula`, `boto3` and `re`.

Also, please make sure you have a credentials file, which should be a YAML file.

Now, go into the `database_utils.py` file and change the credentials in the method `upload_to_db` to the database you wish to upload the files into (you will need to create a database on postgres beforehand, as this is what you will be connected to). Here is what I am talking about:

```
DATABASE_TYPE = 'postgresql'
DBAPI = 'psycopg2'
HOST = 'localhost'
USER = 'postgres'
PASSWORD = '<password>'
DATABASE = 'sales_data'
PORT = 5432
```

In a seperate file, please use the following to upload the tables to the database, like this: 

```
import data_cleaning 
import database_utils

dc = data_cleaning.DataCleaning()
du = database_utils.DatabaseConnector(<credentials YAML file>)

df = dc.<cleaning function here>()

du.upload_to_db(df, <table name>)
```

Where you replace `<credentials YAML file>`, `<cleaning function here>`, and `<table name>`. 

When you have used the correct methods to clean the data and uploaded it to your database, you may run the `database_schema.sql` file to apply the correct schema to the database. 

You will now be able to successfully query the data in your database.
