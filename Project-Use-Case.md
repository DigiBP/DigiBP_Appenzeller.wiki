**## 1.	Business case**

`This project focuses on transforming an offline electronic store to online store – a process that could also be understood as digitalisation – leveraging technology to automate processes for efficiency and effectiveness.`

**## 1.2	Description of the business case**

`This project focuses on bringing an offline store selling electronics products online. The store will provide a wide range of electronics ranging from audio and multimedia, photography, Notebooks, mobile phones, wearables such as smartwatches, fitness trackers, beauty electronics, among others. There is a wide range of assortment covering a wide range of customer needs in the offline stores, and these shall also be available in the online store. Based on the requests of many of the customers, the manager of the company has made the decision to leverage the opportunity by establishing the company’s online presence. A pilot study was conducted to evaluate how the online processes would look like. `

**## 1.3	Business challenges**

`The challenges associated with the new project affect both the internal company setting and the external setting. For the latter, several processes are manual, requiring the involvement of employees who sometimes make errors causing a lot of costs in correction and wastage of time. From the external perspective, competition has been growing stronger which has affected the company’s revenues in the offline store. Besides customer numbers have been declining especially since we were unable to find alternatives especially when they are not on display. This has taken a toll on the overall performance and therefore must be addressed. The As-Is situation was developed together with the team to identify tasks required to efficiently run the online store. The high-level view involved three major processes: Order received, process order and ship order. Within each process, there are several subprocesses within which tasks are conducted. A pilot was launched to test the process, however, it came to notice that there are several manual processes involved, hence resulting in time and resources wastage, which ought to be further improved for efficiency.`

**## 1.3.2	As-Is High-Level Process**

`Figure 1.1 gives an overview of the overall business process at the top level, indicating where subprocesses occur during each step of the business process. These subprocesses will be outlined in more detail in this chapter.`

### Image of AS-IS High level ###

`At the moment, the eCommerce process is taking place in a different system and is based on a separate database than the rest of the business processes. This means employees need to log in and out between the systems in order to process eCommerce orders which is time-consuming and error-prone making it an inefficient process, including manual tasks.` 

## 1.3.3 As-Is Subprocess Receive Orders

