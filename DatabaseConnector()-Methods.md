This class can be found in the [`database_utils.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/database_utils.py) script.

The main purpose of this class is introduce 3 methods that reads credentials, initialises an engine to connect to an RDS database, and to upload cleaned data to a local PostgreSQL database. We will discuss each method below.

### `read_db_creds(file_path)`:

We give this method the filepath of the credential file, we verify the credentials to check if they are in the correct format, correct file type and if the filepath is correct. We then extract the credential from this file and place them into a dictionary.

_Example:_ 

Suppose we had a YAML file with the following filepath `db_creds.yaml` which contains the following information: 

```
RDS_HOST: hostname
RDS_PASSWORD: password
RDS_USER: user
RDS_DATABASE: postgres
RDS_PORT: 5432
```
the method `read_db_creds('db_creds.yaml')` will return:

```
{
 'RDS_HOST' : 'hostname'
 'RDS_PASSWORD' : 'password'
 'RDS_USER' : 'user'
 'RDS_DATABASE' : 'postgres'
 'RDS_PORT' : '5432'
}
```

---

### `init_db_engine`: 

We use the dictionary of credentials from `read_db_creds` to initialise an engine that will be used to connect to the RDS database.

_Example:_

To initialise the engine with the correct credentials, we simply write:

```
creds = read_db_creds('db_creds.yaml')
engine = init_db_engine(creds)
```

---

### `upload_cleaned_data(cleaned_dataframe, table_name)`: 

We supply this method with the cleaned dataframe and the desired table name. It connnects to a local PostgreSQL server and uploads the table to the correct database.

_Example:_

Suppose we had the table cleaned dataframe `cleaned_data` and we want to create a new table in postgres called `'dim_cleaned_data'`, we simply use:

```
upload_cleaned_data(cleaned_data, 'dim_cleaned_data')
```
