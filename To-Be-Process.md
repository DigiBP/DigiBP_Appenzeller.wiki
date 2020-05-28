## To-Be process

Based on the scenarios from the pilot online store, VRJ Solutions has decided to optimise the processes and to digitalise previously manual processes. In the To-be process, all processes will be automated right from receiving orders, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be integrated into departments such as the warehouse, ERP system, CRM systems, and other key partners such as the logistics providers. From a broader perspective, there are three main processes, order, processing orders and shipping with each process having several sub-processes.

![To-Be overall process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/BPM_Overall%20Process.png?raw=true)

The top-level model presents a scenario in which 
<ul>
<li>Order is received into the system. This will include the customer information, payment details and transaction IDs which are all entered automatically into the software. The customer will receive an automatically generated order confirmation upon sending their order.</li>
<li>Order is forwarded to the warehouse for further processing. An automatic order processed notification is generated and sent to the customer.</li>
</ul>

### 2.2.2To-be Sub-process Receiving orders

The first process is the Receive order process which starts with a catch message in the order handling department after receiving a message notification “Receive Order”. The user task, <Enter order details> is started, and this includes information provided by the customers. The system will check order integrity based on predefined business rules in the decision model. If the order integrity is bad, the process will end and a message task <send bad order response> is created, then a message is sent to close this part of the process. If the order integrity is good, the order details are automatically added into the system as demonstrated by the service task “GET order details into the system”. Subsequently, another service task “GET order details for fulfilment” starts. This part of the process ends with a throw-event by sending a message “send order status “ready for sending and ID.” 

![Receive Orders](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ReceiveOrders.png?raw=true)


Check integrity - calls the data bank 
![Check Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegritydemo.png?raw=true)

To make sure that the order contains all the information VRJ needs to process it a business rule task checks the order integrity against the criteria displayed in the Order Integrity DMN. If everything is correct it goes on to enter the order information into the system, should the information be missing the user gets an error message with an explanation of what is missing for the order to be successful.


DMN for checking order integrity

![DMN Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegrity.png?raw=true)


### 2.2.3 To-be Sub-process Processing Orders in the Fulfilment department

`Using smart POS systems, we will integrate the existing warehouse system to process orders for the online store. This will allow us to have a greater overview of the stock so that we can fulfil customer orders. Under this subprocess, an order integrity process is conducted, and the sales order is automatically passed on to the warehouse for processing.`

![Fulfilment Process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/Fulfilment_Process.png?raw=true)


explanation


Check picking list 


![Picking List](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/CheckPickingList.png?raw=true)

Once the order information has been forwarded to the fulfilment department a picking list must be created so the correct items can be located, picked & packed ready for shipment. The criteria needed for this list is displayed in the DMN below. 


DMN Picking criteria 


![Picking criteria](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/PickingCriteria.png?raw=true)



### 2.2.4 To-be Sub-process Shipping Products

By this stage, the product has been picked up and is ready to be placed with a courier company for fulfilment.

Image ---- 

Under this process, the following tasks are done automatically:` 
<ul>
<li>Package data, such as weight, size and destination, is entered into the shipping provider's sy,stem</li>
<li>Shipping labels and delivery notes are automatically printed</li>
<li>Shipping confirmation notification sent to the customer</li>
<li>Business software updated with tracking numbers</li>
<li>Proof of delivery synchronised with your business software</li>
</ul>