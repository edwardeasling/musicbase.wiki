**Root**
* App
  * Navbar
    * Greeting
    * SearchForm
  * [routes]
  * Footer

**/login**
* SessionForm

**/signup**
* SessionForm

**/**
* ReleaseIndex
  * ReleaseIndexItem

**/artists/:artistId**
* ArtistDetails
* ReleaseIndex
  * ReleaseIndexItem

**/releases/new**
* ReleaseForm

**/releases/:releaseId**
* ReleaseDetails
* TrackIndex
  * TrackIndexItem

**/releases/:releaseId/tracks/new**
* TrackForm