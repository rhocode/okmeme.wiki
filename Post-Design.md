# Overview
The Post data type should contain the following fields (not all will be visible to the user)
* Title
* Author
* Timestamp
* Post ID - MUST BE UNIQUE!
* OpenGraph tags
* Points

## Link posts
Link posts inherit base posts and include the additional qualities
* Link destination
* Tags (array)

## Text posts
Text posts inherit base posts but contain no links, only markdown in plaintext
* Tags (array)
* Body

## Media posts
Media posts inherit link posts but include an expando (method tbd)
* Thumbnail link (method tbd)