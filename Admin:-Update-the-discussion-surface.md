### mapOnHolochain is a light service over github repositories

> the background image displayed on the mapOnHolochain webApp is taken live from the file `discussionSurface.svg" from the current master branch of the repository

#### Update method
* update the file discussionSurface.svg in [holochain/mapOnHolochain](https://github.com/Holochain/mapOnHolochain) repository
  * using the github UI
    * delete the current version of the file discussionSurface.svg
    * upload a new version of the file discussionSurface.svg
      * it might be worth, for administration purposes, to put copies of each of these files with versioned file names, in to the "backgrounds" directory
  * using git
    * clone the repo
    * update the file
    * push the new version to github

* In order to serve `discussionSurface.svg` directly from github, mapOnHolochain uses the "rawgit.com" webservice.
  * It takes about five minutes rawgit.com to update its cached version of an updated file