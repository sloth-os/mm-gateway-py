# PluginOptions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**config** | **Dict[str, object]** |  | [optional] 
**enabled** | **bool** |  | [optional] [default to True]
**failure_mode** | **str** |  | [optional] [default to 'closed']
**order** | **int** |  | [optional] [default to 0]
**timeout_ms** | **int** |  | [optional] [default to 1000]

## Example

```python
from mmgateway.models.plugin_options import PluginOptions

# TODO update the JSON string below
json = "{}"
# create an instance of PluginOptions from a JSON string
plugin_options_instance = PluginOptions.from_json(json)
# print the JSON string representation of the object
print(PluginOptions.to_json())

# convert the object into a dict
plugin_options_dict = plugin_options_instance.to_dict()
# create an instance of PluginOptions from a dict
plugin_options_from_dict = PluginOptions.from_dict(plugin_options_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


