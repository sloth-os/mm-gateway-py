# ResourceMetrics

One process lifetime aggregate. A parent identifies the account owner or model modality.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**failed** | **int** |  | 
**in_flight** | **int** |  | 
**kind** | **str** |  | 
**last_seen** | **float** |  | 
**mean_duration_s** | **float** |  | 
**name** | **str** |  | 
**parent** | **str** |  | 
**rejected** | **int** |  | 
**requests** | **int** |  | 
**spent_usd** | **float** |  | 
**succeeded** | **int** |  | 

## Example

```python
from mmgateway.models.resource_metrics import ResourceMetrics

# TODO update the JSON string below
json = "{}"
# create an instance of ResourceMetrics from a JSON string
resource_metrics_instance = ResourceMetrics.from_json(json)
# print the JSON string representation of the object
print(ResourceMetrics.to_json())

# convert the object into a dict
resource_metrics_dict = resource_metrics_instance.to_dict()
# create an instance of ResourceMetrics from a dict
resource_metrics_from_dict = ResourceMetrics.from_dict(resource_metrics_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


