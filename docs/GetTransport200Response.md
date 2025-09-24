# GetTransport200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport** | [**GetTransports200ResponseTransportsInner**](GetTransports200ResponseTransportsInner.md) |  | 

## Example

```python
from openapi_client.models.get_transport200_response import GetTransport200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransport200Response from a JSON string
get_transport200_response_instance = GetTransport200Response.from_json(json)
# print the JSON string representation of the object
print(GetTransport200Response.to_json())

# convert the object into a dict
get_transport200_response_dict = get_transport200_response_instance.to_dict()
# create an instance of GetTransport200Response from a dict
get_transport200_response_from_dict = GetTransport200Response.from_dict(get_transport200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


