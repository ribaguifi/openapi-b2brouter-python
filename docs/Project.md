# Project

Represents a project as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **float** | Project ID | [optional] 
**name** | **str** | Name | [optional] 
**identifier** | **str** | Identifier | [optional] 
**company_name** | **str** | Company Name | [optional] 
**company_taxcode** | **str** | Company Taxcode | [optional] 
**description** | **str** | Description | [optional] 
**status** | **int** | Status | [optional] 
**created_on** | **datetime** | Date when the entity was created | [optional] 
**updated_on** | **datetime** | Date when the entity was updated | [optional] 

## Example

```python
from openapi_client.models.project import Project

# TODO update the JSON string below
json = "{}"
# create an instance of Project from a JSON string
project_instance = Project.from_json(json)
# print the JSON string representation of the object
print(Project.to_json())

# convert the object into a dict
project_dict = project_instance.to_dict()
# create an instance of Project from a dict
project_from_dict = Project.from_dict(project_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


