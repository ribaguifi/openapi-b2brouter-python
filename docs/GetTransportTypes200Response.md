# GetTransportTypes200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport_types** | [**List[TransportType]**](TransportType.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_transport_types200_response import GetTransportTypes200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransportTypes200Response from a JSON string
get_transport_types200_response_instance = GetTransportTypes200Response.from_json(json)
# print the JSON string representation of the object
print(GetTransportTypes200Response.to_json())

# convert the object into a dict
get_transport_types200_response_dict = get_transport_types200_response_instance.to_dict()
# create an instance of GetTransportTypes200Response from a dict
get_transport_types200_response_from_dict = GetTransportTypes200Response.from_dict(get_transport_types200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


