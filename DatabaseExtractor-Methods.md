### About

This class can be found in the [`data_extractor.py
`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_extractor.py) script.

The `DataExtractor` class introduces methods that serve to extract data that needs to be cleaned from various sources. We initialise this class with an engine using `init_db_engine` from the `DatabaseConnector` class as we will using this to connect to the RDS database. We also initialise it with the headers used to connect to the API we will extract data from.

---

### `list_db_tables` 

This method employs the SQLAlchemy inspector to inspect the RDS database (using the engine from DataConnector). It then retrieves the database table names and returns a list.

_Example:_

Suppose we have an RDS database with the following three tables names `'table_1'`, `'table_2'` and `'table_3'`. Using `list_db_tables()` will return:

```
['table_1', 'table_2', 'table_3']
```

---

### `read_rds_table` 

This method is used to fetch the data from the RDS database table. We use the `read_sql_table` from the `pandas` module, which takes in the `table` name and the connection to the `engine` from the `DatabaseConnector`. It returns a `dataframe` which is used in cleaning.

_Example:_

Consider `'table_2'` from the example above. To get a dataframe containing all the data in that table, we simply use:

```
table_2_df = read_rds_table('table_2')
```

---

### `retrieve_pdf_data`

This method retrieves tabular data from a URL we have provided as an argument. We validate the URL, if it is valid, a `dataframe` is returned with the correct data. If the URL is not valid, an error is thrown and `None` is returned.

_Example:_

Let us use the example URL `'https://people.math.wisc.edu/~nboston/869.pdf'`. Now to use the function, we do: 

```
pdf_url = 'https://people.math.wisc.edu/~nboston/869.pdf'
table_dataframe = retrieve_pdf_data(pdf_url)
```

---

### `list_number_of_stores`

This method simply sends a GET request to the API to obtain the number of stores. The request is returned as a dictionary, so we return the value from the key `number_stores`, which is an integer.

_Example:_

Let us suppose there are 43 stores located on the API. To get the number of stores, we simply use:

```
number_of_stores = list_number_of_stores()
```

Which will give `number_of_stores = 43`

---

### `retrieve_stores_data`

This method uses the `list_number_of_stores` method from before as we need to iterate through each store number and perform a GET request. We then insert each of the stores data into a `dataframe` which is returned after we have obtained all the stores information.

_Example:_

Using the API from before, to get a dataframe with 43 rows, where each row corresponds to a store, we simply use:

```
store_data = retrieve_stores_data
```

---

### `extract_from_s3`

This method uses the `boto3` module to initialise an S3 client. By breaking up the link into each necessary part, we use the parts in `download_file` to download the file we need. Then we find the file type and insert the data into a dataframe according to the file type. `.csv` and `.json` are supported.

_Example:_

Suppose we have the S3 bucket located at `'https://s3.amazonaws.com/dummy-bucket/dummy-file.json'` and we wish to turn 'dummy-file.json' into a dataframe, we simply use the following code:

```
s3_url = 'https://s3.amazonaws.com/dummy-bucket/dummy-file.txt'
dummy_dataframe = extract_from_s3(s3_url)
```