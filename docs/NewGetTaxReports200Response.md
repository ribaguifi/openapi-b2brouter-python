# NewGetTaxReports200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_reports** | [**List[NewTaxReport]**](NewTaxReport.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.new_get_tax_reports200_response import NewGetTaxReports200Response

# TODO update the JSON string below
json = "{}"
# create an instance of NewGetTaxReports200Response from a JSON string
new_get_tax_reports200_response_instance = NewGetTaxReports200Response.from_json(json)
# print the JSON string representation of the object
print(NewGetTaxReports200Response.to_json())

# convert the object into a dict
new_get_tax_reports200_response_dict = new_get_tax_reports200_response_instance.to_dict()
# create an instance of NewGetTaxReports200Response from a dict
new_get_tax_reports200_response_from_dict = NewGetTaxReports200Response.from_dict(new_get_tax_reports200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


