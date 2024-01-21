### About

This class can be found in the [`data_cleaning.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_cleaning.py) script.

We introduce the `DataCleaning` class, which contains methods to clean the data we have extracted from the various sources. We initilaise the `DataExtractor` class from before since we will be using this a lot.

### `clean_user_data`, `clean_card_data`, `clean_store_data`, `clean_products_data`, `clean_orders_data`, `clean_date_time_data`

I have clumped all these together since they all serve the same purpose. That is to clean the extracted data for corrupted data and erronous inputs. For the specific documentation for each method, please consult the docstrings in the [`data_cleaning.py`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/ETL%20Scripts/data_cleaning.py) file.

### `convert_product_weights(product_data)`

This method takes in the `product_data` `dataframe` and converts all values in the `weight` column to kilograms. Some cleaning is done to remove the corrupted data. A `dataframe` is returned with the correct format for the `weights`.

_Example:_

Let me go through three examples, where we start off with 'kg', 'g' and 'ml':

- '10kg' will become '10'
- '343g' will become '0.343'
- '842ml' will become '0.842'
