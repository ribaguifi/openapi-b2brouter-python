# MarkAsOrderRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | [**OrderState**](OrderState.md) |  | 

## Example

```python
from openapi_client.models.mark_as_order_request import MarkAsOrderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of MarkAsOrderRequest from a JSON string
mark_as_order_request_instance = MarkAsOrderRequest.from_json(json)
# print the JSON string representation of the object
print(MarkAsOrderRequest.to_json())

# convert the object into a dict
mark_as_order_request_dict = mark_as_order_request_instance.to_dict()
# create an instance of MarkAsOrderRequest from a dict
mark_as_order_request_from_dict = MarkAsOrderRequest.from_dict(mark_as_order_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


