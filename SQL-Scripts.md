### [`database_schema.sql`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/SQL%20Scripts/database_schema.sql)

Here, we are adjusting the data types in each table to the correct type. This is crucial to do as we need the correct data types when performing queries. For example, using aggregation functions.

We then added a new column to the `dim_products` table called `weight_class`. This is used to classify each weight into respective catagories. For example:
- If "weight" is less than 2kg, it's categorised as 'Light.'
- If "weight" is between 2kg (inclusive) and 40kg (exclusive), it's categorised as 'Mid_Sized.'
- If "weight" is between 40kg (inclusive) and 140kg (exclusive), it's categorised as 'Heavy.'
- If "weight" is 140kg or greater, it's categorised as 'Truck_Required.'

Next, in the `dim_products` table, we renamed the `removed` column to `still_available`. We then updated the values in the `still_available` column to boolean values. If the product is assigned `Still_available` we change it to `True`. And if the product is assigned `Removed`, we change it to `False`.

In the appropriate tables, we assigned primary keys to columns that appear in the `orders_table`. Conversely, we assigned foreign keys to columns in the `orders_table` which correspond to the primary keys. 

### [`querying_the_data.sql`](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/SQL%20Scripts/querying_the_data.sql)

This is a SQL file that contains the queries we were asked to perform. 

- __Task 1__: How many stores does the business have and in which countries?

- __Task 2__: Which locations currently have the most stores?

- __Task 3__: Which months produce the average highest cost of sales typically?

- __Task 4__: How many sales are coming from online?

- __Task 5__: What percentage of sales come through each type of store?

- __Task 6__: Which month in each year produced the highest cost of sales?

- __Task 7__: What is our staff headcount?

- __Task 8__: Which German store type is selling the most?

- __Task 9__: How quickly is the company making sales?