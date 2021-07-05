# Summary

Publishers have the task of getting a comic book to the hands of readers, whether it be through physical or digital releases. Examples include [Marvel Comics](https://en.wikipedia.org/wiki/Marvel_Comics), [Dark Horse Comics](https://en.wikipedia.org/wiki/Dark_Horse_Comics), and [Hakusensha](https://en.wikipedia.org/wiki/Hakusensha).

# Entity Info

* Name: The name of the publisher.
* FoundingDate: The date of the publishing company's founding.

## Relationships

### One-to-Many

* Nationality: A publisher operates in one country unless there is a possible subsidiary (in which case there will be a separate Publisher entry for that).

### Many-to-Many

* Series: One publisher could publish several series and one series could have several publishers (most commonly in the case of translations).
* Arcs: One publisher could publish several arcs and one arc could have several publishers (most commonly in the case of translations).
* Volumes: One publisher could publish several volumes and one volume could have several publishers (most commonly in the case of translations).
  * PublisherVolume: Has an additional property with optional release date that shows when the specific publisher released the volume.
* Issues: One publisher could publish several issues and one issue could have several publishers (most commonly in the case of translations).
  * PublisherIssue: Has an additional property with optional release date that shows when the specific publisher released the volume.

# Relationship Diagram

![PublisherDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/PublisherDiagram.png)