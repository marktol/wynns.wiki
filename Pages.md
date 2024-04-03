**Header**

All pages have the same header at the top.
Header has a logo, links to Catalog and Contact pages, search bar (search all products by vendor code (артикул) and name), and a cart icon that redirects user to the Cart page.

## Home
route: `/`

Contains shop and products description.
Has a button to go to the Catalog page.

## Catalog
route: `/products`

Shows product categories first. After clicking on a category, the list of products from this category is opened.
The list of products can be filtered by vendor code (артикул) and name.

## Product view
route: `/products/{productId}`

Shows the product image, name, description, and availability.
The product can be added to the cart.

## Cart
route: `/cart`

Contains all products added to the cart.
It is possible to make an order from this page.
There is a form with these customer fields: email address, name, surname, phone number, city, Nova Post office.
After order is made, the email is sent to Sania and Alyona containing the details of the order.

## Contact
route: `/contact`

Contains contacts: phone number, email address.
There is also a possibility to request a call. A customer needs to fill out the form: phone number and name. After that the email is sent to Sania and Alyona with the request details.

## Login
route: `/authentication`

This page is not exposed to the customer as they can't login. There is only one admin account for Sania and Alyona.
Page contains a form with two fields: username and password and a Login button.

## Admin
route: `/admin`
**_Accessible only by an authorised user._**

The list of products with possibility to add/edit/remove any of them.

## Product edit
route: `/product/{productId}/edit`
**_Accessible only by an authorised user._**

The product form allowing to add or edit the product.