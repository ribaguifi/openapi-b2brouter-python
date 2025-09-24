# InvoiceState

Represents a InvoiceState as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **str** | State of invoice | [optional] 
**name** | **str** | State name translated | [optional] 

## Example

```python
from openapi_client.models.invoice_state import InvoiceState

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceState from a JSON string
invoice_state_instance = InvoiceState.from_json(json)
# print the JSON string representation of the object
print(InvoiceState.to_json())

# convert the object into a dict
invoice_state_dict = invoice_state_instance.to_dict()
# create an instance of InvoiceState from a dict
invoice_state_from_dict = InvoiceState.from_dict(invoice_state_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


