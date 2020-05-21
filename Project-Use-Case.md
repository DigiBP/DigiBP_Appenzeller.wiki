## 1.	Business case

This project focuses on transforming an offline electronic store to online store – a process that could also be understood as digitalisation – leveraging technology to automate processes for efficiency and effectiveness.

## 1.2	Description of the business case

This project focuses on bringing an offline store selling electronics products online. The store will provide a wide range of electronics ranging from audio and multimedia, photography, Notebooks, mobile phones, wearables such as smartwatches, fitness trackers, beauty electronics, among others. There is a wide range of assortment covering a wide range of customer needs in the offline stores, and these shall also be available in the online store. Based on the requests of many of the customers, the manager of the company has made the decision to leverage the opportunity by establishing the company’s online presence. A pilot study was conducted to evaluate how the online processes would look like.

## 1.3	Business challenges

The challenges associated with the new project affect both the internal company setting and the external setting. For the latter, several processes are manual, requiring the involvement of employees who sometimes make errors causing a lot of costs in correction and wastage of time. From the external perspective, competition has been growing stronger which has affected the company’s revenues in the offline store. Besides customer numbers have been declining especially since we were unable to find alternatives especially when they are not on display. This has taken a toll on the overall performance and therefore must be addressed. The As-Is situation was developed together with the team to identify tasks required to efficiently run the online store. The high-level view involved three main processes: Order received, process order and ship order. Within each process, there are several subprocesses within which tasks are conducted. A pilot was launched to test the process. However, it came to notice that there are several manual processes involved, hence resulting in time and resources wastage, which ought to be further improved for efficiency.


## To-Be Process

Based on the scenarios from the pilot online store, VRJ Solutions has decided to optimise the processes and to digitalise processes that were previously manual. In the To-be process, all processes will be automated right from receiving orders, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be integrated to departments such as the warehouse, ERP system, CRM systems, and other key partners such as the logistics providers. From a broader perspective, there are three main processes, order, processing orders and shipping with each process having several sub-processes.

### Top Level to-be diagram

......


The top-level model presents a scenario in which 
<ul>
<li>Order is received into the system. This will include the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.</li>
<li>Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.</li>
</ul>

### 2.2.2To-be Sub-process Receiving orders

This process allows us to synchronise orders from the online store system and automatically placing them into the software (ERP/CRM etc.). If required, orders can be pulled on a timed or scheduled basis e.g. every 15 minutes:` 
<ul>
<li>Order is received into the system. This includes the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.
<li>Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.</li>
</ul>

Image...

<ul>
<li>Sales order received from the online system including customer information, description and ID of product ordered, payment details and transaction ID. </li>
<li>Sales order data is automatically checked for a correlation with the business rules e.g. full address, invalid characters etc.</li>
<li>Order and customer details are then automatically placed into the software</li>
<li> An email is then automatically sent to the customer confirming their order placement</li>
<li> If relevant information is missing the customer may need to be contacted to resolve the issue</li>
<li>If the issue can’t be resolved an order cancellation notification is issued</li>
<li>Any customer contact details obtained are automatically entered into the database for re-marketing purposes</li>
<li>Order is then passed to the warehouse for processing</li>
</ul>

Within this process, some other elements are included to make the process smooth. These include:
<ul>
<li>Automating payment reconciliation processes</li>
<li>Automate sales report creation and distribution via email</li>
<li>Integrate email marketing software for re-marketing to the customer</li>
<li>Synchronization of orders taken by telephone/offline methods to your eCommerce system</li>
</ul>

### 2.2.3 To-be Sub-process Processing Orders in the Warehouse

`Using smart POS systems, we will integrate the existing warehouse system to process orders for the online store. This will allow us to have a greater overview of the stock so that we can fulfil customer orders. Under this subprocess, an order integrity process is conducted, and the sales order is automatically passed on to the warehouse for processing.`


... Image to be process warehouse.....

In the process: 
<li>The warehouse receives a notification of an order to be processed</li>
<li>Order is automatically checked against pick list criteria, e.g. stock availability, item location in warehouse etc.</li>
<li>The picklist is automatically created and printed</li>
<li>Depending on your business rules, if multiple items are included in the sales order, and not all products
are in stock, orders can be part shipped as they become available. In this instance, a notification will be automatically sent to the customer</li>
<li>If products are in stock and available, the order is picked and packed• Order is now ready for the shipping process.</li>
</ul>

To make this subprocess efficient, we have added intelligent systems to automate the 
<ul>
<li>stock level with enabled notifications</li>
<li>creation and distribution of purchase order requisitions when an order depletes stock levels below agreed thresholds,creation and distribution of stock reports</li>
<li>Stock receipt notifications (email/SMS)</li>
<li>Inventory re-order point notifications (email/SMS)</li>
<li>Low stock notifications (email/SMS)</li>
</ul>


### 2.2.4 To-be Sub-process Shipping Products

By this stage, the product has been picked up, and is ready to be placed with a courier company for fulfilment.

Image ---- 

Under this process, the following tasks are done automatically:` 
<ul>
<li>Package data, such as weight, size and destination, is entered into the shipping provider's system</li>
<li>Shipping labels and delivery notes are automatically printed</li>
<li>Shipping confirmation notification sent to the customer</li>
<li>Business software updated with tracking numbers</li>
<li>Proof of delivery synchronised with your business software</li>
</ul>