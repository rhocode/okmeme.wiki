# Overview
The database contains all of the users, posts, tags/categories, and comments, and their associations. Depending on the type of database used, this relationship can change.

# Users
Contains all of the [users](https://github.com/rhocode/okmeme/wiki/User-Design) and their associated data

# Posts
Contains all of the [posts](https://github.com/rhocode/okmeme/wiki/Comment-Design) and their associated data

# Categories & Tags
Contains all of the categories at a top level, and each category has all of the tags within the category

# Comments
Contains all of the [comments](https://github.com/rhocode/okmeme/wiki/Comment-Design) and their associated data

# Wishlist
* What is the best way to implement this database? Should it be relational? Is there something better we can use?
* How do we host the database? We have to consider hosting costs. Every read and write will cost money. We don't want too many reads or writes. Is there a way to make it offline? Can we cache it somehow? How do we ensure that the authenticated user can only read/write to their specified tier?