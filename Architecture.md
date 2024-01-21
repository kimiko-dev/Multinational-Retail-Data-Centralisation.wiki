### About

In this project, I implemented an ETL (Extract, Transform, Load) pipeline to migrate data from vast sources into one centralised database. I will showcase what happened at each stage, and will provide an architecture diagram of the pipeline.

### Extract

For the user and orders data, I had to first connect to the RDS database using the `init_db_engine` method from the `DatabaseConnector` class in the [`datbase_utils.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/database_utils.py) script. After the connection was established, I simply extracted the data into a pandas dataframe using the `read_rds_table` method from the `DataExtractor` class in the [`data_extractor.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script. 

For the card data, I created the method `retrieve_pdf_data` in the `DataExtractor` class in the [`data_extractor.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script. I made sure that this method took in a link to the pdf, and validated it. If anything was wrong with the link, I made sure to throw an error. To extract the data into a usable dataframe, I used the python module `tabula`.

For the store data, I created a method called `list_number_of_stores` seen in the `DataExtractor` class in the [`data_extractor.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script. This simply told me the number of stores. After this, I made another method called `retrieve_stores_data` again, seen in the `DataExtractor` class in the [`data_extractor.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script. Where I extracted each store, one by one, and inserted them into new rows of a dataframe.

For the product and date time data, I created a method called `extract_from_s3` seen in the `DataExtractor` class in the [`data_extractor.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script. This method connected to an S3 bucket, and extracted the desired data into two separate dataframes.

For a more in depth explanation for what these methods do, please consult their docstrings, or turn to this [Wiki page](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/wiki/DatabaseExtractor-Methods)

### Transform

The data was cleaned in the `DataCleaning` module, found in [`data_cleaning.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_cleaning.py).

Most of the data was the data was transformed by removing corrupt and NULL rows. (please see this [Wiki page](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/wiki/DataCleaning-Methods) for more details.)

However, for the product data table, I transformed the `weight` column into a standard format i.e. into kilograms (but the 'kg' suffix was removed)

### Load

The 6 tables where uploaded to the `sales_data` postgres database in the [`upload_to_database.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/upload_to_database.py) script, using the `upload_to_db` method from the `DatabaseConnector` class, found in [`database_utils.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/database_utils.py). 

### Pipeline Architecture Diagram

Below is an image highlighting the flow of data through the whole ETL process.

![Diagrams/Pipeline_Architecture.png](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/Diagrams/Pipeline_Architecture.png?raw=true)