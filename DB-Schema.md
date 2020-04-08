# Users

KEY        | TYPE
-----------|---------------
name       | string
email      | string
password   | string
country    | string
street     | string
post_code  | string
city       | string
county     | string


# Products

KEY         | TYPE
------------|---------------
name        | string
img_url     | string
price       | number
size        | string, enum: [`S`, `M`, `L`, `XL`]
description | string
category    | string

# Purchases

KEY         | TYPE
------------|---------------
user        | ref: `User`
detail      | [{product: Product, quantity: number, price: number}]
created_at  | Date
