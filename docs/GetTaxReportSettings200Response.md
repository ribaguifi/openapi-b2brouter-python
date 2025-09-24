# GetTaxReportSettings200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_settings** | [**List[GetTaxReportSettings200ResponseTaxReportSettingsInner]**](GetTaxReportSettings200ResponseTaxReportSettingsInner.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_tax_report_settings200_response import GetTaxReportSettings200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTaxReportSettings200Response from a JSON string
get_tax_report_settings200_response_instance = GetTaxReportSettings200Response.from_json(json)
# print the JSON string representation of the object
print(GetTaxReportSettings200Response.to_json())

# convert the object into a dict
get_tax_report_settings200_response_dict = get_tax_report_settings200_response_instance.to_dict()
# create an instance of GetTaxReportSettings200Response from a dict
get_tax_report_settings200_response_from_dict = GetTaxReportSettings200Response.from_dict(get_tax_report_settings200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


