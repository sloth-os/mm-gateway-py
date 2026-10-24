# BackendModelCatalog


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**models** | **Dict[str, List[str]]** |  | 

## Example

```python
from mmgateway.models.backend_model_catalog import BackendModelCatalog

# TODO update the JSON string below
json = "{}"
# create an instance of BackendModelCatalog from a JSON string
backend_model_catalog_instance = BackendModelCatalog.from_json(json)
# print the JSON string representation of the object
print(BackendModelCatalog.to_json())

# convert the object into a dict
backend_model_catalog_dict = backend_model_catalog_instance.to_dict()
# create an instance of BackendModelCatalog from a dict
backend_model_catalog_from_dict = BackendModelCatalog.from_dict(backend_model_catalog_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


