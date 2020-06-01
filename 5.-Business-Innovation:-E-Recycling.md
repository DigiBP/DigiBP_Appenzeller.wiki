# E-Recycling 

Recycling has become a vital aspect in the electronics market due to the drastic impact of electronic waste on the environment, society and economy. While it is easier for offline stores to receive electronic waste, online stores are still lagging in ensuring that their electronics are collected from their customers for recycling or upcycling. Therefore, as a responsible company seeking to create a sustainable environment, VJR Solutions has designed an efficient process for customers and non-customers to return their defect electronics to our online store in a simple way, and at the same be rewarded to contributing to a sustainable environment.

The main objective of developing the e-recycling process is, on the one hand, to provide customers (and non-customers) with a simple means to recycling defect electronics and on the other hand, to create anew business opportunity for the VJR Solutions by commercialising the defect electronics as raw materials for recycling companies that upcycle and recycle electronics. Products that can be repaired by our service team will be repaired and sold as refurbished products. This will be a separate process.  

## Innovating the e-recycling process

The e-recycling process begins with the e-recycling request is received whereby the customer will have provided all information about the product they are returning. The provided information will be evaluated bases on the predefined conditions saved in the databank to determine its the state such as level of damage, requires dismantling or can be repaired, age of the product, size of the submitted product and the postal code.

**Image illustrating the e-Recycling process**

![eRecycling process](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ERecycling_fin.png?raw=true)

**Database e-Recycling**

![e-Recycling database](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/Erecycling%20database%20.png?raw=true)

Customers upload an image of the product they want to recycle into the system, so far the scanned products are stored in [Google Docs](https://docs.google.com/forms/d/e/1FAIpQLSeenl85jgMGBJKaJNGZkaI6y-RaFu5NcW2zgMRrHW4Fj5ix3Q/viewform). The system will require them to name the type of product they wish to recycle. 

![eRecycling request](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/ERecyclingRequest.png?raw=true)

Using image recognition, the system will identify the product type which will trigger the service task <add e-recycling category> - the data is stored into the AI data bank and a customer ID is generated. The condition of the product will be determined. The next process is determined to return option, which is an automated task, to provide further information that will influence the decision of whether the product must be picked up.  
 
If the product can be picked up (eligibility is approved), the schedule for possible pick up days are displayed. This is an automated process which is efficient enough to allocate dates according to how busy the calendar. A notification is sent to the recycling department, and available personnel confirm the appointment. The next step is to pick up the product from the customer and dropping it off at the store; these are both manual tasks. Finally, the personnel that collected the products confirms receipt of items in the company. This is a user task.  
If the product is not eligible for pick-up, the next drop off station option is suggested automatically, if the drop off stations agree to take the product. If not, the process will end, and a failure message is sent to the customer. 

**DMN for the e-recycling process**

![Business rule e-recycling](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/eRecycling%20Business%20Rule.png?raw=true)


In order to determine whether a user is eligible for the pickup option we offer as part of the e-Recycling program, we need a business rule task. This task is connected to our DMN which functions on the entered post code as input and gives a text output of “ok” or “notok” in regards to the pickup eligibility which is performed with our logistics partner (e.g. Post). 

**DMN for the Postcode checker**

![DMN Postcode checker](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/Postcode_Checker.png?raw=true)

If the product can be dropped up and the drop off stations are willing to take up the products, instructions are sent to the drop of station automatically. A manual task is conducted when the products are dropped off to the collecting station. 

The received items will be scanned automatically under the service task <scan received item> and then entered into the e-Recycling data warehouse. It is important to note that we are using only one data bank throughout this process and it contains the following information as illustrated below.

**E-Recycling data bank**

![e-Recycling data bank](https://github.com/DigiBP/DigiBP_Appenzeller/blob/master/src/main/resources/Erecycling%20database%20.png?raw=true)

After confirming the receipt of goods, a voucher is generated automatically, shown by the service task GET Voucher which is stored in the data bank. The next activity is GET voucher is also an automated task which based on the items that were scanned (returned) to the company. The size of the voucher will depend on the type of product returned; this is to ensure that customers (and non-customers) receive a reward that is suitable for the type of product. This should empower them to adopt a recycling habit to contribute to a better environment. 

It is crucial to highlight that the e-Recycling process is highly automated and is an innovation that does not exist so far anywhere. By allowing customers to have their defect items collected is important as it will not only save them time, but it will also earn them money. We have also opened the option to non-existing customers such that everyone can be involved in creating a sustainable environment. For VRJ Solutions, allowing anyone to participate increases the chances of winning new customers since the vouchers they will receive can only be redeemed in our e-commerce store.