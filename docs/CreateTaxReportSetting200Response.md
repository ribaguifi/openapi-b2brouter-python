# CreateTaxReportSetting200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**CreateTaxReportSetting200ResponseTaxReportSetting**](CreateTaxReportSetting200ResponseTaxReportSetting.md) |  | [optional] 

## Example

```python
from openapi_client.models.create_tax_report_setting200_response import CreateTaxReportSetting200Response

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTaxReportSetting200Response from a JSON string
create_tax_report_setting200_response_instance = CreateTaxReportSetting200Response.from_json(json)
# print the JSON string representation of the object
print(CreateTaxReportSetting200Response.to_json())

# convert the object into a dict
create_tax_report_setting200_response_dict = create_tax_report_setting200_response_instance.to_dict()
# create an instance of CreateTaxReportSetting200Response from a dict
create_tax_report_setting200_response_from_dict = CreateTaxReportSetting200Response.from_dict(create_tax_report_setting200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


