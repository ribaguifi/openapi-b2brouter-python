# InvoiceCompany


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Unique identifier for the company. | [optional] 
**name** | **str** | A name by which the Seller/Buyer is known, other than Seller/Buyer name (also known as Business name).  ID: &#x60;BT-27&#x60; and &#x60;BT-28&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-44&#x60; and &#x60;BT-45&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**taxcode** | **str** | The tax identification number of the company.  ID: &#x60;BT-31&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-48&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**address** | **str** | The main address line in an address.  ID: &#x60;BT-35&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-50&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**address2** | **str** | An additional address line in an address that can be used to give further details supplementing the main line.                ID: &#x60;BT-36&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-51&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**postalcode** | **str** | The identifier for an addressable group of properties according to the relevant postal service.                ID: &#x60;BT-38&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-53&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**city** | **str** | The common name of the city, town or village,where the Seller/Buyer address is located.                ID: &#x60;BT-37&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-52&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**province** | **str** | The  subdivision  of  a  country. Such as a region, a county, a state, a province, etc.   ID: &#x60;BT-39&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-54&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 
**country** | **str** | A code that identifies the country.  ID: &#x60;BT-40&#x60; if the company is the Seller Party (in case to be a IssuedInvoice). ID: &#x60;BT-55&#x60; if the company is the Buyer Party (in case to be a ReceivedInvoice).  | [optional] 

## Example

```python
from openapi_client.models.invoice_company import InvoiceCompany

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceCompany from a JSON string
invoice_company_instance = InvoiceCompany.from_json(json)
# print the JSON string representation of the object
print(InvoiceCompany.to_json())

# convert the object into a dict
invoice_company_dict = invoice_company_instance.to_dict()
# create an instance of InvoiceCompany from a dict
invoice_company_from_dict = InvoiceCompany.from_dict(invoice_company_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


