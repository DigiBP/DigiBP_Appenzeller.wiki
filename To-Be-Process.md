## To-Be process

Based on the scenarios from the pilot online store, VRJ Solutions has decided to optimise the processes and to digitalise previously manual processes. In the To-be process, all processes will be automated right from receiving orders, processing orders and shipping. The ability to automate processes will also allow us to capture and track information relevant to optimising the process. Various platforms and APIs will also be intergrated into departments. 

**The top-level process**

![To-Be overall process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/BPM_Overall%20Process.png?raw=true)

 
The top-level process demonstrates how different departments are related. It begins with when a customer purchases an item through the VRJ solutions eCommerce platform, and the Order is received into the system. The order is forwarded to the order handling department where it is processed and forwarded to the Order Sending department for further processing and to be prepared for shipping. VRJ Solutions also presents customers with the opportunity to recycle their defect or unwanted electronic products efficiently. That is why we have designed a seamless e-recycling process that uses Artificial intelligence to recognise images presented by customers. Each process phase will be described in the next chapters. 



### 2.2.2 To-be Process Receiving Orders

The first process is the Receive order process which starts with a catch message in the order handling department after receiving a message notification “Receive Order”. The user task, <Enter order details> is started in which an employee will input the order information into the system. The information includes information provided by the customers as well as transaction IDs and payment details.

**Image showing receive orders process**

![Receive Orders](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ReceiveOrders.png?raw=true)


The system will check order integrity based on predefined business rules in the decision model. Check integrity - calls the data bank as demonstrated below.

![Check Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegritydemo.png?raw=true)

**DMN for checking order integrity**

To make sure that the order contains all the information VRJ needs to process it a business rule task checks the order integrity against the criteria displayed in the Order Integrity DMN. 

![DMN Order Integrity](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/OrderIntegrity.png?raw=true)

The gateway allows the system to assess whether the order integrity is met or not to determine the next decision. If the order integrity is bad, that is, there is missing information, the process will end and a message task <send bad order response> is created and the customer will receive an error message and the process. 

If the order integrity is good, the order details are automatically added into the system. The service task “GET order details into the system” will launch by adding information into the data warehouse (DWH) followed by another service task “GET order details for fulfilment” which will fetch information from the DWH. the DWH was created in google sheets and it contains the orderID, articleCount, shipment region and the timestamp. 

**Image demonstrating information in the DWH**

![Data Warehouse](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/DB_ADD%20and%20GET%20information.png?raw=true)

For thee APIs to work, we used Integromat as shown in the image below

![Connection using Integromat](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/Integromat.png?raw=true)


This section of the process ends with a throwing event by sending a message “send order status “ready for sending and ID.”

The image below illustrates how all scenarios used in this process from receive orders to e-recycling were connected 

![Integromat all scenarios](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/Integromat_all%20scenarios.png?raw=true)

### 2.2.3 To-be Processing Orders in the Fulfilment department

The fulfilment process starts with a Catch event when a message receive order status update enters the system. An employee in that department will enter the product SKU (Stock Keeping Unit) into the system. The system will then create a picking list based on predefined criteria that act as business rules. 

**Image showing the fulfilment process**

![Fulfilment Process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/Fulfilment_Process.png?raw=true)


**Check picking list**
 
![Picking List](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/CheckPickingList.png?raw=true)

Once the order information has been forwarded to the fulfilment department a picking list must be created so the correct items can be located, picked & packed ready for shipment. The criteria needed for this list is displayed in the DMN below. 


**DMN Picking criteria** 

![Picking criteria](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/PickingCriteria.png?raw=true)

The DMN below was created with Google sheets and includes five columns: the unit number, SKU, product category, brand and the item location where it can be found in the warehouse. 

After creating the picking list, a service task will begin with <ADD picking list information into the system>. Here, the picking-list that was created before will automatically be added into the system enabled by an API followed by the service task GET picking list. At the proceeding AND gateway will allow the system to run parallel processes: ADD order delivery details into the system followed by <Get Order> sending details for delivery and simultaneously the sub-process <Pick and Pack products> based on the items provided on the picking list will be running. 

Once the two parallel tasks are completed at a given time demonstrated by the time event. Subsequently, a user task <Print Label and Delivery Note> run by an employee will start and when it is completed a message is sent to the shipping company. VRJ Solutions will hand over the product to the shipping company manually as shown by the manual task <Hand over Orders to Shipping Company>. The fulfilment process closes after a message is sent to the customer confirming that the items have been sent.
