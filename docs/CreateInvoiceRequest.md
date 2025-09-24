# CreateInvoiceRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**send_after_import** | **bool** | A flag to indicate whether the invoice should be sent after import. The invoice will only be sent if it passes all validations. **Note:** This option is incompatible with the custom signature configuration.  | [optional] [default to False]
**ack** | **bool** | Mark the invoice as acknowledged. | [optional] [default to False]
**invoice** | [**CreateInvoiceRequestInvoice**](CreateInvoiceRequestInvoice.md) |  | 

## Example

```python
from openapi_client.models.create_invoice_request import CreateInvoiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateInvoiceRequest from a JSON string
create_invoice_request_instance = CreateInvoiceRequest.from_json(json)
# print the JSON string representation of the object
print(CreateInvoiceRequest.to_json())

# convert the object into a dict
create_invoice_request_dict = create_invoice_request_instance.to_dict()
# create an instance of CreateInvoiceRequest from a dict
create_invoice_request_from_dict = CreateInvoiceRequest.from_dict(create_invoice_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


