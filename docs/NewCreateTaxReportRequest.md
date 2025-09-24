# NewCreateTaxReportRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report** | [**NewCreateTaxReportRequestTaxReport**](NewCreateTaxReportRequestTaxReport.md) |  | 

## Example

```python
from openapi_client.models.new_create_tax_report_request import NewCreateTaxReportRequest

# TODO update the JSON string below
json = "{}"
# create an instance of NewCreateTaxReportRequest from a JSON string
new_create_tax_report_request_instance = NewCreateTaxReportRequest.from_json(json)
# print the JSON string representation of the object
print(NewCreateTaxReportRequest.to_json())

# convert the object into a dict
new_create_tax_report_request_dict = new_create_tax_report_request_instance.to_dict()
# create an instance of NewCreateTaxReportRequest from a dict
new_create_tax_report_request_from_dict = NewCreateTaxReportRequest.from_dict(new_create_tax_report_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


