# Users

KEY        | TYPE          | REQUIRED
-----------|---------------| ---
name       | string | yes
email      | string | yes
password   | string | yes
country    | string
street     | string
post_code  | string
city       | string
county     | string


# Products

KEY         | TYPE           | REQUIRED
------------|--------------- | ----
name        | string | yes
img_url     | string | yes
price       | number | yes
size        | string, enum: [`S`, `M`, `L`, `XL`]  | no
description | string | yes
category    | string | yes

# Purchases

KEY         | TYPE           | REQUIRED
------------|--------------- | ---
user        | ref: `User` | yes
detail      | [{product: Product, quantity: number, price: number}] | yes
created_at  | Date | no
