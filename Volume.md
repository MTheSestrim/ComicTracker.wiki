# Summary

A volume is a collection of several comic book issues. Examples would be the [Volume 1: Days Gone Bye](https://walkingdead.fandom.com/wiki/Volume_1:_Days_Gone_Bye) from The Walking Dead, [Volume 1](https://fma.fandom.com/wiki/Volume_1) from Fullmetal Alchemist, [Volume 1](https://onepunchman.fandom.com/wiki/Volume_1) from One Punch Man.

# Entity Info

* Number: The number of the volume.
* Title: The name of the volume. Optional property, as volumes might not be named.
* Description: Brief description of the volumes - storyline, characters etc. (no spoilers)
* CoverPath: String containing the URL to the image resource of the volume's cover.

## Relationships

### One-to-Many

* Issues: One volume extends across several issues, while an issue can only be a part of one volume.

### Many-to-One

* Series: A volume can only be a part of one series.

### Many-to-Many

* Arc: One arc could extend across several volumes. In the same vein, one volume could feature several (2 at most usually) arcs.
  * ArcVolume: Exists due to a necessity to configure deletion behaviour.
* Publishers: One volume could have its contents published by several different publishers. Translated volumes have different publishers across countries.
* Writers: One volume can have several writers working on it, or the writers can change at some point in its progress. Writers can work on many different volumes.
* Artists: One volume can have several artists working on it, or the artists can change at some point in its progress. Artists can work on many different volumes.
* Characters: One volume hosts several different characters. Characters can appear across volumes.
  * CharactersArcs: Has an additional property that shows if a character is a main character in an volume, which gives them a priority over others when displayed.
* Genres: One volume can be of several different genres.
* User: Many users can collect a volume in lists.
  * UserArc: Has an optional score property that allows users to rate volumes.

# Relationship Diagram

![VolumeDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/VolumeDiagram.png)