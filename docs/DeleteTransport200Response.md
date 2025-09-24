# DeleteTransport200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport** | [**DeleteTransport200ResponseTransport**](DeleteTransport200ResponseTransport.md) |  | [optional] 

## Example

```python
from openapi_client.models.delete_transport200_response import DeleteTransport200Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteTransport200Response from a JSON string
delete_transport200_response_instance = DeleteTransport200Response.from_json(json)
# print the JSON string representation of the object
print(DeleteTransport200Response.to_json())

# convert the object into a dict
delete_transport200_response_dict = delete_transport200_response_instance.to_dict()
# create an instance of DeleteTransport200Response from a dict
delete_transport200_response_from_dict = DeleteTransport200Response.from_dict(delete_transport200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


