# GetLanguages200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**languages** | [**List[Language]**](Language.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_languages200_response import GetLanguages200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetLanguages200Response from a JSON string
get_languages200_response_instance = GetLanguages200Response.from_json(json)
# print the JSON string representation of the object
print(GetLanguages200Response.to_json())

# convert the object into a dict
get_languages200_response_dict = get_languages200_response_instance.to_dict()
# create an instance of GetLanguages200Response from a dict
get_languages200_response_from_dict = GetLanguages200Response.from_dict(get_languages200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


