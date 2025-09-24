# GetSchemes200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schemes** | [**List[Scheme]**](Scheme.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_schemes200_response import GetSchemes200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetSchemes200Response from a JSON string
get_schemes200_response_instance = GetSchemes200Response.from_json(json)
# print the JSON string representation of the object
print(GetSchemes200Response.to_json())

# convert the object into a dict
get_schemes200_response_dict = get_schemes200_response_instance.to_dict()
# create an instance of GetSchemes200Response from a dict
get_schemes200_response_from_dict = GetSchemes200Response.from_dict(get_schemes200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


