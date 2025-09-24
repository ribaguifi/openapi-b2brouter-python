# InvoiceReducedClient


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Client ID | [optional] 
**name** | **str** | Name of the client or provider | [optional] 
**taxcode** | **str** | Taxcode | [optional] 

## Example

```python
from openapi_client.models.invoice_reduced_client import InvoiceReducedClient

# TODO update the JSON string below
json = "{}"
# create an instance of InvoiceReducedClient from a JSON string
invoice_reduced_client_instance = InvoiceReducedClient.from_json(json)
# print the JSON string representation of the object
print(InvoiceReducedClient.to_json())

# convert the object into a dict
invoice_reduced_client_dict = invoice_reduced_client_instance.to_dict()
# create an instance of InvoiceReducedClient from a dict
invoice_reduced_client_from_dict = InvoiceReducedClient.from_dict(invoice_reduced_client_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


