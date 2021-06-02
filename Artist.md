# Summary

Artists work on the art of a comic book. They're as fundamental a part of it as a writer is. Famous comic book artists include [Kentaro Miura](https://en.wikipedia.org/wiki/Kentaro_Miura), [Steve Ditko](https://en.wikipedia.org/wiki/Steve_Ditko), [Takehiko Inoue](https://en.wikipedia.org/wiki/Takehiko_Inoue).

# Entity Info

* Name: The name of the artist.
* DateOfBirth: The artist's date of birth. Nullable DateTime due to the fact that this date might be unknown.
* DateOfDeath: The artist's date of death. Nullable DateTime due to the fact that this date might be unknown.
* Bio: An optional property that features information of an artist's life and work.


## Relationships

### One-to-Many

* Nationality: An artist can be of one nationality. Currently no support for people of several nationalities. Optional property, might be unknown.

### Many-to-Many

* Series: One artist could have worked on several series and one series could have had several artists.
* Arcs: One artist could have worked on several arcs and one arc could have had several artists.
* Volumes: One artist could have worked on several volumes and one volume could have had several artists.
* Issues: One artist has almost always worked on several issues and one issue could have had several artists.

# Relationship Diagram

![ArtistDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/ArtistDiagram.png)