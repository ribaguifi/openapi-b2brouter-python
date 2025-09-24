# GetEvents200Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**events** | [**List[GetEvents200ResponseEventsInner]**](GetEvents200ResponseEventsInner.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_events200_response1 import GetEvents200Response1

# TODO update the JSON string below
json = "{}"
# create an instance of GetEvents200Response1 from a JSON string
get_events200_response1_instance = GetEvents200Response1.from_json(json)
# print the JSON string representation of the object
print(GetEvents200Response1.to_json())

# convert the object into a dict
get_events200_response1_dict = get_events200_response1_instance.to_dict()
# create an instance of GetEvents200Response1 from a dict
get_events200_response1_from_dict = GetEvents200Response1.from_dict(get_events200_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


