# Summary

Writers work on the story of a comic book - plot, characters, setting, etc. Famous comic book writers include [Kentaro Miura](https://en.wikipedia.org/wiki/Kentaro_Miura), [Stan Lee](https://en.wikipedia.org/wiki/Stan_Lee), [Takehiko Inoue](https://en.wikipedia.org/wiki/Takehiko_Inoue).

# Entity Info

* Name: The name of the writer.
* DateOfBirth: The writer's date of birth. Nullable DateTime due to the fact that this date might be unknown.
* DateOfDeath: The writer's date of death. Nullable DateTime due to the fact that this date might be unknown.
* Bio: An optional property that features information of a writer's life and work.


## Relationships

### One-to-Many

* Nationality: A writer can be of one nationality. Currently no support for people of several nationalities. Optional property, might be unknown.

### Many-to-Many

* Series: One writer could have worked on several series and one series could have had several writers.
* Arcs: One writer could have worked on several arcs and one arc could have had several writers.
* Volumes: One writer could have worked on several volumes and one volume could have had several writers.
* Issues: One writer has almost always worked on several issues and one issue could have had several writers.

# Relationship Diagram

![WriterDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/WriterDiagram.png)