## To-Be process

Based on the scenarios from the pilot online store, VRJ Solutions has decided to optimise the processes and to digitalise processes that were previously manual. In the To-be process, all processes will be automated right from receiving orders, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be integrated to departments such as the warehouse, ERP system, CRM systems, and other key partners such as the logistics providers. From a broader perspective, there are three main processes, order, processing orders and shipping with each process having several sub-processes.

![To-Be overall process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/BPM_Overall%20Process.png?raw=true)

The top-level model presents a scenario in which 
<ul>
<li>Order is received into the system. This will include the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.</li>
<li>Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.</li>
</ul>

### 2.2.2To-be Sub-process Receiving orders

This process allows us to synchronise orders from the online store system and automatically placing them into the software (ERP/CRM etc.). If required, orders can be pulled on a timed or scheduled basis e.g. every 15 minutes:` 

![To-be Receive Order](https://lh3.googleusercontent.com/mXkQPiF5Wr0jZYg3ifqbtq2A0Bep_8X5HNWRZ38bS_9OGQD8wwUgB3sSFon9zJNa8mxNAixDSx6PVUqjdCElfFjUiqwTJcMb_tvdLeOcRlVMC2IMiITMkXqTvy66QsqwIjGfuGGlaAmD320j9QMJaernCZvfhRJQj-BL0tjHxQIkRX6tJsbVDi0lK5-eaXqbweeR_F8jq3ILpN5yHIZpcSN2cyi-6aqubb37ZrgGB-rgJTNrzVhEX8GDrryImO_ydpkR3BxX00M1hncLblOaFaBXsL7jN4aQJ4VhvLHY12mzJrrNZQBr1F0tdcg5mEt-FlPo3OoJErvhBK3Eh_lD3N2SJU7eCnGfF5_rKLrVYKS6YEjN7ytSZVU-fFnkDWKGk884VBdF0YO9TYWdPsjcF6ldZkbvyKGmW9BZ_Q4fcBZF8SDSsi5AmVxBYDqpU1NuumF0QMOLNxgrKQiIlFXZAdzqgsgZl1iP52WHZof62-Yb4PFC8yHvCI-qxkQ7RmnHOWAYLBb3KieJbg26eJr0nUyqQu6om7Pwo44tK-ttjgC8xgy5hLpGKda3XF0C1tj7c3I86lOnr5EvXf_f6s_lTxbPT-Rysj4pCaqPeNjfvtzh5sTOvmZ0sRdIzlkke4UUQ22sscItQGO1P7O0h8RmxLr20K-qRabDuspKvoxlCpjiN84bH8QuBysMW6GBVw=w2134-h694-no?authuser=0)


Check integrity - calls the data bank 

![Check Integrity](https://lh3.googleusercontent.com/ZIlLxN6fqHY0azi8up7r8f8HjMCFPGPRe_-SvJ1s35pfZ9LC4777N347uRRi0YSi69TMOVfrOJHTHW7kLbtg9VJTMqErFD69HDqz_KDTZVNwxNaCZ-aQZQv9AxM81KBIe45iom32EJnpyOTha96sVJWhWUaEFwVUkn8kdcmGUvGTjXRXH2-R7Gvjdo-arisnGtcNLJziqMa4QKvtCHtsPb6ByKx8Lrg4BHm8wneQoQKodhbd3dHTZFysAR8qUrOnIh0Yi5mFVGfyV1TLdlrnVQryK1UDnS4Gd7_yTKIvru_tQUmtt4pCvDxn91E4RoPIsZhgmeBKLp-Uszh49Kj7hNWvixN8rn5npp40sdoVNiKrwd5RaDE-zznHQmwIG56VkmR64fxBxbQth_mfRvfljN77SlINsbc1fVXa2VzekGqJ5pmA60vTD74rx7QBaT3__jJvTEqD6474xqxVrKQEgGODoDZtQE_7EJmwK7mOSDY6PH4_OSRJE68ErpULpUC205ozmwIKNIFnjndvSW_7VSzKuoqawV-vg9bsU5GtDShH2RjjZJN9rXc0XZFy76MbHzw9oDK7r8Q11yxY9lrQ2q0crbLg-paMV0DezlPjELtf-rZnXkaMYGKzaDGMEeYNta6-4cRLv2NAGlk4jFvh4zYVUjUdElt-6siyrGtkeR5qsPqCv8ncO6PdSkJhvQ=w3324-h904-no?authuser=0) 

gateway -


enter order information - service task 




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