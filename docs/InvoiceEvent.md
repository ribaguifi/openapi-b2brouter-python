# InvoiceEvent

Represents an invoice event as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**notes** | **str** | Field that provides descriptive information about the event | [optional] 
**description** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**invoice** | [**InvoiceEventAllOfInvoice**](InvoiceEventAllOfInvoice.md) |  | [optional] 

## Example

```python
from openapi_client.models.invoice_event import InvoiceEvent

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceEvent from a JSON string
invoice_event_instance = InvoiceEvent.from_json(json)
# print the JSON string representation of the object
print(InvoiceEvent.to_json())

# convert the object into a dict
invoice_event_dict = invoice_event_instance.to_dict()
# create an instance of InvoiceEvent from a dict
invoice_event_from_dict = InvoiceEvent.from_dict(invoice_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


