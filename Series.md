# Summary

Series are the central entity of the ComicTracker application. It represents a separate piece of media with its own story, separated in different issues, volumes, arcs. Examples include [Berserk](https://en.wikipedia.org/wiki/Berserk_(manga)), [Spider-man: Blue](https://en.wikipedia.org/wiki/Spider-Man:_Blue), and [The Walking Dead](https://en.wikipedia.org/wiki/The_Walking_Dead_(comic_book)).

# Entity Info

* Name: The name of the series. Required.
* Description: Optional description of series. Plot/character synopsis, history of series etc. 
* CoverPath: String containing the URL to the image resource representing the series. Could be a volume cover (usually 1st), a unique image etc.
* Ongoing: Bool property representing the current status of the series; whether it's still ongoing or has been completed.

## Relationships

### One-to-Many

* Issues: One series has many issues.
* Volumes: One series has many volumes.
* Arcs: One series has many arcs.

### Many-to-Many

* Publishers: One series could be published by several different publishers. Translated series have different publishers across countries. There is also the possibility that a series might switch publishers at some point, though this is rare.
* Writers: One series can have several writers working on it, or the writers can change at some point during its publication. Writers can work on many different series.
* Artists: One series can have several artists working on it, or the artists can change at some point during its publication. Artists can work on many different series.
* Characters: One series hosts several different characters. Characters can appear across series. Very common in superhero comic books; Batman has many of his own titles, as well as cameoing in many other superheroes' titles.
  * CharactersSeries: Has an additional property that shows if a character is a main character in a series, which gives them a priority over others when displayed.
* Genres: One series can be of several different genres.
* User: Many users can collect a series in lists.
  * UserArc: Has an optional score property that allows users to rate series.

# Relationship Diagram

![SeriesDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/SeriesDiagram.png)