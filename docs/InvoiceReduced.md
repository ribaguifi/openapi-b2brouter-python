# InvoiceReduced

Represents an invoice with reduced fields as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | A unique internal identifier of the Invoice in B2Brouter.  | [optional] [readonly] 
**number** | **str** | A unique identification of the Invoice.  ID: &#x60;BT-1&#x60;  | 
**file_reference** | **str** | The identification of the project the invoice refers to.  ID: &#x60;BT-11&#x60;  | [optional] 
**series_code** | **str** | The series code of the Invoice.  | [optional] 
**var_date** | **date** | The date when the Invoice was issued.  ID: &#x60;BT-2&#x60;  | 
**due_date** | **date** | The date when the payment is due.  ID: &#x60;BT-9&#x60;  | [optional] 
**client** | [**InvoiceReducedClient**](InvoiceReducedClient.md) |  | [optional] 
**state** | [**StateOutput**](StateOutput.md) |  | [optional] 
**total** | **float** |  | [optional] [readonly] 
**currency** | **str** | \&quot;The currency in which all Invoice amounts are given, except for the Total VAT amount in accounting currency.\&quot;  ID: &#x60;BT-5&#x60;  | [optional] 
**created_at** | **str** | A datetime when the object was created in B2Brouter | [optional] [readonly] 
**updated_at** | **str** | A datetime of the last time the invoice was updated. | [optional] [readonly] 
**state_updated_at** | **str** | A datetime of the last time the state of the invoice was changed. | [optional] [readonly] 
**from_net_id** | **str** |  | [optional] [readonly] 
**from_net_meta** | **str** |  | [optional] [readonly] 
**to_net_id** | **str** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.invoice_reduced import InvoiceReduced

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceReduced from a JSON string
invoice_reduced_instance = InvoiceReduced.from_json(json)
# print the JSON string representation of the object
print(InvoiceReduced.to_json())

# convert the object into a dict
invoice_reduced_dict = invoice_reduced_instance.to_dict()
# create an instance of InvoiceReduced from a dict
invoice_reduced_from_dict = InvoiceReduced.from_dict(invoice_reduced_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


