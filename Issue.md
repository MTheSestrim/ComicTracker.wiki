# Summary

Issues are singular releases of comic books, similar to episodes in the TV medium. They cover an individual story or a small part of an ongoing arc. Examples would be ["Boredom"](https://deathnote.fandom.com/wiki/Boredom_(chapter)) from Death Note, [Amazing Fantasy #15](https://marvel.fandom.com/wiki/Amazing_Fantasy_Vol_1_15), [Issue 1](https://walkingdead.fandom.com/wiki/Issue_1_(Comic_Series)) from The Walking Dead.

# Entity Info

* Number: The consecutive number of the issue.
* Title: The name of the issue. Optional property, as issues might not be named (as in The Walking Dead example above).
* Description: Brief description of the issue - storyline, characters etc. (no spoilers)
* CoverPath: String containing the URL to the issue cover.

## Relationships

### Many-to-One

* Series: An issue can only be part of one series.
* Arc: An issue can only be part of one arc.
* Volume: An issue can only be part of one volume. 

### Many-to-Many

* Publishers: One issue could have its contents published by several different publishers. Translated issues have different publishers across countries.
  * PublisherIssue: Contains an additional optional property - release date. Different publishers can release an issue at different dates.
* Writers: One issue can have several writers working on it. Writers work on many different issues throughout their career.
* Artists: One issue can have several artists working on it. Artists work on many different issues throughout their career.
* Characters: One issue hosts several different characters. Characters can appear in many different issues.
  * CharactersIssues: Has an additional property that shows if a character is a main character in an issue, which gives them a priority over others when displayed.
* Genres: One issue can be of several different genres.
* User: Many users can collect an issue in lists.
  * UserArc: Has an optional score property that allows users to rate issues.

# Relationship Diagram

![IssueDiagram](https://github.com/MTheSestrim/ComicTracker/blob/main/DiagramImages/IssueDiagram.png)