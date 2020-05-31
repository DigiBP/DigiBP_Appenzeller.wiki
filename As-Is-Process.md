# As-Is Process Description

## 1.3.2 As-Is Top-Level Process

The top-level of the As-Is model gives an overview of the overall business process. At the top-level, there are three main processes; receive order, process order in warehouse and ship order. Each process has a subprocess that will be outlined in this chapter.

**The top-level model**

![AS-IS Top level model](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Top_Level.png?raw=true)


## 1.3.3 As-Is Subprocess Receive Orders
Processes at VRJ solutions begin with the task <Receive Orders>.

![As-Is Process Receive Order](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_ReceiveOrders.png?raw=true)

When an order is received in the eCommerce store, the order details need to be extracted from the eCommerce system and added into the business software. The individual steps for this process are the following, also mapped in the figure below.


<ol>
<li>Order details are manually extracted from the eCommerce system. The data includes customer information, product ID & description, payment details and transaction ID.</li>
<li>An employee manually checks the data of the online order matches the business rules, e.g. full address, contact details, products ordered, etc.</li>
<li>Order and customer details are manually entered into the business software.</li>
<li>An order confirmation email is manually sent to the customer.</li> 
<li>If there is an issue with the order or customer details an employee will need to contact the customer to resolve the issue. If an issue cannot be resolved, the employee may have to manually cancel the order</li>
<li>If everything is fine with the order & customer details, it is passed on to the warehouse.
<ol>


## As-Is subprocess Warehouse

![As-Is Fulfilment process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_Fulfilment.png?raw=true)

Once an order has been checked and processed in the business software, it is passed onto the warehouse for processing. Here, employees will have to manually check the order against the picking-list, business rules (stock availability, item location, etc.) and create and print a picking list.

<ol>
<li>The warehouse receives the information that an order needs to be processed from an employee from the order processing department.</li>
<li>A warehouse staff member manually checks the order against the picking list criteria, e.g. stock availability, item location etc.</li>
<li>A staff member creates and prints the picking list</li>
<li>If products are in stock and available, the order is picked and packed</li>
<li>If not, all items are in stock and available a partial delivery needs to be made, and all available items picked & packed. The missing items need to be noted in the system and sent in another delivery once available and back in stock.
<li>The order is now ready to be passed on to fulfilment.</li>
</ol>

## As-Is Subprocess Shipping

<ol>
<li>Staff member from the fulfilment team needs to enter data such as package weight, size and destination into the courier provider system</li>
<li>Shipping labels and delivery notes are manually printed</li>
<li>An employee updates the business software with the tracking numbers</li>
<li>The order is handed over to the courier for fulfilment</li>
<li>The customer shipping confirmation email needs to be manually triggered by an employee.</li>
</ol>

**Illustration of the shipping process**

![As-Is shipping process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ASIS_Subprocess_Shipping.png?raw=true)