![As Is process Receive Orders](https://am3pap006files.storage.live.com/y4poAjZ0X7AfRXPMm3RTTqEG5Khs3gshdRR_G0_ptfwNhPAdz3pxmouRaaENulyJRp7qh7yKhYib_QIHXkO4BFqXfjgdMTA0qBW-lcuvekPcu2ZKtHmL_6puSmuqA7GmztZGZOg1aaGCvgXmGcAv27LmesFY-EKzN4jEu_Cbv6OHDLsVZuCiXXQ_LcbDUjso_mnHLL0wPD6CUSBYhsQL8Yhr9F4kcSw13uiekQ3Sb715ro/AS-IS%20process%20Receive%20Order.png?psid=1&width=1998&height=1004)

`When an order is received in the online store the order details need to be extracted from the eCommerce system and added into the business software. The individual steps for this process are the following, also mapped in figure 1.2.`

<ol>
<li>Order details are manually extracted from the eCommerce system. The data includes customer information, product ID & description, payment details and transaction ID.</li>
<li>An employee manually checks the data of the online order matches the business rules e.g. full address, contact details, products ordered, etc.</li>
<li>Order and customer details are manually entered into the business software.</li>
<li>An order confirmation email is manually sent to the customer.</li> 
<li>If there is an issue with the order or customer details an employee will need to contact the customer to resolve the issue. If an issue cannot be resolved, the employee may have to manually cancel the order</li>
<li>If everything is fine with the order & customer details, it is passed on to the warehouse.
<ol>

### *Image AS- Subprocess*

`Once an order has been checked and processed in the business software, it is passed onto the warehouse for processing. Here, employees will have to manually check the order against the picking list business rules (stock availability, item location etc.) and create and print a picking list.`

<ol>
<li>The warehouse receives the information that an order needs to be processed from an employee from the order processing department.</li>
<li>A warehouse staff member manually checks the order against the picking list criteria e.g. stock availability, item location etc.</li>
<li>A staff member creates and prints the picking list</li>
<li>If products are in stock and available, the order is picked and packed</li>
<li>If not, all items are in stock and available a partial delivery needs to be made and all available items picked & packed. The missing items need to be noted in the system and sent in another delivery once available and back in stock.
<li>The order is now ready to be passed on to fulfilment.</li>
</ol>


## 1.3.5 As-Is Subprocess Shipping
<ol>
<li>Staff member from the fulfilment team needs to enter data such as package weight, size and destination into the courier provider system</li>
<li>Shipping labels and delivery notes are manually printed</li>
<li>An employee updates the business software with the tracking numbers</li>
<li>The order is handed over to the courier for fulfilment</li>
<li>The customer shipping confirmation email needs to be manually triggered by an employee.</li>
</ol>

### Image As-Is Subprocess Shipping

## To-Be process model

`Based on the scenarios from the pilot online store, the following conclusions have been made to optimise and digitalise processes that were previously manual.`

### 2.1	Description 

`In the To-be process, all processes will be automated right from receiving order, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be integrated to departments such as the warehouse, ERP system, CRM systems, and other key partners such as the logistics providers. From a broader perspective, there are three main processes, order, processing orders and shipping with each process having several sub-processes.`

### Top Level to be diagram

......


`The top-level model presents a scenario in which 
•	Order is received into the system. This will include the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.
•	Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.`

### **2.2.2	To-be Sub-process Receiving orders**

`This process allows us to synchronise orders from the online store system and automatically placing them into the software (ERP/CRM etc.). If required, orders can be pulled on a timed or scheduled basis e.g. every 15 minutes:` 
`•	Order is received into the system. This will include the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.
•	Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.`



Image......


`•	Sales order received from the online system including customer information, description and ID of product ordered, payment details and transaction ID
•	Sales order data is automatically checked for a correlation with the business rules e.g. full address, invalid characters etc.
•	Order and customer details are then automatically placed into the software
•	An email is then automatically sent to the customer confirming their order placement
•	If relevant information is missing the customer may need to be contacted to resolve the issue
•	If the issue can’t be resolved an order cancellation notification is issued
•	Any customer contact details obtained are automatically entered into the database for re-marketing purposes
•	Order is then passed to the warehouse for processing`

`Within this process, there are some other elements that included to make the process smooth. These include:
•	Automating payment reconciliation processes
•	Automate sales report creation and distribution via email
•	Integrate email marketing software for re-marketing to the customer
•	Synchronization of orders taken by telephone/offline methods to your eCommerce system`


### **2.2.3	To-be Sub-process Processing Orders in the Warehouse**

`Using smart POS systems, we will integrate the existing warehouse system to process orders for the online store. This will allow us to have a greater overview of the stock so that we can fulfil customer orders. Therefore, under this subprocess, an order integrity process is conducted, and the sales order is automatically passed on to the warehouse for processing.`


... Image to be process warehouse.....

`In the process: 
•	The warehouse receives notification of an order to be processed
•	Order is automatically checked against pick list criteria e.g. stock availability, item location in warehouse etc.
•	The picklist is automatically created and printed
•	Depending on your business rules, if multiple items are included in the sales order, and not all products are in stock, orders can be part shipped as they become available. In this instance a notification will be automatically sent to the customer
•	If products are in stock and available, the order is picked and packed• Order is now ready for the shipping process.`

`To make this subprocess efficient, we have added intelligent systems to automate the 
•	stock level with enabled notifications
•	creation and distribution of purchase order requisitions when an order depletes stock levels below agreed thresholds, 
•	creation and distribution of stock reports
•	Stock receipt notifications (email/SMS)
•	Inventory re-order point notifications (email/SMS)
•	Low stock notifications (email/SMS)`


### 2.2.4	To-be Sub-process Shipping Products

`By this stage, the product has been picked up and is ready to be placed with a courier company for fulfilment.`

Image ---- 

`Under this process the following tasks are done automatically:` 
`•	Package data, such as weight, size and destination, is entered into the shipping-provider’s system
•	Shipping labels and delivery notes are automatically printed
•	Shipping confirmation notification sent to customer
•	Business software updated with tracking numbers
•	Proof of delivery synchronised with your business software`