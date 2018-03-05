## Introduction
The project is simple billing software. The orders can have 3 states (ACCEPTED, DELIVERING, CLOSED). When the process of billing is started, it collects all closed and unbilled customer's orders and create the invoice. 

For the purpose of example, on the application start-up are two customers and seven orders created. 


## API

### Invoices
Invoices related methods:
* GET `/invoices/{invoiceId}`
  * get the invoice with invoicing items
* GET `/invoices`
  * return paginated list of invoices
  * query params: page, size (required)
* POST `/customers/{customerId}/invoices` 
  * create new invoice for the customer
  * the invoice is empty, if the customer doesn't have delivered orders
* PUT `/invoices/{invoiceId}`
  * update/recalculate the invoice (because already billed orders could change)
  * count of billed orders remains the same

### Customers
Customers related methods:
* GET `/customers/{customerId}`
  * get the customer
* GET `/customers`
  * return paginated list of customers
  * query params: page, size (required)
* POST `/customers`
  * create new customer
  * entity structure:
```
{
    "companyName": "ABC company s.r.o.",
    "discountCoefficient": 0.15,
    "address": {
        "town": "Praha",
        "street": "Libínská"
    }
}
```
* PUT `/customers/{customerId}`
  * update the customer 
* DELETE `/customers/{customerId}`
  * delete the customer 

### Orders
* GET `/orders/{orderId}`
  * get the order
* GET `/orders`
  * return paginated list of orders
  * query params: page, size (required)
* GET `/customers/{customerId}/orders`
  * return paginated list of all customer's orders
  * query params: page, size (required)
* POST `/orders`
  * create new order
  * entity structure:
```
{
    "townFrom": "Praha",
    "townTo": "Brno",
    "customer": {
        "id": 1
    },
    "product": "EXTREME",
    "townFrom": "Praha",
    "pickup": "2018-03-04",
    "delivery": "2018-03-05",
    "price": 100.5,
    "insurance": 400.10,
    "state": "ACCEPTED"
}
```
* PUT `/orders/{orderId}`
  * update the order
* DELETE `/orders/{orderId}`
  * delete the order
