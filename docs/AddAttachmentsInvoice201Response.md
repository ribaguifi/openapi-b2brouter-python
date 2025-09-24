# AddAttachmentsInvoice201Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**saved_attachments** | [**List[Attachment]**](Attachment.md) |  | [optional] 
**errors** | **List[object]** |  | [optional] 

## Example

```python
from openapi_client.models.add_attachments_invoice201_response import AddAttachmentsInvoice201Response

# TODO update the JSON string below
json = "{}"
# create an instance of AddAttachmentsInvoice201Response from a JSON string
add_attachments_invoice201_response_instance = AddAttachmentsInvoice201Response.from_json(json)
# print the JSON string representation of the object
print(AddAttachmentsInvoice201Response.to_json())

# convert the object into a dict
add_attachments_invoice201_response_dict = add_attachments_invoice201_response_instance.to_dict()
# create an instance of AddAttachmentsInvoice201Response from a dict
add_attachments_invoice201_response_from_dict = AddAttachmentsInvoice201Response.from_dict(add_attachments_invoice201_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


