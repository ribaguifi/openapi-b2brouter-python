# InvoiceEventAllOfInvoice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**number** | **str** |  | [optional] 
**state** | **str** |  | [optional] 
**state_updated_at** | **datetime** |  | [optional] 

## Example

```python
from openapi_client.models.invoice_event_all_of_invoice import InvoiceEventAllOfInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceEventAllOfInvoice from a JSON string
invoice_event_all_of_invoice_instance = InvoiceEventAllOfInvoice.from_json(json)
# print the JSON string representation of the object
print(InvoiceEventAllOfInvoice.to_json())

# convert the object into a dict
invoice_event_all_of_invoice_dict = invoice_event_all_of_invoice_instance.to_dict()
# create an instance of InvoiceEventAllOfInvoice from a dict
invoice_event_all_of_invoice_from_dict = InvoiceEventAllOfInvoice.from_dict(invoice_event_all_of_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


