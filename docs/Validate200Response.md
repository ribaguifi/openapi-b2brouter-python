# Validate200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**validation_result** | [**Validate200ResponseAllOfValidationResult**](Validate200ResponseAllOfValidationResult.md) |  | [optional] 

## Example

```python
from openapi_client.models.validate200_response import Validate200Response

# TODO update the JSON string below
json = "{}"
# create an instance of Validate200Response from a JSON string
validate200_response_instance = Validate200Response.from_json(json)
# print the JSON string representation of the object
print(Validate200Response.to_json())

# convert the object into a dict
validate200_response_dict = validate200_response_instance.to_dict()
# create an instance of Validate200Response from a dict
validate200_response_from_dict = Validate200Response.from_dict(validate200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


