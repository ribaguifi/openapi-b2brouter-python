# CreateTransportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport** | [**CreateTransportRequestTransport**](CreateTransportRequestTransport.md) |  | 

## Example

```python
from openapi_client.models.create_transport_request import CreateTransportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTransportRequest from a JSON string
create_transport_request_instance = CreateTransportRequest.from_json(json)
# print the JSON string representation of the object
print(CreateTransportRequest.to_json())

# convert the object into a dict
create_transport_request_dict = create_transport_request_instance.to_dict()
# create an instance of CreateTransportRequest from a dict
create_transport_request_from_dict = CreateTransportRequest.from_dict(create_transport_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


