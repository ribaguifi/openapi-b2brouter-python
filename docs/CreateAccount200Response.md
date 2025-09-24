# CreateAccount200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account** | [**Account**](Account.md) |  | [optional] 

## Example

```python
from openapi_client.models.create_account200_response import CreateAccount200Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateAccount200Response from a JSON string
create_account200_response_instance = CreateAccount200Response.from_json(json)
# print the JSON string representation of the object
print(CreateAccount200Response.to_json())

# convert the object into a dict
create_account200_response_dict = create_account200_response_instance.to_dict()
# create an instance of CreateAccount200Response from a dict
create_account200_response_from_dict = CreateAccount200Response.from_dict(create_account200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


