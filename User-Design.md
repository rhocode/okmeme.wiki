# Overview
See [Semi-Anonymous Hierarchy](https://github.com/rhocode/okmeme/wiki/Philosophy#semi-anonymous-hierarchy) for more details on tiers.

The User data type should contain the following fields:
* Username - display only, does not have to be unique
* Email (optional, but retrievable if using Firebase Auth)
* User ID - internal use only, MUST BE UNIQUE!
* Creation Date
* Tier
* Submitted (array)
* Commented (array?)
* Bookmarked (array)