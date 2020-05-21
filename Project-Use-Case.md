## 1.	Business case

This project focuses on transforming an offline electronic store to online store – a process that could also be understood as digitalisation – leveraging technology to automate processes for efficiency and effectiveness.

## 1.2	Description of the business case

This project focuses on bringing an offline store selling electronics products online. The store will provide a wide range of electronics ranging from audio and multimedia, photography, Notebooks, mobile phones, wearables such as smartwatches, fitness trackers, beauty electronics, among others. There is a wide range of assortment covering a wide range of customer needs in the offline stores, and these shall also be available in the online store. Based on the requests of many of the customers, the manager of the company has made the decision to leverage the opportunity by establishing the company’s online presence. A pilot study was conducted to evaluate how the online processes would look like.

## 1.3	Business challenges

The challenges associated with the new project affect both the internal company setting and the external setting. For the latter, several processes are manual, requiring the involvement of employees who sometimes make errors causing a lot of costs in correction and wastage of time. From the external perspective, competition has been growing stronger which has affected the company’s revenues in the offline store. Besides customer numbers have been declining especially since we were unable to find alternatives especially when they are not on display. This has taken a toll on the overall performance and therefore must be addressed. The As-Is situation was developed together with the team to identify tasks required to efficiently run the online store. The high-level view involved three main processes: Order received, process order and ship order. Within each process, there are several subprocesses within which tasks are conducted. A pilot was launched to test the process. However, it came to notice that there are several manual processes involved, hence resulting in time and resources wastage, which ought to be further improved for efficiency.

## 1.3.2 As-Is High-Level Process

Figure 1.1 gives an overview of the overall business process at the top level, indicating where subprocesses occur during each step of the business process. These subprocesses will be outlined in more detail in this chapter.

### Image of AS-IS High level ###

At the moment, the eCommerce process is taking place in a different system and is based on a separate database than the rest of the business processes. This means employees need to log in and out between the systems to process eCommerce orders which is time-consuming and error-prone, making it an inefficient process, including manual tasks.

## 1.3.3 As-Is Subprocess Receive Orders

