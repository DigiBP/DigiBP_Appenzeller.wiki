## To-Be process

Based on the scenarios from the pilot online store, VRJ Solutions has decided to optimise the processes and to digitalise previously manual processes. In the To-be process, all processes will be automated right from receiving orders, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be integrated into departments 

![To-Be overall process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/BPM_Overall%20Process.png?raw=true)

 
The top-level process demonstrates how different departments are related. It begins with when a customer makes a purchase through the VRJ solutions eCommerce platform and the Order is received into the system. The order is forwarded to the order handling department where it is processed and further forwarded to the Order Sending department for further processing and to be prepared for shipping. VRJ Solutions also presents customers with the opportunity to recycle their defect or unwanted electronic products efficiently. That is why we have designed a seamless e-recycling process that uses Artificial intelligence to recognize images presented by customers. Each process phase will be described in the next chapters. 



### 2.2.2To-be Sub-process Receiving orders

The first process is the Receive order process which starts with a catch message in the order handling department after receiving a message notification “Receive Order”. The user task, <Enter order details> is started in which an employee will input the order information into the system. The information includes information provided by the customers as well as transaction IDs and payment details.

![Receive Orders](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ReceiveOrders.png?raw=true)


The system will check order integrity based on predefined business rules in the decision model. Check integrity - calls the data bank as demonstrated below.

![Check Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegritydemo.png?raw=true)

DMN for checking order integrity

To make sure that the order contains all the information VRJ needs to process it a business rule task checks the order integrity against the criteria displayed in the Order Integrity DMN. 

![DMN Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegrity.png?raw=true)

The gateway allows the system to assess whether the order integrity is met or not to determine the next decision. If the order integrity is bad, that is, there is missing information, the process will end and a message task <send bad order response> is created and the customer will receive an error message and the process. 

If the order integrity is good, the order details are automatically added into the system as demonstrated by the service task “GET order details into the system”. Subsequently, another service task “GET order details for fulfilment” starts. This part of the process ends with a throwing event by sending a message “send order status “ready for sending and ID.”


### 2.2.3 To-be Sub-process Processing Orders in the Fulfilment department



![Fulfilment Process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/Fulfilment_Process.png?raw=true)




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