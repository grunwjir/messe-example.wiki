
### Invoices
Invoices related methods:
* GET `/invoices/{invoiceId}`
  * get the invoice with invoicing items
* GET `/invoices?page=0&size=20`
  * return paginated list of invoices
* POST `/customers/{customerId}/invoices` 
  * create new invoice for the customer
  * the invoice is empty, if the customer doesn't have delivered orders
* PUT `/invoices/{invoiceId}`
  * update/recalculate the invoice (because already billed orders could change)
  * count of billed orders remains the same  

