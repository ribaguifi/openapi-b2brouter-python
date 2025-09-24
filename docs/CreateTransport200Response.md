# CreateTransport200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport** | [**CreateTransport200ResponseTransport**](CreateTransport200ResponseTransport.md) |  | [optional] 

## Example

```python
from openapi_client.models.create_transport200_response import CreateTransport200Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTransport200Response from a JSON string
create_transport200_response_instance = CreateTransport200Response.from_json(json)
# print the JSON string representation of the object
print(CreateTransport200Response.to_json())

# convert the object into a dict
create_transport200_response_dict = create_transport200_response_instance.to_dict()
# create an instance of CreateTransport200Response from a dict
create_transport200_response_from_dict = CreateTransport200Response.from_dict(create_transport200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


