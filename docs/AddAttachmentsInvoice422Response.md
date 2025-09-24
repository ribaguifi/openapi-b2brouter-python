# AddAttachmentsInvoice422Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**saved_attachments** | **List[object]** |  | [optional] 
**errors** | [**List[ErrorMessage]**](ErrorMessage.md) |  | [optional] 

## Example

```python
from openapi_client.models.add_attachments_invoice422_response import AddAttachmentsInvoice422Response

# TODO update the JSON string below
json = "{}"
# create an instance of AddAttachmentsInvoice422Response from a JSON string
add_attachments_invoice422_response_instance = AddAttachmentsInvoice422Response.from_json(json)
# print the JSON string representation of the object
print(AddAttachmentsInvoice422Response.to_json())

# convert the object into a dict
add_attachments_invoice422_response_dict = add_attachments_invoice422_response_instance.to_dict()
# create an instance of AddAttachmentsInvoice422Response from a dict
add_attachments_invoice422_response_from_dict = AddAttachmentsInvoice422Response.from_dict(add_attachments_invoice422_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


