# OrderAttachmentsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**link** | **str** |  | [optional] 
**content_type** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.order_attachments_inner import OrderAttachmentsInner

# TODO update the JSON string below
json = "{}"
# create an instance of OrderAttachmentsInner from a JSON string
order_attachments_inner_instance = OrderAttachmentsInner.from_json(json)
# print the JSON string representation of the object
print(OrderAttachmentsInner.to_json())

# convert the object into a dict
order_attachments_inner_dict = order_attachments_inner_instance.to_dict()
# create an instance of OrderAttachmentsInner from a dict
order_attachments_inner_from_dict = OrderAttachmentsInner.from_dict(order_attachments_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


