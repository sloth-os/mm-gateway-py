# SpokenWord


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**end_seconds** | **float** |  | 
**start_seconds** | **float** |  | 
**text** | **str** | The word as the text writes it, with the punctuation that touches it. | 

## Example

```python
from mmgateway.models.spoken_word import SpokenWord

# TODO update the JSON string below
json = "{}"
# create an instance of SpokenWord from a JSON string
spoken_word_instance = SpokenWord.from_json(json)
# print the JSON string representation of the object
print(SpokenWord.to_json())

# convert the object into a dict
spoken_word_dict = spoken_word_instance.to_dict()
# create an instance of SpokenWord from a dict
spoken_word_from_dict = SpokenWord.from_dict(spoken_word_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


