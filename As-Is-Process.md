# As-Is Process Description

## 1.3.2 As-Is Top-Level Process

The top.level od the As-Is model gives an overview of the overall business process. At the top-level, there are three main processes; receive order, process order in warehouse and ship order. Each process has a subprocess that will be outlined in this chapter.

![As-Is Top level model](https://lh3.googleusercontent.com/oWQ3-X0Qz1b4ViWT74u-tmddZ0_FH0kD1y2DbRM7ipd5vnZ1I6-5HY2apybzvcOy0iXhAIlyvBY1ebgyKPti5cZlEsZWBpnzccQr0moPm68ual5ZDfDnby-bL7IPlrmWVhTYfJ5uDuyoyr49-hrnEfudv8wRVDpaOrvfZl_KAhebftcliVaT30CbqpqGLxyQ3XNvj_dXl97e18r7Rudf8K-Yhk5ToyvB1gYk-Xsmn8w0w8VSdx9BF_S1-cIuF3RfgBHQjZJy0jCLruVSSMqhAWCiWEFmUegOmhgWFgCVEYcUKlTLTM7QtYzDIA6-p3QgktQIsKlUK4GBEBixE_B8cyS39BXF08fMQ-wNX-zmPrr9gyK0oGRHyXpFOxfOZ9YVgDBPdANOmZJcJ6pZahlDQ3qTr_JticJXOTs537LvPDAdei7oPkUmHWXy9Fmb1aFltODFm4c_a6JJk8OJD03FrOr0VkY0lC7y1ddCUvi4l7gn3xU-Dkjs1WsAc810xbZSZjDX2FyupxMqs1N4a0sZkYrbYbB8XtqXBgLek0v-CS-zgcrc3TvLAS3n_oufUjeQlsO8uBdr8-dKBMQTQqkN6e0ytV47Ud--fiVyvE0xP3RW7fcWd8fDXTwUFHkmNF6IZ3DNxmp_DwwO3Y3JC-2QDy6u1VaoLLFAfRv_h8KgyXd142LlOgYOkepJWOo13A=w1632-h1082-no?authuser=0)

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


## 1.3.4 As-Is subprocess Warehouse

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

