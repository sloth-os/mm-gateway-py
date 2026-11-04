# RoutingAdjustment

What the backend that served a task could not carry as asked (docs/design/unification.md#best-effort).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **str** |  | 
**detail** | **str** |  | [optional] 
**parameter** | **str** |  | 

## Example

```python
from mmgateway.models.routing_adjustment import RoutingAdjustment

# TODO update the JSON string below
json = "{}"
# create an instance of RoutingAdjustment from a JSON string
routing_adjustment_instance = RoutingAdjustment.from_json(json)
# print the JSON string representation of the object
print(RoutingAdjustment.to_json())

# convert the object into a dict
routing_adjustment_dict = routing_adjustment_instance.to_dict()
# create an instance of RoutingAdjustment from a dict
routing_adjustment_from_dict = RoutingAdjustment.from_dict(routing_adjustment_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


