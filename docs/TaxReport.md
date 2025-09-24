# TaxReport

Represents a TaxReport as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** |  | [optional] 
**label** | **str** |  | [optional] 
**state** | **str** | Some states for a Tax Report:   * &#x60;processing&#x60; - Initial state of a TicketBAI TaxReport. The TicketBAI is being signed and chained. In this state the URL and the fingerprint won&#39;t be available.   * &#x60;new&#x60; - The TaxReport has been created on B2Brouter. If it&#39;s a TicketBAI, it was successfully signed and chained, so you can now get the URL and the fingerprint.   * &#x60;sending&#x60; - The TaxReport is in the queue waiting to be send.   * &#x60;sent&#x60;  - The TaxReport has been successfully sent.   * &#x60;registered&#x60; - The TaxReport has been successfully registered by the TaxAuthority.   * &#x60;error&#x60; - There was an error sending the TaxReport or it was refused by the TaxAuthority.   * &#x60;invalid&#x60; - The TaxReport does not pass XSD/SCH validations.  | [optional] 
**sent_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**url** | **str** |  | [optional] 
**tax_authority_identifier** | **str** | TaxReport identifier set by the Tax Authority. | [optional] 
**fingerprint** | **str** | Fingerprint of the TaxReport. | [optional] 
**warnings** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.tax_report import TaxReport

# TODO update the JSON string below
json = "{}"
# create an instance of TaxReport from a JSON string
tax_report_instance = TaxReport.from_json(json)
# print the JSON string representation of the object
print(TaxReport.to_json())

# convert the object into a dict
tax_report_dict = tax_report_instance.to_dict()
# create an instance of TaxReport from a dict
tax_report_from_dict = TaxReport.from_dict(tax_report_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


