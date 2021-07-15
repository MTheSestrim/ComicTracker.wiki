# Summary

The BaseSeriesRelatedModel applies to Issues, Volumes, and Arcs - models related to series. They have a few common properties which calls for a base model they can all inherit from.

# Entity Info

* \<TKey>\: BaseSeriesRelatedModel inherits from provided BaseDeletableModel<TKey>, which needs a generic TKey to be specified. For series related models, this is treated as an int, though I've left it as generic for better adaptability.
* Number: The concurrent release number of said model, e.g. issue #186, second arc, third volume. More info in specific model implementation.

## Relationships

### Many-to-One

* SeriesId: The series a given entity is related to.