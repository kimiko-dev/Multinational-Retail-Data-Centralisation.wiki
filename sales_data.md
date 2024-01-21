### Relational Database Diagram

Below, you will find a diagram which encapsulates the sales_data databases star schema:

![Sales_Data_Database_Diagram.png](https://github.com/kimiko-dev/Multinational-Retail-Data-Centralisation/blob/master/Diagrams/Sales_Data_Database_Diagram.png?raw=true)

### The Data

Let us describe the data in the tables:

#### orders_table

| **The Data**     | **Description**                                     |
|------------------|-----------------------------------------------------|
| date_uuid        | The UUID connected to the date and time of purchase |
| user_uuid        | The UUID connected to the user who placed the order |
| card_number      | The card number connected to the order              |
| store_code       | The code of the store that the order was placed at  |
| product_code     | The code of the product which was purchased         |
| product_quantity | The quantity of product that was purchased          |

---

#### dim_date_times

| **The Data** | **Description**                                     |
|--------------|-----------------------------------------------------|
| timestamp    | The time that the order was placed                  |
| month        | The month that the order was placed                 |
| year         | The year that the order was placed                  |
| day          | The day that the order was placed                   |
| time_period  | The time of day the order was placed                |
| date_uuid    | The UUID connected to the date and time of purchase |

---

#### dim_card_details

| **The Data**           | **Description**                    |
|------------------------|------------------------------------|
| card_number            | The card number                    |
| expiry_date            | The date the card expires          |
| card_provider          | The bank that provides the card    |
| date_payment_confirmed | The date the payment was confirmed |

---

#### dim_store_details

| **The Data**  | **Description**                          |
|---------------|------------------------------------------|
| address       | The address of the store                 |
| longitude     | The longitude of the store               |
| store_code    | The code of the store                    |
| staff_numbers | The number of staff working at the store |
| opening_date  | The date the store opened                |
| store_type    | The type of store                        |
| latitude      | The latitude of the store                |
| country_code  | The country code of where the store is   |
| continent     | The continent the store is located in    |

---

#### dim_users

| **The Data**  | **Description**                          |
|---------------|------------------------------------------|
| first_name    | The first name of the user               |
| last_name     | The last name of the user                |
| date_of_birth | The users date of birth                  |
| company       | The company the user works for           |
| email_address | The users email address                  |
| address       | The users physical address               |
| country       | The country the user is from             |
| country_code  | The code of the country the user is from |
| phone_number  | The users phone number                   |
| join_date     | The date the user joined                 |
| user_uuid     | The UUID assosiated with the user        |

---

#### dim_products

| **The Data**    | **Description**                              |
|-----------------|----------------------------------------------|
| product_name    | The name of the product                      |
| product_price   | The price of the product                     |
| weight          | The weight of the product                    |
| category        | The category of the product                  |
| EAN             | The EAN of the product                       |
| date_added      | The date the item was first stocked          |
| uuid            | The UUID of the product                      |
| still available | Indicates if the product is available or not |
| product_code    | The code assigned to the product             |
| weight_class    | The classification of weight                 |
