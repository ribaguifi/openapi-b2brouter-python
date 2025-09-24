# AddAttachmentsInvoice201Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**saved_attachments** | [**List[Attachment]**](Attachment.md) |  | [optional] 
**errors** | [**List[Message]**](Message.md) |  | [optional] 

## Example

```python
from openapi_client.models.add_attachments_invoice201_response1 import AddAttachmentsInvoice201Response1

# TODO update the JSON string below
json = "{}"
# create an instance of AddAttachmentsInvoice201Response1 from a JSON string
add_attachments_invoice201_response1_instance = AddAttachmentsInvoice201Response1.from_json(json)
# print the JSON string representation of the object
print(AddAttachmentsInvoice201Response1.to_json())

# convert the object into a dict
add_attachments_invoice201_response1_dict = add_attachments_invoice201_response1_instance.to_dict()
# create an instance of AddAttachmentsInvoice201Response1 from a dict
add_attachments_invoice201_response1_from_dict = AddAttachmentsInvoice201Response1.from_dict(add_attachments_invoice201_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


