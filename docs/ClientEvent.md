# ClientEvent


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**notes** | **str** | Field that provides descriptive information about the event | [optional] 
**description** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**client** | [**ClientEventAllOfClient**](ClientEventAllOfClient.md) |  | [optional] 

## Example

```python
from openapi_client.models.client_event import ClientEvent

# TODO update the JSON string below
json = "{}"
# create an instance of ClientEvent from a JSON string
client_event_instance = ClientEvent.from_json(json)
# print the JSON string representation of the object
print(ClientEvent.to_json())

# convert the object into a dict
client_event_dict = client_event_instance.to_dict()
# create an instance of ClientEvent from a dict
client_event_from_dict = ClientEvent.from_dict(client_event_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


