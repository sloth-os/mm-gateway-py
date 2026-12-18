# TranscriptWord


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**confidence** | **float** | 0-1, where the provider reports it. | [optional] 
**end_seconds** | **float** |  | [optional] 
**speaker** | **str** |  | [optional] 
**start_seconds** | **float** |  | [optional] 
**text** | **str** |  | 

## Example

```python
from mmgateway.models.transcript_word import TranscriptWord

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptWord from a JSON string
transcript_word_instance = TranscriptWord.from_json(json)
# print the JSON string representation of the object
print(TranscriptWord.to_json())

# convert the object into a dict
transcript_word_dict = transcript_word_instance.to_dict()
# create an instance of TranscriptWord from a dict
transcript_word_from_dict = TranscriptWord.from_dict(transcript_word_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


