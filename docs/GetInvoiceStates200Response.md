# GetInvoiceStates200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoice_states** | [**List[InvoiceState]**](InvoiceState.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_invoice_states200_response import GetInvoiceStates200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetInvoiceStates200Response from a JSON string
get_invoice_states200_response_instance = GetInvoiceStates200Response.from_json(json)
# print the JSON string representation of the object
print(GetInvoiceStates200Response.to_json())

# convert the object into a dict
get_invoice_states200_response_dict = get_invoice_states200_response_instance.to_dict()
# create an instance of GetInvoiceStates200Response from a dict
get_invoice_states200_response_from_dict = GetInvoiceStates200Response.from_dict(get_invoice_states200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


