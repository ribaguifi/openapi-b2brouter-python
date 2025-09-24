# GetInvoices200Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[InvoiceReduced]**](InvoiceReduced.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_invoices200_response1 import GetInvoices200Response1

# TODO update the JSON string below
json = "{}"
# create an instance of GetInvoices200Response1 from a JSON string
get_invoices200_response1_instance = GetInvoices200Response1.from_json(json)
# print the JSON string representation of the object
print(GetInvoices200Response1.to_json())

# convert the object into a dict
get_invoices200_response1_dict = get_invoices200_response1_instance.to_dict()
# create an instance of GetInvoices200Response1 from a dict
get_invoices200_response1_from_dict = GetInvoices200Response1.from_dict(get_invoices200_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


