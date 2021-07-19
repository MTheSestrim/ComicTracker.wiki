# Summary

Arcs are continuous storylines that extend across several comic book issues. Examples would be the [Golden Age Arc](https://berserk.fandom.com/wiki/Golden_Age_Arc) from Berserk, [Batman: A Death in the Family](https://en.wikipedia.org/wiki/Batman:_A_Death_in_the_Family), [Kraven's Last Hunt](https://en.wikipedia.org/wiki/Fearful_Symmetry:_Kraven%27s_Last_Hunt).

# Entity Info

* Number: The number of the arc relative to all previous arcs featured in a series. In the above example, the Golden Age arc in Berserk is the 2nd arc of the series; it is preceeded by the Black Swordsman Arc.
* Title: The name of the arc. Optional property, as arcs might not be named, though this is rather rare.
* Description: Brief description of the arc - storyline, characters etc. (no spoilers)
* CoverPath: String containing the URL to the image resource representing the arc. Could be a volume cover containing the specific arc, an iconic image from it etc.

## Relationships

### One-to-Many

* Issues: One arc extends across several issues, while an issue can only be a part of one arc.

### Many-to-One

* Series: An arc can only be a part of one series.

### Many-to-Many

* Volume: One arc could extend across several volumes. In the same vein, one volume could feature several (2 at most usually) arcs.
  * ArcVolume: Exists due to a necessity to configure deletion behaviour.
* Publishers: One arc could have its contents published by several different publishers. Translated arcs have different publishers across countries. There is also the possibility that a series might switch publishers mid-arc, though this is extremely rare.
* Writers: One arc can have several writers working on it, or the writers can change at some point in its progress. Writers can work on many different arcs.
* Artists: One arc can have several artists working on it, or the artists can change at some point in its progress. Artists can work on many different arcs.
* Characters: One arc hosts several different characters. Characters can appear across arcs.
  * CharactersArcs: Has an additional property that shows if a character is a main character in an arc, which gives them a priority over others when displayed.
* Genres: One arc can be of several different genres.
* User: Many users can collect an arc in lists.
  * UserArc: Has an optional score property that allows users to rate arcs.

# Relationship Diagram

![ArcDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/ArcDiagram.png)