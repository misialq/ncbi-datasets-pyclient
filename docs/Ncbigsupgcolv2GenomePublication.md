# Ncbigsupgcolv2GenomePublication


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pmid** | **str** |  | [optional] 
**relation** | [**Ncbigsupgcolv2PublicationRelation**](Ncbigsupgcolv2PublicationRelation.md) |  | [optional] [default to Ncbigsupgcolv2PublicationRelation.UNKNOWN_PUBLICATION_RELATION]
**source** | [**Ncbigsupgcolv2PublicationSource**](Ncbigsupgcolv2PublicationSource.md) |  | [optional] [default to Ncbigsupgcolv2PublicationSource.UNKNOWN_PUBLICATION_SOURCE]
**assembly_reference_scope** | [**Ncbigsupgcolv2AssemblyReferenceScope**](Ncbigsupgcolv2AssemblyReferenceScope.md) |  | [optional] [default to Ncbigsupgcolv2AssemblyReferenceScope.REFERENCE_SCOPE_UNKNOWN]
**refseq** | **bool** |  | [optional] 

## Example

```python
from ncbi.datasets.openapi.models.ncbigsupgcolv2_genome_publication import Ncbigsupgcolv2GenomePublication

# TODO update the JSON string below
json = "{}"
# create an instance of Ncbigsupgcolv2GenomePublication from a JSON string
ncbigsupgcolv2_genome_publication_instance = Ncbigsupgcolv2GenomePublication.from_json(json)
# print the JSON string representation of the object
print(Ncbigsupgcolv2GenomePublication.to_json())

# convert the object into a dict
ncbigsupgcolv2_genome_publication_dict = ncbigsupgcolv2_genome_publication_instance.to_dict()
# create an instance of Ncbigsupgcolv2GenomePublication from a dict
ncbigsupgcolv2_genome_publication_from_dict = Ncbigsupgcolv2GenomePublication.from_dict(ncbigsupgcolv2_genome_publication_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