![As-is process receive order](https://lh3.googleusercontent.com/hVTf9gZdn4DUoH06HVGL9QM6Df6NqV_FvO0OAwl8eNPzIS_7d8hhND-JpVWSa186vStIld6-XV1c6Y1CcpPpmjJDZsx_Fl1jzvdHLSmKlhVdb6FyZYaP3F1kSPy_ycCspX-YL6pZU-mnsgcSbpOtT9XCEiIpYtA9gyBCLAynQtLGLlZs7PegFs83eUmvHjN4ERoSTInOf1xfKT8hao-rU1wyd2Tzi2aK-s7PiuF66OtX9u05LEyPWKqbBFiWLKnUaEZQ9eWHczP-NPIKCq4_ascmyUPOwAVYQIXFx_lR2bFsQRtw03CUAr4lJr0ganID5ZgPkb1PvNBajO2cbD2Jzbbiw_3Rnzc0JKMVG1iOPbbVPlqLqT6VHzFCxC6Gk60UZRQh1QjGjSqdjSZeagnld6xwGNj0kyzDRv2epBZaTMdKcvLNaoSktPw-lsMEzsQPn5TrV8qqydSAsx_TqTpCd0jq6y7wL6oX4Ijf9rvwMV_TeNL33DAgN69KGsOHi5qvJ9Amsj4Tue4tpDtYcEu0VibqX7CspJ6TZiJw4NOf0RZTGzP8qdrqiQx8OiJpn_B7ViQwgxAkILePyZ-V7VShmqLyOgnx-rAIH2i6FEl1IOoYBa8TiafF46JpUMHTwSpHvj9qXtlJUb97sld75BQXNGsSDMOg19Tv9XWSLhvsc6dBrQL_Zi2cV1l7RCnNaA=w1998-h1004-no?authuser=0)

When an order is received in the online store, the order details need to be extracted from the eCommerce system and added into the business software. The individual steps for this process are the following, also mapped in figure 1.2.

<ol>
<li>Order details are manually extracted from the eCommerce system. The data includes customer information, product ID & description, payment details and transaction ID.</li>
<li>An employee manually checks the data of the online order matches the business rules, e.g. full address, contact details, products ordered, etc.</li>
<li>Order and customer details are manually entered into the business software.</li>
<li>An order confirmation email is manually sent to the customer.</li> 
<li>If there is an issue with the order or customer details an employee will need to contact the customer to resolve the issue. If an issue cannot be resolved, the employee may have to manually cancel the order</li>
<li>If everything is fine with the order & customer details, it is passed on to the warehouse.
<ol>

![As-Is subprocess Warehouse](https://lh3.googleusercontent.com/zuELD4Udod2z1k5hA_9M0BTaATBt5rghWWn1TpIX_Wk9Xr_g9vkICsxekZI0rtgIla5LM1hWJ16sUSj54eUEb_NYXaKo1ZPkgOmo9Am3SiY1V4JKUH9grp5UVPdsz5X9lFOXA5rr8qDfXWVDrds-Ml_jcEMpuZD5GouUtXMEF_AUvoQ2Lzh0rGaN7Gc1IM4cpoO6PgPcf28BJ3mbG-CSqOKA3hjfLAyTjHYrWFoOBmWINqRgJwVuw8bOYPSDLGx8uygBtOPWrLIa6IeHrr-ap-OGH9swyZ7mjeBVSMjCpaUAgaCy8w3m1-S5ooHOsqqkmNNZ-WdL_VFCer-3Vc8d8qCmoyCyf_JQbVDu6LdznSE04oxM0NHr5QANywtALrSBiMxfMcMHF5LI8sRKFHhVKpjIqSocHg88dKVXvUkZ4Eih2CCEZG7_z63GQdRvchekDP0MdmUGpXqsZVoPhpJvx01KGjYtHnzaJ0VLVrRcFHDxh458zYHpSi0To4bS4GFDFGJBzcmbJHVBGqWZnblYqm3oqunvbvGF7VfsiC7ElHZzs8d40-JPUpNVkc-FCJh_cuRv22EnlknDYiK4Hw2Iq38M168moimP2UcyPT1SkA-BAuzRvP2VQ8YAho4BzBaHA1ZjmeojDSAcnt_gyeZSRIj3z_2o_t_QFpGE-0zCynIxLDmiXAXKzsbn3iDleA=w2216-h984-no?authuser=0)

Once an order has been checked and processed in the business software, it is passed onto the warehouse for processing. Here, employees will have to manually check the order against the picking list, business rules (stock availability, item location, etc.) and create and print a picking list.

<ol>
<li>The warehouse receives the information that an order needs to be processed from an employee from the order processing department.</li>
<li>A warehouse staff member manually checks the order against the picking list criteria, e.g. stock availability, item location etc.</li>
<li>A staff member creates and prints the picking list</li>
<li>If products are in stock and available, the order is picked and packed</li>
<li>If not, all items are in stock and available a partial delivery needs to be made, and all available items picked & packed. The missing items need to be noted in the system and sent in another delivery once available and back in stock.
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


![As-Is subprocess shipping](https://lh3.googleusercontent.com/EEM8nWK4EKoBiaMz6hgrq1Cc0wUSPYp7XgJQsDeqXi2-6aIJafww9k-32DGzM6J9tQ4hG3nZhHR9gp-yH2PLCwseOB_eUHz9cbwp-OUzcoWL4Jw42TYZhe5S1ygNsc6xRWcSZi_wqLwBD6vB0xY3GVAR3np6r0xJ83m894RsZk7RYf6UzNMWBJ9lE1Igq9ekNEWjkApz_dOueNlWK2lRKaaHRSzmLAnUS8YGo4i8RkI6eEvH_hAY33jlzt-foNkOGdzEUqXU87A29YPsPkm4b-K_2KWLLvCb9ThCPrHoFG4OvT4tVcYXbaSnNhNuetIjcINWH7S1OegZFFDYx9mTiIpPWmkppWMxfYW9GisTTDtxLscyEqwxGfCMu45LxMnFZCplrmJ0aFPcnfxgneNevNP8giwrCwygKWdLrolm0QXqfcXr5fOutl92TGfH5Mn4yQ0WBF0t59H-MznsvDimMUiJEvaGd3fTTL_r7-RsRhMY6qobXgY6aJ8pNHrBPH8eS3lKKbAZVaimfVkbvRXXvQttR36MB3mmkc0mme6Dl6Dqefp86wXryPnC2HdY6TtPDKx7snzcSxUHkM0-1jU-gnh1rG082hZixKf0q-BH2TINNPpk3ici0BXIyPdnqRHDxbE6VH2EKYdseM1IC1rMnXSauOps8mZgy28mhTGxt4rFE-Ar_Dp0yepiPnJgGg=w1788-h1284-no?authuser=0)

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