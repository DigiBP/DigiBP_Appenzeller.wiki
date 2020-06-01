# As-Is Process Description

## 1.3.2 As-Is Top-Level Process

The top-level of the As-Is model gives an overview of the overall business process. At the top-level, there are three main processes; receive order, process order in warehouse and ship order. Each process has a subprocess that will be outlined in this chapter.

**The top-level model**

![AS-IS Top level model](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Top_Level.png?raw=true)


## 1.3.3 As-Is Subprocess Receive Orders

Processes at VRJ solutions begin with the task <Receive Orders> with a message event after it has entered the system. The employee manually checks order integrity based on the predefined business rules. full address, contact details, products ordered, etc. If the order information is not correct, the employee will first resolve the problem manually. If the issue is correct the employee will enter the order details such as includes customer information, product ID & description, payment details and transaction ID manually into the system then sends a message to the customer to confirm the order receipt. If the issue cannot be resolved, the employee will send an error email to the customer and the process will close. 

**Receive Order Process**

![As-Is Process Receive Order](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_ReceiveOrders.png?raw=true)

Please note that at the moment, the eCommerce process is taking place in a different system and is based on a separate database than the rest of the business processes. This means employees need to log in and out between the systems to process eCommerce orders which is time-consuming and error-prone, making it an inefficient process, including manual tasks.

## As-Is subprocess Warehouse

Once an order has been checked and processed in the business software, it is passed onto the warehouse for further processing. An employee will manually check the order against the picking criteria that is already stored in the database and the defined business rules such as stock availability, item location, etc. The stuff member will then create a picking list.

**Illustration of the fulfilment process**

![As-Is Fulfilment process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_Fulfilment.png?raw=true)

In the next steps, the employee will check whether all products on the picking list are available. If all products on the picking list are available on stock the employee will pack and pick them as represented by the sub-process <pick and pack products> and forwarded to the shipping company. If only part of the ordered items are in stock, there is a possibility to make a partial shipment. The missing items need to be noted in the system and sent in another delivery once available and back in stock. However, if partial shipment is not possible, the order will be handled with exceptions. In the subprocess <Pick and Pack exceptions> will be triggered. The fulfilment process closes after the partial shipment process is completed.

## As-Is Subprocess Shipping

At VRJ Solutions we are currently handling part of the shipping process leveraging the existing shipping infrastructure from the offline store. After a staff member from the fulfilment team has entered the product data such as package weight, size and destination into the courier provider system, another employee from the shipping department will check the best possible route to transform the items to the customers and then inform the shipping company to come and collect the products. 

**Illustration of the shipping process**

![As-Is shipping process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_Shipping.png?raw=true)

At the company, an employee will print and label, and delivery note to put on the product. An employee updates the business software with the tracking numbers. The order is handed over to the courier for fulfilment. The customer shipping confirmation email will be manually triggered by an employee to close the process.
