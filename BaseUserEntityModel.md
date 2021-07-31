# Summary

The BaseUserEntityModel is a base class for a mapping table that defines a many-to-many relation between users and comic book entities - issues, volumes, arcs, and series. Users can collect and rate each entity in the BaseUserEntityModel.

# Entity Info

* Score: Optional property representing a numerical score the user has given to an entity.

## Relationships

### One-to-One

* UserId: The user a given entity is related to.