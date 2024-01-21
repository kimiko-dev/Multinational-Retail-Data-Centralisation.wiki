This class can be found in the [`database_utils.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/database_utils.py) script.

### Methods

1. `read_db_creds(file_path)`: We give this method the filepath of the credential file, we verify the credentials to check if they are in the correct format, correct file type and if the filepath is correct. We then extract the credential from this file and place them into a dictionary.

1. `init_db_engine`: We use the dictionary of credentials from `read_db_creds` to initialise an engine that will be used to connect to the RDS database.

1. `upload_cleaned_data(cleaned_dataframe, table_name)`: We supply this method with the cleaned dataframe and the desired table name. It connnects to a local PostgreSQL server and uploads the table to the correct database.
