# Summary

Characters are the entities that drive the plot in a story. Examples include [Guts](https://berserk.fandom.com/wiki/Guts), [Spider-man](https://en.wikipedia.org/wiki/Spider-Man), [Michonne](https://en.wikipedia.org/wiki/Michonne).

# Entity Info

* Name: The name of the character.
* First Appearance: The first appearance of a character in media. As they could have appeared in media outside of comic books, this is simply a string.
* Description: Brief description of a character - their background, goals, relationships etc. (no spoilers)

## Relationships

### Many-to-Many

* Series: One character can appear in several series. Especially common in superhero comics with crossovers.
  * CharacterSeries: Has an additional property that shows if a character is a main character in a series, which gives them a priority over others when displayed.
* Arcs: One character can appear across several arcs.
  * CharacterArc: Has an additional property that shows if a character is a main character in an arc, which gives them a priority over others when displayed.
* Volumes: One character can appear in several volumes.
  * CharacterVolume: Has an additional property that shows if a character is a main character in a volume, which gives them a priority over others when displayed.
* Issues: One character can appear in several issues.
  * CharacterIssue: Has an additional property that shows if a character is a main character in an issue, which gives them a priority over others when displayed.

# Relationship Diagram

![CharacterDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/CharacterDiagram.png)