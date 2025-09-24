# UnauthorizedErrorError


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | A unique error code identifying the type of error. | [optional] [default to 'unauthorized']
**message** | **str** | A human-readable error message providing more context about the error. | [optional] 
**type** | **str** | The type of error, often mirrors the error code for clarity. | [optional] [default to 'invalid_request_error']

## Example

```python
from openapi_client.models.unauthorized_error_error import UnauthorizedErrorError

# TODO update the JSON string below
json = "{}"
# create an instance of UnauthorizedErrorError from a JSON string
unauthorized_error_error_instance = UnauthorizedErrorError.from_json(json)
# print the JSON string representation of the object
print(UnauthorizedErrorError.to_json())

# convert the object into a dict
unauthorized_error_error_dict = unauthorized_error_error_instance.to_dict()
# create an instance of UnauthorizedErrorError from a dict
unauthorized_error_error_from_dict = UnauthorizedErrorError.from_dict(unauthorized_error_error_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


