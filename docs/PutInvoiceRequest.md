# PutInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**invoice** | [**InvoiceUpdate**](InvoiceUpdate.md) |  | [optional] 

## Example

```python
from openapi_client.models.put_invoice_request import PutInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PutInvoiceRequest from a JSON string
put_invoice_request_instance = PutInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(PutInvoiceRequest.to_json())

# convert the object into a dict
put_invoice_request_dict = put_invoice_request_instance.to_dict()
# create an instance of PutInvoiceRequest from a dict
put_invoice_request_from_dict = PutInvoiceRequest.from_dict(put_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


