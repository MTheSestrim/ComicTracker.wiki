# Summary

Custom implementation of ASP.NET's IdentityUser. This page covers the functionality unique to the ComicTracker application.

## Relationships

### Many-to-Many

* Series: Each user can collect and rate many series.
  * UserSeries: Has an optional score property that allows users to rate series.
* Arcs: Each user can rate many arcs.
  * UserArc: Has an optional score property that allows users to rate arcs.
* Volumes: Each user can rate many volumes.
  * UserVolume: Has an optional score property that allows users to rate volumes.
* Issues: Each user can rate many issues.
  * UserIssue: Has an optional score property that allows users to rate issues.