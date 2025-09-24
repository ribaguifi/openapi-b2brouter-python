# DeleteTransport200ResponseTransport


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Code of the transport configuration | [optional] 
**deleted** | **bool** | Indicates if the transport configuration was deleted | [optional] 

## Example

```python
from openapi_client.models.delete_transport200_response_transport import DeleteTransport200ResponseTransport

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteTransport200ResponseTransport from a JSON string
delete_transport200_response_transport_instance = DeleteTransport200ResponseTransport.from_json(json)
# print the JSON string representation of the object
print(DeleteTransport200ResponseTransport.to_json())

# convert the object into a dict
delete_transport200_response_transport_dict = delete_transport200_response_transport_instance.to_dict()
# create an instance of DeleteTransport200ResponseTransport from a dict
delete_transport200_response_transport_from_dict = DeleteTransport200ResponseTransport.from_dict(delete_transport200_response_transport_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


